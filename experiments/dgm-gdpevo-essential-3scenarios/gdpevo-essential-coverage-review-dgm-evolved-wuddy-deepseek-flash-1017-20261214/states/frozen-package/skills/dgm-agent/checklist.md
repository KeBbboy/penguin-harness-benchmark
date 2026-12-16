checks:
  - Verify the output contract — one valid JSON value, exact template keys, no extra keys or commentary, and the required file or response path.
  - Verify types and enums — strings, numbers, booleans, arrays and nulls match the template; labels use permitted spelling and units.
  - Verify source truth — identifiers, dates, statuses, policy version, rate schedule and record values match the retrieved evidence as of the stated date.
  - Verify completeness — every requested routing, classification, criteria, packet, assistance, repricing or clinical field has an evidence-based value; unresolved items are not guessed.
  - Verify dates and arithmetic — deadlines start from the correct trigger and count the stated calendar or business time; units, modifiers, rounding, line amounts and totals recalculate.
  - Verify ordering and nulls — lists follow the required order, absent modifiers or values are null where permitted, and present empty lists are not replaced by null.
  - Verify cross-field consistency — determination, criteria, packet gaps, assistance status, letter or alternative and next action do not contradict one another.
  - Verify final state — JSON parses after the last edit and the saved file is the same object as the final response.