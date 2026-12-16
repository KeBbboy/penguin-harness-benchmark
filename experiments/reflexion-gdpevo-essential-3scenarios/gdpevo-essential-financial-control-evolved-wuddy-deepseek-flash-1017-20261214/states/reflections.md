# Reflexion buffer

## Trial 1 (2026-12-14T11:41:00Z)
- Re-read every record the output depends on from the live API at the moment of deciding; use the local payload only to learn scope, candidate IDs, and the required shape, and never carry a status, balance, or amount over from it.
- Before writing any status or flag, state to yourself the evidence rule that makes it true (which record, which field, which comparison threshold) and apply that same rule to every listed ID so decisions stay consistent rather than case-by-case.
- Compute each derived amount from line-level records, keep full precision while summing, and round only at the final step; reconcile the per-item totals back to the reported aggregate before emitting them.
- Cover the candidate set completely and exactly once: every listed ID lands in the correct list, nothing outside the stated scope appears, and any count field matches the length of the list it summarizes.
- Distinguish "current system status" from "release decision" — a decision field must reflect the reconciled evidence (readiness, discrepancies, exceptions), and a source status that contradicts the evidence is itself an exception to report.
- Treat the answer template as a strict contract: copy key names, nesting, ordering, and value formats verbatim, sort every ID list ascending, format money to the stated precision, and parse the finished file once to confirm it is valid JSON with no extra keys or missing fields.

## Trial 2 (2026-12-14T11:58:59Z)
- For every batch-review task, first list every endpoint the task names (requests, AP bills, payments, close-logs, vendor master, tickets, compliance) and pull the records for every candidate ID from all of them before judging any item; never decide an item from one collection alone.
- Treat a local snapshot or export as context only: for each candidate, recompute its current state from the live records, and when a row's state moved after the snapshot (late payments, reversals, partial-support determinations), mark that row for correction and use the live figures.
- Reconstruct each item's history in chronological order up to the stated review date, applying every event that occurred after the snapshot, and base the decision on the state as of the review date rather than the snapshot date.
- Separate "release decision" from "recorded status": derive readiness by testing the current evidence against the stated release criteria, and when a recorded status or local judgment conflicts with the live evidence, decide from the evidence and report the conflict as an exception.
- For vendor and account-change items, check both the vendor record and the compliance record for the relevant identifiers, determine whether the account change took effect before the payment, and verify whether verification is complete; place the item on hold when a change is unresolved or unverified.
- Derive every amount from line-level records (approved lines minus payments and credits), keep full precision while summing, round to two decimals only at the end, reconcile totals and count fields to the lists they summarize, sort all ID lists ascending, and parse the final file to confirm it matches the template exactly.
