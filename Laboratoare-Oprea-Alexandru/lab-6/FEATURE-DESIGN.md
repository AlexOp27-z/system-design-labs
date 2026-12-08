# Private Watchlist changes — Feature design

**Author:** Oprea Alexandru · **Group:** InfA241 · **Language:** English  
**Document:** SD-06-WATCHLIST · **Revision:** 2026-12-08  
**Status:** Selected design for implementation; business code and production tests are not claimed.  
**Readers:** backend, Web App, identity, and storage engineers.

[Submission](./README.md) · [Whole-system design](./SYSTEM-DESIGN.md) · [Lab 5 contract](../lab-5/SOLUTION.md) · [OpenAPI](../lab-5/openapi.json)

## 1. Bounded problem

A User can add a Stock, lose the response, and then use a second device. A process restart, duplicate request, concurrent removal, or replica lag must not create duplicate membership, leak another User's list, or make a committed change disappear. **Durable membership, not delivery of an HTTP response, settles the result.**

This feature covers authenticated additions/removals, concurrent attempts, authoritative paged reads, and reconciliation after an uncertain outcome. It uses the existing three Watchlist operations. It excludes login, public sharing, trading, notifications, offline command queues, exact historical operation-status queries, and provider ingestion. Price enrichment is an optional public read after ownership/membership is established.

Medium-level design is needed because the Web App, interchangeable API instances, external identity boundary, and authoritative database must agree on ownership, ordering, confirmation, and recovery. This is more than an isolated CRUD route.

## 2. Requirements and quality conditions

### MUST

- **W-F1:** Obtain `(issuer, subject)` from trusted session verification on every read/change. Enforce ownership inside each private database query/transaction. Mutations also verify session-bound CSRF and allowed Origin.
- **W-F2:** Store at most one Watchlist per owner pair and one membership per `(watchlist_id, stock_id)`. Add only an active supported Stock; preserve inactive entries for removal.
- **W-F3:** Change membership and its list version atomically. Increment version once for an actual add/remove; preserve version and added_at on a same-state no-op. Report success only after durable commit acknowledgement.
- **W-F4:** A read starting after a confirmed write must observe that commit or a later committed state. Check membership and version together in one authoritative read snapshot; reject obsolete continuation cursors.
- **W-F5:** After an uncertain commit or network outcome, reconcile current owned state and show uncertainty honestly. A committed mutation remains effective even if the acknowledgement was lost.

### SHOULD

- **W-F6:** Keep membership usable when quote enrichment fails: return the owned entries with null quotations. Bound enrichment so it cannot consume the private-read deadline.
- **W-F7:** Disable repeated clicks while a local mutation is pending, then refresh membership after confirmation. Other devices can still change the same list, so the server remains the correctness boundary.

### MUST NOT

- **W-F8:** Accept ownerId, watchlistId, version, addedAt, price or status as addition inputs; trust an opaque cursor as authorisation; expose another owner's data through a rejection.
- **W-F9:** Read private membership from L1, Redis or an asynchronous replica, or publish success before commit.
- **W-F10:** Blindly retry an old request after a contrary operation. Duplicate-safe current-state commands are not an exactly-once operation log.

| Measure | Target | Operating condition |
| --- | --- | --- |
| Ownership violations / duplicate memberships / lost acknowledged changes | Zero | All access and concurrency cases; unavailable is preferable to incorrect success. |
| Correct Watchlist-read latency | p95 ≤ 2 s; hard 2-s request deadline | Lab 2's supplied read mix. At 3,000 Users: 30 steady Watchlist reads/s, plus 54/s during the ten-second opening event, before margin. This is action traffic, not a mutation rate. |
| Mutation response | Proposed p95 ≤ 2 s with a 2-s response budget | New feature target, not supplied or measured in Lab 2. Validate at agreed list sizes and write concurrency before release. Expiry during commit yields an unknown outcome, never an assumed rollback. |
| Overload | Bounded admission/lock waits, no unbounded queue | Lab 5 proposes 2 mutations/s per verified identity, burst 4; aggregate write capacity is still unknown. 429 is a caller quota, 503 is general unavailability. |

Keep the Lab 2 99.99% / 99.9% availability windows. Successful database semantics do not demonstrate these uptime targets. No unsupported write-RPS figure is inferred from user count.

## 3. Container interactions and durable state

