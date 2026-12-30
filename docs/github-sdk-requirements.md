# GitHub Python SDK — Requirements and Architecture

## 1. Objective and scope
Build a reusable, read-first Python SDK for retrieving GitHub API data, repository KPIs, historical statistics and granular records. It must support notebooks, analytics pipelines, repository monitoring and future issue-triage applications independently of any particular consumer.

Non-goals: persistent snapshots, scheduling, LLMs, ranking, notifications, dashboards and bot orchestration. Mutating GitHub resources is outside the initial supported high-level API.

## 2. Proposed technical baseline
- Python 3.11+, `uv`, `pyproject.toml`, src layout.
- HTTPX for HTTP transport; Pydantic v2 for typed response models.
- Synchronous client first; design transport boundaries for a future async client.
- pytest, respx, Ruff, mypy; GitHub Actions CI.
- Package name `github-data-sdk` and import `github_data` are provisional; verify availability before publishing.
- No required pandas dependency; return typed records and provide dictionary conversion.

## 3. API coverage map
| Resource | Required retrieval capabilities | Priority |
|---|---|---|
| Repositories | Metadata, stars, forks, subscribers, size, timestamps, license, topics, default branch | P0 |
| Popularity | Stargazers with timestamps, forks, subscribers | P0 |
| Issues | List/get, labels, assignees, milestones, comments, events, timeline, reactions | P0 |
| Pull requests | List/get, files, commits, reviews, review comments, merge state, diff/patch | P0 |
| Releases | List/get/latest, assets, download counts, tags | P0 |
| Commits | List/get, author/date filters, changed files, additions/deletions, comparisons | P0 |
| Repository statistics | Weekly commits, code frequency, contributor activity, participation, punch card | P1 |
| Contributors | Contributor records and contribution counts | P1 |
| Code | Branches, tags, languages, contents, trees, blobs, README | P1 |
| Activity | Repository events, public event feeds | P1 |
| Actions | Workflows, runs, jobs, artifacts, status and timestamps | P1 |
| Traffic | Views, clones, unique counts, referrers, popular paths | P1 |
| Community | Community profile, health files | P1 |
| Search | Repository, issue/PR, commit, user and code search | P1 |
| Discussions | GraphQL discussions, comments, categories, answers | P2 |
| Security | Dependabot, code scanning, secret scanning, advisories where authorized | P2 |
| Other API resources | Generic REST and GraphQL access | P0 |

P0 is MVP; P1 and P2 expand dedicated wrappers. Generic access is mandatory from day one, but does not imply every endpoint has a typed wrapper.

## 4. KPI semantics and limitations
Distinguish native counts, native historical statistics, and records used to derive metrics. `watchers_count` historically aliases stars; use `subscribers_count` for actual watchers. Repository `open_issues_count` includes open PRs. Issue-list helpers exclude PRs by default, with explicit opt-in. Do not equate contributor counts with unique human developers.

Native statistics may be delayed, cached, unavailable for large repositories or exclude merge commits. Handle HTTP 202 for pending statistics. Traffic is generally limited to the last 14 days and requires suitable access. Public event feeds are bounded and not complete audit logs. Current stargazers cannot reconstruct historical unstars. Release asset download counts are cumulative current values, not a complete time series. Missing data must remain missing rather than become zero.

Derived metrics (star growth, merge rate, time to merge, issue resolution time, backlog growth, release cadence, CI success rate) belong in downstream analytics. Expose their source fields without imposing business definitions.

## 5. Architecture
```mermaid
flowchart TD
    A[Consumer: notebook / analytics / bot] --> B[GitHubClient]
    B --> C[Resource modules]
    B --> D[Generic REST and GraphQL]
    C --> E[Shared transport]
    D --> E
    E --> F[Authentication / retry / rate limit / pagination]
    F --> G[GitHub API]
    C --> H[Typed models]
```

Suggested layout:
```text
src/github_data/
  __init__.py
  client.py
  config.py
  auth.py
  transport.py
  pagination.py
  rate_limits.py
  exceptions.py
  models/
  resources/
    repositories.py
    issues.py
    pulls.py
    commits.py
    releases.py
    stats.py
    contributors.py
    code.py
    activity.py
    actions.py
    traffic.py
    community.py
    search.py
    discussions.py
    security.py
tests/
  unit/
  integration/
  fixtures/
docs/
examples/
```
Resource modules must not implement their own HTTP, authentication or retry logic. Client owns connection lifecycle and supports context management. Inject transport and clock/sleep dependencies for deterministic tests.

## 6. Proposed public interface
Illustrative signatures, not implemented code:
```python
from github_data import GitHubClient

with GitHubClient.from_env() as gh:
    repo = gh.repos.get("huggingface/transformers")
    print(repo.stargazers_count)

    for pr in gh.pulls.iter(
        "huggingface/transformers",
        state="all",
        updated_since="2026-12-29T00:00:00Z",
    ):
        files = list(gh.pulls.iter_files("huggingface/transformers", pr.number))

    issues = list(gh.issues.iter("apple/mlx", state="open"))
    rows = [issue.model_dump(mode="json") for issue in issues]

    raw = gh.rest.get("/repos/apple/mlx/languages")
    result = gh.graphql.query(
        "query($owner:String!, $name:String!){repository(owner:$owner,name:$name){stargazerCount}}",
        variables={"owner": "apple", "name": "mlx"},
    )
```
Accept `owner/repo` and validated repository identifiers. Use explicit `get`, `iter`, and `list` naming conventions: `iter` lazily traverses pages; `list` materializes with optional maximum items. Support endpoint-specific filters, page size, sort, direction and limits. Return UTC-aware datetimes. Preserve unknown response fields and provide access to raw payloads. Support text/binary response types for diffs and assets. Avoid silent truncation.

