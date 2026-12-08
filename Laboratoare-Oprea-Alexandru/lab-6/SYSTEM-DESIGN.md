# Personal Investment Dashboard — Whole-system design

**Author:** Oprea Alexandru · **Group:** InfA241 · **Language:** English  
**Document:** SD-06-SYSTEM · **Revision:** 2026-12-08  
**Status:** Selected course design; implementation and production acceptance are pending the checks below. No external review or deployment is claimed.  
**Readers:** product owner, backend engineer, and operations engineer.

[Submission](./README.md) · [Feature design](./FEATURE-DESIGN.md) · [Review evidence](./REVIEW.md) · [Assignment](https://github.com/metreniuk/system-design-labs/blob/615b76977b2af015361cc80eccfc4b0b210639bc/labs/06-design-documents/README.md) · [Lecture 10](https://github.com/metreniuk/system-design-labs/blob/615b76977b2af015361cc80eccfc4b0b210639bc/lectures/lecture-10-engineering-design-documents-rfcs-and-adrs.md)

## 1. Problem, scope, and constraints

An individual needs to follow selected Stocks without confusing delayed data with a live price or losing the meaning of a private selection. **The Dashboard makes supported market information easy to find, preserves private Watchlist changes, and makes delay or unavailability explicit.**

The direct human actor is an authenticated User. The Market Data Provider supplies market facts. A trusted authentication system supplies verified identity. Product and operations roles influence decisions but introduce no administrative product flow.

| Goal | Observable result |
| --- | --- |
| Discover relevant Stocks | Overview, trending movement, exchange/sector filters, and case-insensitive name/symbol search identify supported active instruments. |
| Interpret a Stock | Identity, source-timed delayed price, and dated unadjusted daily History refer to the same stable Stock. |
| Preserve private selections | The User sees only their Watchlist, can add/remove entries, and can distinguish confirmation from an unknown outcome. |

Version 1 supports Nasdaq-listed common/ordinary shares and equity ADRs/ADSs quoted in USD. It excludes preferred securities, funds/ETFs, debt, derivatives, rights, warrants, units, and test issues. History retains up to seven years of available daily closes. Existing inactive entries remain identifiable and removable; inactive Stocks cannot be newly added.

Non-goals are trading/money movement, broker integration, Holdings and profit/loss, tax/advice/forecasting, adjusted total returns, intraday charts, SSE/push alerts, and public or collaborative Watchlists. Account enrolment and password management belong to the existing authentication system.

### Continuity and explicit refinements

- [Lab 1](../lab-1/README.md) supplies the five product stories; [Lab 2](../lab-2/README.md) supplies quality, workload, and dated sizing assumptions.
- [Lab 3](../lab-3/README.md) supplies application responsibilities and scheduled ingestion. [Lab 4](../lab-4/README.md) supplies four ready application instances, replicas, and two disposable cache contracts.
- [Lab 5](../lab-5/SOLUTION.md) supplies the logical model and eight HTTP operations. Full schemas remain in [openapi.json](../lab-5/openapi.json).
- Lab 5 made identity external to the domain model. This document explicitly assumes that its existing verification boundary is a separate trusted system. This refines Labs 3–4's local verifier placement; it does not add a local User table, login endpoint, or chosen identity vendor. Every request includes the verification cost and fails closed if verification is unavailable.
- Overview rows and summary are separate API calls, and lists are paginated. The original six-action workload remains a teaching baseline; final endpoint fan-out requires measurement. No new production capacity is inferred from it.

## 2. Functional requirements

### MUST

- **S-F1:** Discover supported active Stocks, combine filters before sorting/paging, and distinguish a valid empty set from source failure. Trending ranks absolute unrounded current-session percentage movement against the previous completed session close; ties use stockId.
- **S-F2:** Return accepted prices with provider time, status, and a display revalidation deadline; show unavailable for missing or unacceptable prices. Show known History gaps without inventing observations.
- **S-F3:** Derive the private owner solely from verified `(issuer, subject)`. Confirm a membership change only after durable commit; every later-started read returns current committed state or unavailable.
- **S-F4:** Collect market data independently of browser requests, validate it, and commit accepted records with recoverable sync progress. Preserve earlier accepted records and their source times after failed ingestion.
- **S-F5:** Preserve the `/v1` contract: invalid input 400, authentication 401, mutation protection 403, unknown Stock 404, inactive addition/current-price request 409, caller quota 429, and unavailable/unknown mutation outcome 503.

### SHOULD

- **S-F6:** Keep unaffected panels useful during a partial outage. For example, preserve an owned Watchlist with null quotes if only price enrichment fails. An ownership failure is never a reason to return cached private content.
- **S-F7:** Warm a bounded public set before market open and after cache recovery. Skipping warmup under foreground load is allowed because correctness and sizing do not depend on hits.

### MUST NOT

- **S-F8:** Expose another User's membership, provider credentials, session secrets, or personal list representations through shared caches or logs.
- **S-F9:** Convert failure into zero prices, empty market results, or a successful write; reset provider time on refresh; serve expired cache copies; or call the provider to satisfy a browser cache miss.
- **S-F10:** Automatically replay an uncertain old mutation after a newer contrary action. Current-state reconciliation is not proof of one earlier request's history.

## 3. Quality, workload, and assumptions

The server measurement starts with receipt of the complete authenticated request and ends with its final response byte, including balancing, verification, queues, and storage. User-network/rendering time is measured separately. Report errors and useful-result throughput alongside latency.

| ID | Measure and target | Operating condition / evidence status |
| --- | --- | --- |
| S-Q1 | Correct Stock-price reads: p50 ≤ 100 ms and p95 ≤ 500 ms. Each required read class: p95 ≤ 2 seconds. Read deadline: 2 seconds. | Lab 2's supplied steady/opening workloads, representative data and valid provider observations. Targets, not benchmarks. |
| S-Q2 | 99.99% usable time in regular Nasdaq sessions; 99.9% at other times, measured separately over 30 days. | Calendar in America/New_York, including holidays and early closes. With 22 full sessions, budgets are 51.48 s and 2,077.2 s. Dependency failures count. |
| S-Q3 | Zero successful cross-owner operations and zero stale private reads starting after a confirmed change, except a later committed change. | All devices/instances; unavailable is acceptable for correctness but fails availability. A later commit remains effective even if its acknowledgement was lost. |
| S-Q4 | Normal-session price age ≤ 20 minutes from provider time. Up to 15 minutes: delayed-feed label; above 15 through 20: prominent Delayed label. | Correct current session, positive price, known calendar; no cache timestamp substitution. |
| S-Q5 | 720 Stock-price RPS after one application loss, without relying on cache hits. | Lab 4 teaching capacities: 250 RPS/application and 400 public-price RPS/read replica. Not a whole-system benchmark. |

Closed-market prices use the latest completed session's confirmed close. Opening grace allows the previous close until a valid current-session quote arrives, for less than 20 minutes after open. Closing grace allows an observation valid at close until the official close arrives, for less than 20 minutes after close. Mandatory source checks prevent cached fallbacks from hiding newer accepted values within the selected replica-lag policy. Unknown calendar, expired grace, or inactive current-price requests never gain an exception. The Web App rechecks age and the `recheckAt` boundary; a suspended tab refreshes before presenting a quote as valid again.

| Concurrent Users | Six-read steady RPS | Opening target with 10% margin |
| ---: | ---: | ---: |
| 300 | 79.2 | 103 |
| 3,000 | 792 | 1,030 |
| 30,000 | 7,920 | 10,296 |

These are the exact Lab 2 action assumptions. Expanded API calls, page traversal, writes, authentication dependencies, and retries need separate measurement. The selected deployment is the 3,000-User **price-read sizing case**, not a claim that four instances satisfy 30,000 Users or every mixed workload.

Four ready instances leave `3 × 250 = 750 ≥ 720` RPS after one loss. At least two read replicas are needed normally; three are selected so one replica loss leaves `2 × 400 = 800 ≥ 720`. The write leader supplies no routine public-price capacity. Lab 2's 3,400 instruments and 769,878,384 raw bytes are planning estimates using its original sample representation; physical storage additionally needs the revised logical records, private data, indexes, backups, and replication.

## 4. Architecture and authoritative records

### System View

```mermaid
flowchart TB
    U["Authenticated User"]
    D["Personal Investment Dashboard"]
    I["Trusted authentication system"]
    P["Market Data Provider"]
    U -->|"Follows Stocks and changes own Watchlist"| D
    D -->|"Returns data, status, and confirmation"| U
    D -->|"Verifies session and receives trusted identity"| I
    D -->|"Collects reference, prices, history, and calendar"| P
```

This view hides all Dashboard internals. Research websites are evidence sources, not runtime dependencies. Session-verification failure blocks protected operations. Provider failure can eventually make market data unavailable without invalidating already committed private membership.

### Overview Container View — selected arrangement A

```mermaid
flowchart TB
    U["Authenticated User"]
    I["Trusted authentication system"]
    P["Market Data Provider"]
    subgraph D["Personal Investment Dashboard"]
        W["Web App"]
        B["Redundant L7 endpoint"]
        A["Dashboard Application — four ready instances"]
        R[("Redis — disposable public L2")]
        L[("Dashboard Store — authoritative write leader")]
        Q[("Dashboard Store — three eligible read replicas")]
        W -->|"HTTPS requests and outcomes"| B
        B -->|"Round robin among ready instances"| A
        A -->|"Public cache reads and fills"| R
        A -->|"Private reads, transactions, and sync progress"| L
        A -->|"Admitted public reads"| Q
        L -->|"Committed replication stream"| Q
    end
    U -->|"Uses"| W
    A -->|"Verifies session on protected operations"| I
    A -->|"Scheduled collection by scope lease owner"| P
```

| Runtime part | Responsibility and limits |
| --- | --- |
| Web App | Render market/private data and honest loading, error, and unconfirmed states. Never access database or provider credentials. |
| Redundant L7 endpoint | TLS and readiness-based per-request round robin; preserve request deadlines. Do not retry mutations automatically. |
| Dashboard Application pool | Each instance serves the same API and contains AccessControl, MarketDataReader, WatchlistService, collector, and disposable L1 memory. Only one lease owner works a given provider scope. Components are not separate applications in this view. |
| Redis and per-instance L1 | Cache only public price/History facts. Price: L1 ≤ 2 s, L2 < 15 s; History: L1 ≤ 10 s, L2 < 300 s. Preserve original cached_at; no stale serving window. |
| Write leader | Settle accepted records, Stock eligibility, owned membership/version, and sync progress through transactions. Public replicas do not settle private changes. |
| Read replicas | Rebuild public results within a monitored ≤ 5-second replay-lag policy. Unknown/excessive lag removes a replica from routing. |

Redis uses no disk persistence. Empty caches rebuild from bounded stored-data reads. Admission remains enforced when Redis fails: at most 400 price-source RPS per eligible replica across all application instances; other read classes need separately measured weighted limits. Warmup has at most 200 public keys, 20 source queries/s and two concurrent source queries, and yields to foreground work.

| Important state | Record that settles it | Correctness boundary |
| --- | --- | --- |
| Instrument identity and active status | Stock | Stable ID is never recycled; validated delisting does not erase existing selections. |
| Accepted latest price and dated close | LatestQuote / DailyClose | Original provider_time plus accepted_at; a failed sync never refreshes source time. |
| Session and History completeness | MarketSession / HistoryCoverage | Known empty differs from unknown coverage; source times and retained dates stay explicit. |
| Private membership and ordering | Watchlist / WatchlistEntry | Unique owner pair, unique entry per list/Stock, monotonic list version; same transaction changes entry and version. |
| Ingestion ownership and progress | SyncScope | Lease generation fences expired workers; records and cursor advance atomically. |
| Authenticated identity | Existing trusted authentication system | Supplies verified issuer/subject. No local User entity is added to the Dashboard domain. |

Replica promotion requires proof that all acknowledged private commits survive and the old writer is fenced. The current asynchronous public replicas alone do not establish that guarantee. If safe authority is unavailable, private reads/writes fail closed. A tested recovery/failover choice is a release gate, not a claim that the diagram already achieves S-Q2.

## 5. Main User journey and dependency failures

```mermaid
sequenceDiagram
    actor U as User
    participant D as Dashboard System
    participant I as Authentication system
    participant P as Market Data Provider
    Note over D,P: Scheduled collection is independent of this journey
    D->>P: Collect scheduled market batch
    alt Valid provider response
        P-->>D: Reference, observations, and source times
        D->>D: Validate and commit accepted data with progress
    else Provider unavailable or rate limited
        Note over D: Retain prior accepted data and saved retry time
    end
    U->>D: Open trending Stocks with session
    D->>I: Verify session
    alt Verification unavailable or invalid
        D-->>U: Unavailable or authentication required
    else Verified identity
        I-->>D: Trusted issuer and subject
        D-->>U: Policy-valid trending page, known empty, or unavailable
        U->>D: Open Stock identity, price, and History
        Note over D: Verify each request, use stored accepted data
        D-->>U: Data panels with source-time and coverage labels
        U->>D: Add selected Stock with session and CSRF token
        D->>I: Verify mutation identity
        I-->>D: Verified identity or rejection
        alt Identity, CSRF, eligibility and transaction succeed
            D->>D: Commit owned membership and version
            Note over D: Mutation success point is the durable commit
            D-->>U: Confirm addition only after commit acknowledgement
        else Dependency failure or outcome unknown
            D-->>U: Rejection or change could not be confirmed
        end
    end
```

The diagram is at system-boundary level; it deliberately does not show internal stores. The HTTP sequence is `GET /v1/stocks?sort=trending`, then Stock reference, `/price`, `/history`, owned `/watchlist`, and `POST /v1/watchlist/items`. A subsequent owned read reconciles membership. Every actual request verifies identity even where the diagram groups calls.

| Failure | Visible result and recovery |
| --- | --- |
| Provider timeout/429/invalid batch | Keep accepted records. Show usable data only within policy; otherwise mark the affected panel unavailable. Collector resumes from retained progress after its bounded retry delay. |
| Redis unavailable | Valid L1 may serve; otherwise admitted replica fallback. Capacity exhaustion returns 503, not an empty list. |
| Replica lag/failure | Remove it from public routing. Do not send unlimited misses to the leader. |
| Identity system unavailable | No protected data or mutation; 503. Invalid/expired credentials instead produce 401. |
| Private leader unavailable | Watchlist unavailable; no stale private replica or guessed success. |
| Commit response lost | Show unconfirmed state; read authoritative membership when access returns. Never infer rollback from timeout. |

## 6. Two whole-system arrangements and decision

Both alternatives keep the same product scope, `/v1` API, external identity, transactional store, replicas, and freshness rules.

| Criterion | A — One application role with bounded embedded collection | B — Separate API and Collector application roles |
| --- | --- | --- |
| Required result | API and scheduled collector are components of each Dashboard instance; scope leases select one active worker. | API serves users; a separately deployed Collector pool validates and commits the same records/progress. Reads still never call it synchronously. |
| Latency and read capacity | Four ready API-capable instances satisfy only the supplied price arithmetic; isolate collector threads/concurrency and benchmark the mixed load. | Keep the same four API instances; provision and benchmark collector capacity separately. Removes shared-process ingestion contention but adds no automatic API RPS guarantee. |
| Recovery and correctness | Durable leases/cursors allow another instance to continue; private writes still commit synchronously. | Same leases/cursors permit worker restart; private writes and source-time rules remain identical. |
| Benefit | Fewer deployable application roles, simpler releases and contracts; matches Labs 3–4. | Independent ingestion scaling, failure isolation, and provider-credential scope. |
| Cost and risk | Collection and requests share resource/failure/release boundaries; a bad rollout can affect both. | Additional deployment, health monitoring, compatibility and recovery coordination; database/provider remain shared dependencies. |
| Availability fit | Requires redundant ingress, safe authoritative recovery, verifier reliability, and measured budgets. | Requires the same safeguards; splitting collection alone does not fix leader or verifier failure. |

**ADR S-01 — select A for the current course scope.** Context: a single provider, modest accepted dataset, no need for independent downstream consumers, and an existing lease-based collector. The deciding reason is fewer operational parts while preserving the same recoverable state and API. The negative consequence is resource and release coupling. Move to B if measured collection contention prevents S-Q1/S-Q5 despite bounded resource allocation; do not add Kafka or workflows merely because a later lecture discussed them.

## 7. Implementation preparation, risks, and open questions

Implement in order: verify the identity/provider contracts; establish authoritative schema and transaction boundaries; implement accepted-data collection and owned operations; add read projection and caches; then load/failure tests and a limited release. Before release, rehearse rollback of application code without discarding durable data or private versions. Keep old/new readers compatible during rollout; pause writes if a schema change cannot preserve invariants.

Role owners below are proposed responsibilities; Oprea Alexandru is the course-document owner. No review by an actual production team is asserted.

| Risk / linked requirement | Owner | Next action and gate | Remaining exposure |
| --- | --- | --- | --- |
| Leader loss could erase acknowledged writes or exceed uptime budget (S-Q2/S-Q3) | Storage/operations engineer | Choose and test fencing plus acknowledged-commit-preserving recovery before production acceptance. Measure outage seconds. | Fail closed until safe authority exists; backups alone do not prove zero loss or four nines. |
| API fan-out and collection contend with price reads (S-Q1/S-Q5) | Backend/performance engineer | Replay measured endpoint mix, cold caches and one-instance loss before deployment sizing is accepted. | Four instances are only a price-case minimum. |
| Provider coverage, licensing or delivery cannot meet scope/freshness (S-F1/S-F2) | Product owner + data engineer | Validate instrument types, seven-year closes, calendar, corrections and usage rights before choosing the production provider. | Stored data can age out during outages. |
| Session verification becomes a latency/availability bottleneck (S-Q1/S-Q2/S-F8) | Identity engineer | Confirm trust, issuer stability, revocation and verification capacity before implementing the adapter. | Failed verification blocks even cache hits. |
| Release or clock errors expose stale prices (S-F2/S-F9) | Backend + Web App engineers | Test 15/20-minute boundaries, open/close/holidays, suspended tabs and clock uncertainty before pilot. | Some panels become unavailable rather than use uncertain time. |

| Open question | Owner | Next action | Answer needed |
| --- | --- | --- | --- |
| Does the actual authentication system support this opaque-session/CSRF contract? | Identity engineer | Produce a verified integration contract and failure mapping. | Before accepting the deployment assumption and writing integration code. |
| What write concurrency, list sizes and page counts occur? | Product owner + backend engineer | Measure representative workloads and confirm bounded budgets. | Before accepting feature capacity and production sizing. |
| Which recovery mechanism meets both private durability and availability? | Storage/operations engineer | Evaluate safe failover and restore drills against the two uptime windows. | Before any production availability claim. |
| Are the dated Stock count and raw-byte estimates still representative? | Data engineer | Recount the chosen provider universe and measure the final record layout. | Before storage procurement and release. |

Document review can accept the selected responsibilities and state rules now. Provider, authentication, capacity, and recovery gates remain explicit implementation prerequisites; there is no fabricated deployment evidence.