```mermaid
flowchart TB
    I["Trusted authentication system"]
    subgraph D["Dashboard — Watchlist scope"]
        W["Web App"]
        A["Dashboard Application pool"]
        L[("Authoritative Dashboard Store leader")]
        Q[("Public market-data read copies and caches")]
        W -->|"Owned GET, POST, DELETE with credentials"| A
        A -->|"Owner-scoped transaction or consistent read"| L
        A -->|"Optional public price enrichment"| Q
    end
    A -->|"Verify session and resolve trusted owner"| I
```

The L7 endpoint from the system view routes these requests and never automatically retries a mutation. It is omitted here to focus on state-changing interactions. `Q` summarises the existing public read path, not a new store of private selections. The Market Data Provider is never called by this feature.

| Existing logical record | Identity and use | Invariant |
| --- | --- | --- |
| ExternalIdentity | Verified issuer + subject; external reference | Subject alone is insufficient because two issuers can use the same subject. No local User table. |
| Watchlist | watchlist_id, owner pair, version, created_at | Unique owner pair. An absent list is a logical empty list at version 0. Keep an existing empty list and its version after final-entry removal. |
| WatchlistEntry | watchlist_id + stock_id, added_at | Unique pair. Foreign reference preserves Stock identity while an entry exists. |
| Stock | Stable stock_id, supported type/exchange/currency, active | The authoritative eligibility fact is checked within an addition transaction, not trusted from a cached detail response. |

No mutation receipt, event, operation ID or new client route is added. The list version orders membership changes; it is not proof that a particular HTTP attempt succeeded. `Membership.version` means the current list version at that operation's ordering point, not the entry's creation version.

### State transitions

| Before | Command and condition | After | HTTP result |
| --- | --- | --- | --- |
| No list / no entry | Add supported active Stock | Create owned list if absent; insert entry; version 0 → 1 on first addition | 201, membership body and Location |
| Existing list, absent entry | Add supported active Stock | Insert entry; version v → v+1 | 201 |
| Present entry | Add while Stock remains eligible | Preserve entry/added_at; version remains v | 200 with existing entry and current v |
| Any membership state | Add unknown or inactive Stock | No change | 404 or 409 respectively; eligibility is checked before treating an add as a no-op |
| Present entry | Remove | Delete entry; version v → v+1; retain empty list if last entry | 204, no body |
| Absent entry, including absent list | Remove a validly formed stockId | Leave absent; no version increment or disclosure about others | 204, no body |
| Any | Failed auth, CSRF, validation, or known aborted transaction | No committed change from that attempt | Appropriate error |
| Any | Commit acknowledgement lost | State may already have transitioned | 503 change_unconfirmed if a response can be sent; otherwise client timeout |

A later committed opposite command legitimately supersedes an earlier command. Deleting membership never deletes Stock, quote or History records.

## 4. API and ownership contract

Base URL `https://dashboard.example` is illustrative. All calls use the opaque Secure/HttpOnly/SameSite `dashboard_session` cookie. POST and DELETE additionally require `X-CSRF-Token`, bound to that session, and an allowed Origin. These are verified by the future adapter; the submitted Lab 5 source remains explicitly stubbed.

| Operation | Input | Result and rule |
| --- | --- | --- |
| `GET /v1/watchlist` | limit default 20, range 1–100; optional opaque cursor | 200 `{items, nextCursor, version}`. Order addedAt descending then stockId ascending. Absent list → empty list, null cursor, version 0. |
| `POST /v1/watchlist/items` | Only `{"stockId":"stk_aapl"}` | 201 on actual creation; 200 on eligible existing membership. Include server-controlled addedAt and current list version. |
| `DELETE /v1/watchlist/items/{stockId}` | Path ID; no body | 204 after confirmed removal or confirmed absence; no JSON body. Inactive entries remain removable. |

Example with no intervening mutation:

```http
POST /v1/watchlist/items HTTP/1.1
Host: dashboard.example
Cookie: dashboard_session=<opaque-session>
X-CSRF-Token: <session-bound-token>
Origin: https://dashboard.example
Content-Type: application/json

{"stockId":"stk_aapl"}
```

```http
HTTP/1.1 201 Created
Location: /v1/watchlist/items/stk_aapl
Cache-Control: private, no-store
Content-Type: application/json

{"stockId":"stk_aapl","addedAt":"2026-11-12T15:00:01Z","version":1}
```