## 7. Transport and operational requirements
- Configurable base URL, GraphQL URL, API version, user agent, timeouts, retry budget and connection limits. Use a supported GitHub API version verified at implementation time.
- Public anonymous REST access and token-based authentication; explicit token or environment variable `GITHUB_TOKEN`. Never log tokens. Support a token-provider interface for future GitHub App credentials.
- Default to read-only permissions. Generic REST initially supports GET/HEAD; GraphQL supports read queries via POST. Do not advertise a security sandbox: arbitrary GraphQL documents and tokens require appropriate controls.
- REST pagination follows Link headers; GraphQL pagination uses explicit cursor helpers. Detect repeated cursors/links and enforce optional page budgets. Never forward credentials to untrusted hosts.
- Expose rate-limit headers (limit, remaining, used, reset, resource), request IDs and retry-after. Typical authenticated REST baseline is 5,000 requests/hour; anonymous REST is 60/hour/IP. GraphQL and search have separate budgets; actual headers govern behavior.
- Handle primary and secondary throttling, honor Retry-After/reset, bounded exponential backoff with jitter for transient errors, and no blind retries on authorization/validation failures. Retry only safe reads. Expose configurable fail-fast versus wait behavior.
- Support ETag and Last-Modified conditional requests with caller-provided validators; represent 304 explicitly, not as an empty list. SDK does not persist cache state.
- Typed errors for authentication, permission, not found, validation, rate limit, timeout, server error and GraphQL errors. GraphQL partial data/errors must be exposed, not silently dropped.
- Structured logging with redaction; optional hooks for request latency, status and rate budget.

## 8. Incremental retrieval
Use server-side date filters where supported. For PRs updated since a cutoff, request descending updated order and stop when records fall before the cutoff; document concurrent-update and pagination consistency limitations. Use inclusive cutoff semantics and stable IDs for caller deduplication. Issues support a server-side `since` filter; commits support endpoint-specific since/until filters. Never pretend all resources support historical queries. Document endpoint caps (including search result limits) and return explicit truncation/partial-result metadata when known.

## 9. Development milestones
1. **v0.0.1 — Foundation:** packaging, configuration, auth, transport, errors, rate limits, pagination, generic REST/GraphQL; mocked tests.
2. **v0.0.2 — Core repositories:** repositories, popularity, issues, PRs, releases, commits; typed models and examples.
3. **v0.0.3 — Expanded retrieval:** P1 resources, statistics pending-state handling, conditional requests, search.
4. **v0.0.4 — Extended coverage:** discussions, security, permission documentation, integration tests.
5. **v0.1.0 — MVP release:** stable documented public interfaces, CI, installation instructions, changelog, examples and release artifacts.

Each milestone should have an independent PR, tests and acceptance review. Do not implement monitoring or agent logic in these milestones.

## 10. Acceptance criteria
- Install in a clean environment using uv/pip and import the package.
- Retrieve public repository metadata, issues, PRs, releases and commits using one client.
- Traverse multiple mocked pages without losing records; honor max_items and cutoff behavior.
- Verify issue/PR distinction, true watcher semantics, nullable fields and unknown-field compatibility.
- Retrieve PR changed files and diff; document API caps and missing patch fields.
- Verify 202, 304, 401, 403, 404, 422, 429, 5xx and GraphQL partial-error handling.
- Verify retry bounds, rate-limit reset behavior, credential redaction and untrusted pagination-link rejection.
- Generic REST and GraphQL can access read endpoints lacking wrappers.
- All unit tests run offline; optional live smoke tests use a read-only token and bounded request budget.
- CI passes lint, type checks, tests and build; target at least 85% coverage of SDK code with explicit critical-path tests.
- Documentation includes endpoint coverage matrix, permissions, pagination, limitations and examples for notebook analytics, monitoring inputs and issue-triage inputs.

## 11. Agent handoff
Start by checking official endpoint schemas, supported API versions, permission requirements and pagination behavior. Maintain a machine-readable endpoint coverage manifest with endpoint, HTTP method, filters, permissions, pagination, response model and implementation status. Record deviations from this specification in architecture decision records. Implement milestone 1 first and submit its tests and public API proposal before expanding coverage. No live writes or package publishing without approval.

## 12. References
- https://docs.github.com/en/rest
- https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api
- https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api
- https://docs.github.com/en/rest/metrics
- https://docs.github.com/en/graphql

Design decisions proposed rather than explicitly approved: Python version, libraries, synchronous-first approach, package naming, milestone numbering and coverage target. Endpoint-specific contracts and current API version must be verified during implementation; this document is a development specification, not a tested SDK or exhaustive endpoint inventory.
