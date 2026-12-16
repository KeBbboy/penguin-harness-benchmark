# Reflexion buffer

## Trial 2 (2026-12-14T11:09:59Z)
- For every item in the input queue, pull all linked entities the task names (customer, line, bill, plan, device) and reconcile their statuses and flags before choosing the next operation.
- Treat follow-up operations as a required part of the answer: for each item, explicitly test whether the resolved records trigger a secondary action and include it whenever the conditions hold.
- When asked for a structured response package, resolve every requested element—incident identity, exact failed time window, root-cause component, credit amount, owners, and response artifacts—to a concrete record or a stated arithmetic derivation, and cross-check the elements for consistency.
- Compute durations, time windows, and credit amounts from raw timestamps and stated terms rather than estimating, and recompute each derived value before writing it.
- Mirror the answer template exactly: cover every required key, use the permitted enumerated values, and confirm the output contains one complete entry for each item in the input queue with nothing omitted or invented.
- Before finalizing, walk the template field by field and verify each value is directly supported by a record retrieved from the service.
