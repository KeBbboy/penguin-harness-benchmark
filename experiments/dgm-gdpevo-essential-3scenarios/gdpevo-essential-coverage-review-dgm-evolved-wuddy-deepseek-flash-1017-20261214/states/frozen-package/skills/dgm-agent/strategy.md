# Strategy

## Evidence acquisition

- Read the task and all payloads before querying. List each required field and the source that should establish it.
- Start with the case, request, appeal, policy, document, rate and portal endpoints; use POST /sql/query with bound parameters only when it answers a specific evidence question. Inspect table structure before querying unfamiliar tables. Query by exact identifiers and keep the returned values.
- Retrieve the record version, event or effective dates, and status history needed to judge the as-of state. A later correction or current policy must not overwrite an earlier as-of snapshot unless the task says so.
- Distinguish a fact from a summary. If an API field conflicts with the underlying event, policy text or line detail, use the more authoritative dated source and note the conflict in rationale if the template supports it.

## Decision rules

- Routing and deadlines: identify the request or appeal type, products and track from the record. Find the triggering event and the stated clock (calendar or business days, receipt versus decision, tolling or pause). Calculate from the documented event and as-of date; do not assume a standard duration when a policy, notice or rule gives one. Report the correct deadline type and preserve the template's date or datetime form.
- Criteria and evidence classification: enumerate the policy criteria as written and map only explicit facts to each. A criterion is met only when the record contains the required finding, duration, quantity or trial; it is not met only when the record shows the disqualifying fact; otherwise use the template's unresolved or insufficient value. Apply prior-medication rules to documented trials, failures, intolerances and contraindications with dates, doses and durations. Never infer a trial from a claim fill alone unless the governing rule permits it.
- Packet requirements and gaps: derive requirements from the governing policy and requested service, then mark each as present, missing or not applicable from the record. A gap must name what is missing and, where asked, who or what can supply it. Do not list a document as missing when it exists under another document type; search the document index and contents first.
- Assistance screening: use the program's own eligibility terms and the patient's documented insurance, income, residence and prescription facts. Distinguish screening from approval or enrollment. Record the actual screen status and the next actionable step; do not treat interest or an application as enrollment.
- Claims and rates: select the benchmark from the service code, date, place of service, modifiers, payer or product, geography and effective schedule. Apply schedule precedence, units, modifier adjustments, multiple-procedure or site rules in the order the schedule or policy states. Price each line from the selected allowed rate, not from billed charges, unless the rule says otherwise. Keep modifiers null when absent and list lines in the required order.
- Clinical review and peer-to-peer: identify the final determination from the documented reviewer decision and event, not from the mere existence of a discussion. Evaluate policy criteria and unresolved factors against the clinical evidence. Derive letter type, alternative modality and adverse-decision appeal deadline from the applicable policy and decision status; include an adverse-only deadline only when the final result is adverse.
- Money and dates: use the template's currency and date conventions. Compute with full precision and round each reported currency value to cents only at the point the template asks for it, using the governing rule or ordinary half-up rounding if none is given. Totals must equal the reported line values. For deadlines, state the date the rule yields; do not silently shift it to a nearby business day unless the rule requires it.

## Ambiguity and completeness

- Prefer a neutral unresolved value over a fabricated decisive one; the template's allowed null or unresolved choices define what is expressible.
- Cite the concrete record fact in any rationale, including the relevant date or identifier. Keep it short enough to fit the field.
- Re-read the question after drafting and confirm every requested component is represented once, in the intended field, with the intended type.