This is the same synthetic first-add example as Lab 5. An immediate eligible repeat returns 200 with the same addedAt/version. Removal then returns 204; a fresh GET returns `{"items":[],"nextCursor":null,"version":2}`. It does not reset the list to version 0.

Every error has `{"error":{"code":"...","message":"..."}}`. Use 400 for invalid inputs or unusable cursors, 401 for missing/invalid session, 403 for CSRF/Origin rejection, 404 for unknown Stock on addition, 409 for inactive addition, 429 with Retry-After for caller throttling, and 503 for unavailable dependencies or uncertain commit. Unexpected server failures use 500 with the same envelope. The existing source returns 501 at its marked stub boundaries; no production success is simulated.

A Watchlist cursor is signed, expires after 60 seconds, and binds the operation, owner, list version, limit, and last `(added_at, stock_id)` tuple. Check authentication independently. A different owner, altered token, or changed version produces 400 without disclosing token contents. Page selection and version checking happen in the same authoritative snapshot. A mutation between pages forces restart at page one; ongoing churn may prevent a complete traversal, which is preferable to presenting a stale snapshot as current. Public Stock price enrichment may be newer or older than membership, within its separate freshness policy; it cannot add/remove entries.

## 5. Selected transaction algorithm

**A — serialize mutations on the owner's Watchlist row in the authoritative store.** The database must support durable transactions, unique owner/entry keys, and locking that prevents dirty reads. These are required capabilities, not a choice of a particular database product.

1. Verify the session, CSRF/Origin, request shape and rate budget before opening the transaction. Derive the owner pair from the verifier. No owner is accepted from the browser.
2. Establish or look up that owner's list under its unique owner key. Concurrent first additions use atomic create-if-absent/uniqueness conflict handling so they converge on one row; they must not both assume creation succeeded. An aborted creation conflict can be retried only within the response budget.
3. Lock the list for mutation, then reread its current version and membership. Use the same order in every mutation. Keep the row after it becomes empty so versions never reset. A removal when no list exists can instead return confirmed absence at an authoritative read point; a concurrent later addition is a later operation.
4. For addition, verify the authoritative Stock row and hold a compatible read lock through commit so a concurrent delisting is ordered before or after the addition. The collector updates Stock rows without acquiring Watchlist locks. No provider request or Redis lookup occurs inside this transaction. Removal does not depend on a current price or active flag.
5. Apply the state transition. Change the entry and increment version atomically only for an actual membership change. Preserve added_at on duplicates. Uniqueness checks remain a backstop, not a replacement for ownership.
6. Commit durably before returning 201/200/204. If the database confirms an abort, the state is unchanged by that attempt. If the commit result is uncertain, do not replay or claim rollback; report change_unconfirmed when possible.
7. Release resources and refresh owned membership. Read the leader using a new, consistent snapshot; do not reuse a snapshot from before the write. Give optional quote enrichment a bounded part of the remaining read budget.

Every private predicate includes the verified owner pair and the resolved internal list identity. Other users' list rows are never candidates. Returning an existing add result rechecks Stock eligibility, as in Lab 5. All fields in that response come from the transaction's ordering point.

Short lock waits use the remaining request budget. An internal retry is permitted only for a **known-aborted** conflict/deadlock, never an unknown commit. Cap retries at two additional attempts and stop earlier when the deadline cannot be met. This retry cap is a selected implementation assumption to test. A timed-out response cannot revoke a transaction that has already committed.

## 6. Normal sequence and precise success point

```mermaid
sequenceDiagram
    participant W as Web App
    participant A as Dashboard Application
    participant I as Authentication system
    participant L as Authoritative leader
    W->>A: POST owned addition with session and CSRF
    A->>I: Verify session and resolve owner
    I-->>A: Trusted issuer and subject
    A->>A: Validate input, CSRF, Origin, and admission
    A->>L: Begin, resolve owner list, lock list and check Stock
    alt Unknown or inactive Stock
        L-->>A: Reject and abort, no membership change
        A-->>W: 404 or 409
    else Eligible Stock
        A->>L: Insert if absent, increment version only if changed
        A->>L: Commit entry and version together
        L-->>A: Durable commit confirmed
        Note over A,L: Success is safe to report only here
        A-->>W: 201 created or 200 confirmed no-op
        W->>A: GET owned Watchlist without an old cursor
        Note over A,I: Verify identity again on the new request
        A->>L: Read owner membership and version in one new snapshot
        L-->>A: Committed entries and version
        A-->>W: Current owned list with bounded price enrichment
    end
```

