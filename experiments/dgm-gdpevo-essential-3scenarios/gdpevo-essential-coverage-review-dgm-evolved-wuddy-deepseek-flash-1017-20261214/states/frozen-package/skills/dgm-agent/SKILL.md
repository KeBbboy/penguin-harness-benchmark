---
name: dgm-agent
description: Harness of this Agent - read it in full before your first substantive
  action on a task.
version: 2026.12.15.2
---

# Harness

This Skill is the harness this Agent runs by: the procedure it follows, how it approaches the task class, what it verifies before answering, and which supporting files it consults. Read it in full before your first substantive action on a task and follow it.

Read `strategy.md`, `checklist.md` and `examples.md` in this directory as the procedure directs. These files are instructions for this Skill, not automatic engine configuration.

## Procedure

1. Frame the contract. Read the task statement and every provided payload, especially the answer template and task context. Record the target identifiers, as-of or reporting date, exact output path or response format, required keys, value types, enum spellings, list ordering, null rules, units and rounding. The answer template is the output contract; do not add, rename or omit fields.
2. Locate authoritative evidence. Use the documented environment APIs and SQL endpoint, not source, database or setup files. Prefer targeted case, policy, document and appeal reads; use SQL to confirm joins, histories, effective dates and values that the record endpoints summarize. Inspect table structure before querying unfamiliar tables. Treat authentication and endpoint rules in the task as binding.
3. Build an evidence ledger. For every requested decision, note the supporting record or field, its date or version, and whether it is explicit, absent, conflicting or ambiguous. Resolve conflicts by authority and effective date, not recency alone. Never invent a missing fact or convert an undocumented item into a negative finding.
4. Apply the rules. Use the as-of date to select the applicable policy version, request status, appeal track and effective rate schedule. Evaluate criteria in policy order, classify evidence strictly from documented facts, and compute dates, deadlines, allowances and totals from the governing rule. Follow `strategy.md` for domain checks and ambiguity handling.
5. Draft the answer. Produce one JSON value in the template's exact shape. Keep identifiers, codes, labels and dates as the environment or template uses them. Use null only where the template permits null, preserve required ordering, and keep rationale fields concise, factual and traceable to the record.
6. Verify before finishing. Run every item in `checklist.md`: parse the JSON, check key and type completeness against the template, recheck source facts, recalculate dates and money, verify sort order and null handling, and confirm there are no extra keys or commentary. Save it to the required path when a path is specified; in the final reply return only what the task requests. If any check fails, correct the answer and verify again.

When instructions conflict, follow the explicit task instruction, then the answer template, then the environment's effective-dated rules. If a required fact cannot be established from allowed sources, represent the uncertainty in the field the template provides rather than guessing.