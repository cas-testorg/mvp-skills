# Business Rules Extraction Example

Use `business-rules-extraction` to investigate the rules governing a bounded business capability.

Example request:

> Extract the business rules governing cart pricing, promotions, tax calculation, and checkout eligibility. For each rule, identify the supporting application evidence, classify the evidence state, derive acceptance criteria, and identify contradictions or behavior that requires additional validation.

Expected behavior:

- Establish the capability scope first.
- Use CoreStory to identify candidate business rules before navigating to individual files.
- Trace each rule to concrete implementation or configuration evidence.
- Produce a BR-XXX inventory.
- Preserve contradictions and unknowns rather than smoothing them over.
- Separate static evidence from any behavior requiring runtime validation.