Starting assumptions: the identity boundary is available, the request has valid credentials, and the leader can establish authority. Invalid identity/CSRF/input exits before private access. Price enrichment is omitted from the mutation path because it cannot decide whether the membership was committed.

## 7. Meaningful failure and recovery

```mermaid
sequenceDiagram
    participant W as Web App
    participant A as Dashboard instance A
    participant L as Authoritative leader
    participant B as Dashboard instance B
    W->>A: Add stk_aapl
    Note over A: Identity and request checks passed
    A->>L: Commit owned entry and version 1
    L-->>A: Commit acknowledgement
    Note over A: Process stops before delivering response
    Note over W: Outcome unknown, do not report rollback or replay
    W->>B: GET own Watchlist when access returns
    Note over B: Reverify identity before any private read
    B->>L: New owner-scoped snapshot
    alt No later mutation
        L-->>B: stk_aapl present, version 1
        B-->>W: Show current membership, clear pending indicator
    else A later remove committed
        L-->>B: Entry absent, version 2 or higher
        B-->>W: Show current absence, do not replay the old add
    else Leader cannot establish authoritative state
        B-->>W: 503, retain unconfirmed indication
    end
```

A refresh cannot establish which earlier network attempt succeeded. If a previous attempt is still running, its eventual commit can be ordered after the refresh; neither a timeout nor an empty read is cancellation proof. The client issues no automatic replay and treats the read as current at its snapshot, not as a historical completion receipt. A later deliberate action expresses the User's current intent and is ordered by its own transaction. If future product requirements demand strict per-intent cancellation/history or replay immunity after contrary actions, add a separately designed operation receipt/precondition contract; this version does not claim it.

| Failure case | State effect | Recovery and visible outcome |
| --- | --- | --- |
| Crash before commit | Uncommitted transaction is aborted by the database | Current authoritative read; no fabricated confirmation. |
| Acknowledgement/network timeout | Commit may have happened | Reconcile current list. If it cannot be read, keep Change could not be confirmed. |
| Duplicate concurrent adds | List lock orders them; one creates, the other observes existing eligible membership | One entry and one actual-change version increment. |
| Concurrent add/remove or two devices | Transactions establish a per-list order | Later committed state wins; clients refresh instead of assuming click order across devices. |
| Concurrent delisting | Stock lock orders eligibility update and addition | Add before delisting may succeed and later appear inactive; add after delisting returns 409. Removal still works. |
| Redis/public price read fails | No effect on committed membership | Read owned list with null quotes, within read deadline. |
| Identity outage, invalid cursor, cross-owner attempt | No authorised private access or mutation | Fail closed; never return stale private data as a fallback. |
| Leader fails / replica is behind | No safe private authority from an arbitrary replica | 503 until the leader recovers or verified lossless, fenced failover completes. |

## 8. Alternative and decision

Both alternatives must satisfy W-F1–W-F10 with the same three endpoints, records, errors, read-after-write rule, and uncertain-outcome policy.

| Criterion | A — Per-list transaction lock | B — Optimistic list-version compare-and-set |
| --- | --- | --- |
| How it works | Lock the owner list, decide from current state, and atomically commit membership/version. | Read version v and tentative state; conditionally advance v in the same transaction as the entry change. On conflict, abort the whole transaction and reread. |
| First list and Stock eligibility | Unique owner creation; Stock eligibility locked through add commit. | Same unique creation and Stock eligibility protection; version CAS alone does not protect delisting. |
| Concurrent changes | Wait within a bounded lock budget; serial order is explicit. | A competing version change forces a known rollback/retry; no partial membership write survives a failed CAS. |
| No-op | Preserve version and added_at. | Verify current state at the transaction ordering point; preserve version on a no-op. |
| Latency/capacity | Low conflict overhead for a small list; hot owners can queue. | Avoids waiting for many uncontended cases; hot owners can cause repeated aborted work. |
| Failure recovery | Unknown commit → authoritative reconciliation; no automatic replay. | Same recovery; retry only when abort is certain, never on lost commit acknowledgement. |
| Evidence needed | Test lock waits, concurrent first creation, duplicates and timeouts. | Test CAS conflicts, bounded retries and atomic rollback with the same workloads. |

