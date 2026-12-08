# Lab 6 — Requirement mapping and review evidence

**Student:** Oprea Alexandru · **Group:** InfA241 · **Review date:** 2026-12-08

## Assignment coverage

The reviewed teacher revision is `615b76977b2af015361cc80eccfc4b0b210639bc`. The task is the sixth laboratory folder, although its document heading says Lab 10. Both required deliverables are complete design proposals, with production dependencies and acceptance gates stated explicitly.

| Required content | Location |
| --- | --- |
| Problem, scope, actors, goals, non-goals and constraints | [System design](./SYSTEM-DESIGN.md), section 1; [feature design](./FEATURE-DESIGN.md), section 1 |
| MUST, SHOULD and MUST NOT requirements | Both documents, section 2 |
| Quality measures, targets, operating conditions and assumptions | System section 3; feature section 2 |
| System View, overview Container View and authoritative state | System section 4 |
| Main journey, external dependencies, success point and failure effect | System section 5 |
| Two viable whole-system arrangements, deciding reason and negative consequence | System section 6, ADR S-01 |
| Bounded feature beyond isolated CRUD | Feature sections 1 and 3–7: concurrent owned changes, versioned paging and uncertain outcomes |
| Feature containers, important stored data, access and correctness | Feature sections 3–5 |
| Normal sequence and meaningful failure/recovery sequence | Feature sections 6–7 |
| Two viable solutions to the same feature and explained choice | Feature section 8, ADR W-01 |
| Implementation preparation, risks, owners, next actions and resolution gates | System section 7; feature sections 9–10 |
| Standalone required files and full README presentation | SYSTEM-DESIGN.md, FEATURE-DESIGN.md and [README.md](./README.md) |

## Review of the previous five laboratories

| Laboratory | Finding and improvement |
| --- | --- |
| [1](../lab-1/README.md) | Clarified rejection of unsupported exchanges instead of confusing out-of-scope input with a valid empty result. Corrected consistency wording: a later committed change counts even when its acknowledgement is lost. |
| [2](../lab-2/README.md) | Recomputed workload, storage and record-size arithmetic. Preserved the dated research snapshot and made clear that paginated API fan-out needs new workload measurements and that original sample sizes are not a final physical schema. |
| [3](../lab-3/README.md) | Documented evolution from the baseline verifier to the Lab 5 external owner reference and Lab 6 trust-boundary assumption. Removed speculative local-password wording; clarified lost-response reconciliation. |
| [4](../lab-4/README.md) | Clarified that cached canonical History and HTTP pages are different representations. Distinguished the supplied price-only capacity case from mixed API capacity, and identified durable private-state failover as an unresolved release gate. |
| [5](../lab-5/README.md) | Added required quote display deadline `recheckAt` and uncertain-commit 503 examples. Aligned current membership version, retention and previous-session price comparison with the design. Clarified overview fan-out and browser revalidation. Regenerated OpenAPI, strengthened contract checks, pinned the direct JSON Schema dependency, and exposed the full solution in README. |

## Checks executed for this revision

- Recalculated steady/opening traffic at 300, 3,000 and 30,000 Users; the original figures remain 79.2/792/7,920 steady RPS and 103/1,030/10,296 opening RPS including margin.
- Recomputed the exact original sample JSON byte lengths, baseline raw storage of 769,878,384 bytes, retention/sensitivity variants, and the 51.48 / 2,077.2-second downtime budgets. These are calculations from documented assumptions, not production measurements.
- Rechecked the Lab 4 sizing case: four applications leave 750 price RPS after one loss; three read replicas leave 800 after one loss, both above 720. No cache-hit or write-leader contribution is assumed.
- Validated OpenAPI 3.1 and all **8 operations / 70 request-response examples**. Passed deterministic regeneration, authentication/CSRF stub checks, 24 query/path cases, 6 invalid-body cases, 26 monetary-schema cases, first-write version consistency, quote deadline/uncertain-mutation assertions and bodyless DELETE 204. Ran in a fresh Python 3.12 environment installed from the pinned requirements.
- Compared every Lab 5 JSON example in the written solution with source examples.
- Rendered **17 distinct Mermaid diagrams** from Labs 1 and 3–6 using Mermaid 11.12.2 and headless Chromium. All rendered successfully; visually inspected the new container and normal-change diagrams. README copies repeat existing diagrams and are not counted again.
- Loaded the generated document in **Swagger UI 5.30.2**. Verified eight operations, filtered and empty Stock examples, the shared 400 error, required `recheckAt`, and the mutation `change_unconfirmed` 503 example. No browser script errors occurred. See [Lab 5 inspection record](../lab-5/VIEWER-CHECK.md).
- Checked repository-relative links, Markdown fence balance, README/full-document agreement and the publication file manifest. Teacher materials and existing image/evidence files are preserved.

Reproduce the source-contract checks from `lab-5`:

```sh
python -m pip install -r requirements.txt
python generate_openapi.py
python check_contract.py
```

## Evidence boundaries

Lab 2's historical instrument count and existing research images remain dated evidence; this review did not recreate the original provider snapshot or claim a new live count. Lab 4's existing Redis transcripts are retained, not represented as newly executed sessions.

Lab 5 intentionally provides schema/source stubs. This review does not claim a working authentication adapter, provider integration, database transaction implementation, measured production latency, or achieved availability. The business acceptance cases in the feature document are implementation requirements to execute later. Their explicit owners and gates separate a complete course design from unverified production claims.
