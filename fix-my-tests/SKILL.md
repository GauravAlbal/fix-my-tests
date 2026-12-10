---
name: fix-my-tests
description: >
  Diagnoses a repository's test suite read-only by deriving product risks and
  required evidence capabilities before inspecting existing tests, qualifying
  oracle independence and failure exposure, and recommending what to keep,
  repair, add, or prune. Use when tests feel missing, hollow, flaky, slow,
  redundant, over-mocked, implementation-coupled, or green without proving
  product behavior, or when pruning junk tests or adding missing coverage
  under explicit mutation grants (prune, add, prune_and_add). Do not use for a
  single claim-check verdict (use verify) or requirement completion checks
  (use done).
license: CC-BY-4.0
metadata:
  author: Gaurav Albal
  version: "0.7.2"
  shape: "loader"
---

# Fix My Tests

## Moment

Something about a repository's tests feels wrong, or an operator needs to know which failures would go uncaught and which green tests prove nothing before trusting the software.

## Mode and write boundary

| Operator asked to | Mode | Target writes |
| --- | --- | --- |
| audit / evaluate / ask what tests prove or miss | `diagnose` | none (read-only) |
| prune / delete junk / remove hollow tests | `mutate`, grant=`prune` | after ledger is shown |
| add missing tests / close coverage gaps | `mutate`, grant=`add` | after ledger is shown |
| fix them / prune and add | `mutate`, grant=`prune_and_add` | after ledger is shown |

Default to `diagnose` and never modify target files unless the operator explicitly grants `prune`, `add`, or `prune_and_add` with a named scope. Intersect **grant × actual action** before prioritizing repairs:

- `add` never removes or weakens assertions and never consolidates (`C`) or deletes (`D`).
- `prune` never adds new-risk coverage (`A`) or broadens product changes; safe pruning that requires a missing keeper stays blocked and is reported.
- Repair mark `F` is assertion/oracle/instrument repair, not a wildcard around grants. Urgency does not expand permission.
- Even under `prune_and_add` ("fix them"), never delete a test to hide a real product bug, and never alter production behavior unless the operator named that owner and intended change.

## Scale

Default to **tiny** (single area: one writer, skip campaign scaffolding, execute at most one tranche if granted). Escalate to **campaign** only when the diagnosis names a whole subsystem or many files (still one writer per file, one reported tranche at a time).

## Non-negotiable order and cold analysis

Derive risks from the product **before** letting existing tests define what matters:

```text
PRODUCT SURFACE -> MATERIAL BAD OUTCOME -> CLAIM / HARD INVARIANT
  -> FAILURE MECHANISM -> REQUIRED EVIDENCE CAPABILITY
  -> EXISTING EVIDENCE -> QUALIFICATION -> PORTFOLIO STATUS
```

- **Cold evidence:** Open current production, test, and instrument bytes before making claims. Memory, prior summaries, and test names are not evidence; unread paths stay `UNKNOWN`. Parent opens every test marked `QUALIFIED`, `KEEP`, or `DELETE_CANDIDATE`. Read-only subagents may inspect independent files only if delegation guarantees no target writes.
- **Hard invariants:** Properties such as payment integrity, authorization, and data durability cannot be offset by passing tests elsewhere.
- **Qualification:** Green `UNQUALIFIED` tests carry zero blocking authority. A mock cannot establish a claim across the seam it replaces. Pass-after-fail retries indicate flake or invalid instrumentation, not a clean pass. Expected values computed by mirroring production logic are `COMMON_MODE`, not independent correctness proof.

## Inline example (tiny diagnosis shape)

Suppose `bill.py` runs `verify_signature(event)`, `ledger.insert(event.id)`, and `stripe.charge(event.amount)`, while green tests check `assert charge`, a mocked `stripe.charge.called`, and duplicate-delivery `len(ledger.rows) == 1`:

- **Product risks first:** `RA-01` (`HARD_INVARIANT`) retried webhook double-charges customer; `RA-02` (`HARD_INVARIANT`) unsigned webhook grants entitlement; `RA-03` (`HARD_INVARIANT`) crash between ledger insert and charge leaves disagreement.
- **Qualify tests against risks:** `test_charge_calls_stripe` asserts its own mock (`UNQUALIFIED` / `COMMON_MODE` for charging). `test_duplicate_delivery_no_second_row` qualifies only ledger uniqueness (`UNDERCOVERED` for `RA-01`: one ledger row != one external charge). `RA-02` and `RA-03` are `GAP` (no fabricated `EV-` rows).

## Progressive references

Load only what the current task requires; do not preload all files upfront for a routine tiny diagnosis:

- **Risk lenses, mechanism taxonomy, oracle rules:** [references/RISK_METHOD_MATRIX.md](references/RISK_METHOD_MATRIX.md) (load when deriving failure mechanisms, combinatorial interactions, or contested oracle independence).
- **Full protocol and §14 output schema:** [references/PROTOCOL.md](references/PROTOCOL.md) (load for multi-area suites, execution cadence checks, or formal sitting fields).
- **Grant-gated edits and preservation proof:** [references/MUTATE.md](references/MUTATE.md), plus [references/PRUNE.md](references/PRUNE.md) for deletions (load only after diagnosis when an explicit grant matches).
- **Disputed marks or post-diagnosis plans:** [references/PRINCIPLES.md](references/PRINCIPLES.md) when a mark is contested; [references/VERIFICATION_MAP.md](references/VERIFICATION_MAP.md) when an implementation roadmap is requested; [assets/TINY.md](assets/TINY.md) for a full worked output example.

## Exit

- In `diagnose`: emit `Identity`, `Risks` (`RA-NN`), `Capability`, `Evidence` (`EV-NN`, omitting missing tests), `Portfolio`, `Dispositions`, `Boundary`, `First moves` (at most five), direct `Answer` (separate from repair priority), and **one** first-repair exit (`MINIMUM_FLOOR_NEEDED`, `TESTS_NEED_REPAIR`, `EVIDENCE_GAPS_FIRST`, `INSTRUMENTS_FIRST`, `BINDING_FIRST`, `CLEANUP_READY`, `NEEDS_MORE_EVIDENCE`, or `NO_MATERIAL_CHANGE`).
- In `mutate`: show the ledger before editing, apply one authorized tranche (`D`/`C` then `F` then `A`), run the mandatory production-line mutation preservation proof for every deletion, report carried evidence and remaining out-of-grant dependencies, and stop.
- Never invent coverage percentages, health scores, time savings, or safety certifications.

## Slot map

- **Proposition**: [references/PROTOCOL.md: Governing question](references/PROTOCOL.md#governing-question)
- **Minimum evidence**: [Non-negotiable order and cold analysis](#non-negotiable-order-and-cold-analysis); [references/PROTOCOL.md §1](references/PROTOCOL.md#1-orient-without-letting-tests-define-the-problem)
- **Decision contract**: [references/RISK_METHOD_MATRIX.md: Governing law](references/RISK_METHOD_MATRIX.md#governing-law); [references/PROTOCOL.md §9–11](references/PROTOCOL.md#9-produce-consequential-dispositions)
- **Procedure**: [Mode and write boundary](#mode-and-write-boundary); [references/MUTATE.md](references/MUTATE.md)
- **Gotchas**: [references/PRINCIPLES.md: Hot 6](references/PRINCIPLES.md#hot-6); [references/PROTOCOL.md §12 stop rule](references/PROTOCOL.md#12-dogfood-readout-and-stop)
- **Why this shape**: [Mode and write boundary](#mode-and-write-boundary) locks read-only safety first while [Progressive references](#progressive-references) keep deep protocol schemas out of context until needed.