**ADR W-01 — select A.** Context: one private list per User, a shared transactional authority, and no evidenced high write-concurrency requirement. The deciding reason is a simpler ordering point and easier reasoning about entry/version/eligibility invariants. The negative consequence is contention and head-of-line blocking for a hot list. Keep transactions short, perform no external calls while holding locks, and bound admission. B remains viable if contention measurements justify the additional retry machinery; neither option demonstrates the new mutation latency target without tests.

## 9. Implementation, validation, and release plan

1. Implement the verifier/CSRF adapter and owner-pair propagation; test rejection paths before exposing private routes.
2. Add logical uniqueness and transactional mutation/read support. Validate concurrent first-list creation, monotonic versions, and retained empty lists.
3. Implement signed owner/version-bound paging and source-time-safe optional quote enrichment. Keep all private responses `Cache-Control: private, no-store`.
4. Implement UI pending/reconciliation states and disable automatic mutation replay in clients, middleware, and the load balancer.
5. Run the acceptance cases below, then measure agreed workloads and failure recovery in a limited rollout. Record outcomes before claiming implementation acceptance.

| Test | Required acceptance result |
| --- | --- |
| Two owners, same subject under different issuers | Separate lists; every read/write stays within the verified owner pair. |
| Simultaneous first adds / duplicate same-Stock adds | One list; one entry; version advances only for actual changes. |
| Add → duplicate add → remove → duplicate remove | Versions 0 → 1 → 1 → 2 → 2; duplicate added_at unchanged; DELETE body absent. |
| Delisting concurrent with add | Result follows transaction order; inactive new addition rejected; existing entry remains removable. |
| Crash before commit and after commit before reply | No partial entry/version; no false success; current-state reconciliation works after restart. |
| Add acknowledgement lost, then a later remove | Refresh shows later absence; client never replays the old add automatically. |
| Confirm on instance A, read from B or another device | Change or a later committed state appears; lagging replica never supplies membership. |
| Mutation between pages / cross-owner or altered cursor | Reject continuation and restart; no stale or foreign private snapshot. |
| Price/Redis outage with healthy private leader | Owned membership remains intact; quote can be null. |
| Lost leader authority / verifier outage / full lock budget | Bounded failure, no private disclosure or guessed commit outcome. |

These are **planned business acceptance tests**. The executed review checks in REVIEW.md validate documents, arithmetic, Mermaid and the Lab 5 source contract; they are not substitutes for database concurrency or production tests. Application code is not required by this assignment.

Roll out server changes before dependent UI changes, keeping response additions compatible. Rollback may revert application code but must preserve the owner keys, entries and version history. Stop private writes during an unsafe authority/schema transition; never restore an older private snapshot while claiming confirmed writes survived.

## 10. Risks and open questions

| Risk / question | Owner | Next action | Answer or check required |
| --- | --- | --- | --- |
| Same-owner contention exceeds 2 s | Backend/performance engineer | Measure list sizes, write arrival rates and lock-wait distribution; compare A/B under the same load. | Before accepting the mutation SLO. |
| Unsafe failover loses acknowledged changes | Storage/operations engineer | Select durable acknowledgement and writer fencing; inject failure at the commit boundary. | Before production release; blocked until verified. |
| Existing authentication cannot guarantee stable issuer/subject or CSRF binding | Identity engineer | Confirm the verifier and Origin/CSRF contract, including revocation and outages. | Before implementing the adapter. |
| Product expects proof of a specific timed-out operation | Product owner + backend engineer | Confirm whether current-state reconciliation is sufficient; if not, design operation receipts and retention separately. | Before accepting this feature scope. |
| Very large/changing lists prevent traversal within cursor lifetime | Product owner + backend engineer | Measure list distributions and paging behaviour; agree a list-size or UX policy without silently truncating data. | Before pilot acceptance. |
| Sensitive owner/session data leaks through diagnostics | Backend/operations engineer | Redact tokens and private selections; test logs/traces on rejection and failure. | Before enabling production diagnostics. |

Oprea Alexandru owns this course document. The named engineering roles are proposed implementation responsibilities, not evidence that a production team has approved it.
