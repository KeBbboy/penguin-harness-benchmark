# Reflexion buffer

## Trial 1 (2026-12-14T11:41:00Z)
- Re-read every record the output depends on from the live API at the moment of deciding; use the local payload only to learn scope, candidate IDs, and the required shape, and never carry a status, balance, or amount over from it.
- Before writing any status or flag, state to yourself the evidence rule that makes it true (which record, which field, which comparison threshold) and apply that same rule to every listed ID so decisions stay consistent rather than case-by-case.
- Compute each derived amount from line-level records, keep full precision while summing, and round only at the final step; reconcile the per-item totals back to the reported aggregate before emitting them.
- Cover the candidate set completely and exactly once: every listed ID lands in the correct list, nothing outside the stated scope appears, and any count field matches the length of the list it summarizes.
- Distinguish "current system status" from "release decision" — a decision field must reflect the reconciled evidence (readiness, discrepancies, exceptions), and a source status that contradicts the evidence is itself an exception to report.
- Treat the answer template as a strict contract: copy key names, nesting, ordering, and value formats verbatim, sort every ID list ascending, format money to the stated precision, and parse the finished file once to confirm it is valid JSON with no extra keys or missing fields.
