---
name: business-rules-extraction
description: Extract, catalog, and validate business rules embedded across application code, configuration, metadata, batch assets, data structures, and integration artifacts using CoreStory Intelligence Layer evidence.
version: 0.1.1
type: corestory-playbook
status: draft
---

# Purpose

Build an evidence-backed inventory of application business rules so teams can understand, audit, modernize, test, or compare system behavior without relying on undocumented assumptions.

This skill is intentionally investigation-focused. It extracts what the application appears to require or enforce, traces each rule to supporting artifacts, distinguishes evidence from inference, and identifies where static application evidence is insufficient to establish behavior conclusively.

# When to Use

Use this skill when:

- Business logic is distributed across source code, configuration, metadata, batch jobs, mappings, copybooks, schemas, or integration assets.
- A team needs to understand what rules an existing application enforces.
- A modernization effort needs a behavioral contract before implementation begins.
- Generated user stories, technical user stories, specifications, or documentation need deeper validation against implementation evidence.
- An architect or SME needs to understand why a stated behavior should be believed.
- Similar entry points, tenants, channels, products, environments, or configurations may produce different behavior and the differences need to be cataloged.
- Acceptance criteria or test scenarios need to be derived from established business rules.

# When Not to Use

Do not use this skill when:

- The task is a localized defect investigation with a known failing behavior — use Agentic Bug Resolution.
- The task is broad application discovery without a specific business domain or capability — use Codebase Assessment.
- The task is to determine whether a requested new feature already exists — use Feature Gap Analysis.
- The task is to implement or modify application behavior.
- The task requires runtime telemetry, production traces, or execution evidence that is not part of the available CoreStory project. This skill may identify that such evidence is required, but it must not imply that CoreStory observed runtime behavior when it did not.

# Required Inputs

At minimum:

- CoreStory project or workspace context.
- Business capability, workflow, domain, technical user story, endpoint, transaction, program, or other scope to investigate.

Useful optional inputs:

- Existing user stories or technical user stories.
- Known business rules or SME assertions to validate.
- Acceptance criteria.
- Specific entry points, channels, configurations, tenants, populations, or environment variants to compare.
- Known source files, programs, services, tables, copybooks, JCL, mappings, or configuration artifacts.

If the requested scope is application-wide, decompose the work into coherent business capabilities or bounded workflows rather than attempting a single exhaustive pass.

# CoreStory Usage

Use CoreStory as the primary source of application understanding when authoritative project context is available.

Follow an Oracle-before-Navigator pattern:

1. Establish what CoreStory currently understands about the requested capability or workflow.
2. Identify candidate business rules and behavioral assertions.
3. Trace each candidate rule into the concrete artifacts that support, refine, or contradict it.
4. Retrieve only the additional source or relationship evidence needed to make the rule defensible.

Relevant evidence may include:

- Application source code
- Configuration and routing artifacts
- API and message mappings
- Copybooks and data structures
- Database schemas and SQL
- JCL and batch definitions
- CICS, IMS, MQ, or middleware configuration
- Generated CoreStory specifications
- Existing documentation contained in the project
- Cross-component dependency and call relationships

Do not treat generated documentation as sufficient proof when deeper implementation evidence is available.

# Evidence Model

Classify every extracted rule using one of these evidence states:

- `DIRECTLY_SUPPORTED` — executable or authoritative application artifacts directly establish the rule.
- `SUPPORTED_BY_CONFIGURATION` — configuration, metadata, mapping, or declarative artifacts establish the rule or a material part of it.
- `INFERRED` — available evidence strongly suggests the rule, but one or more relationships are not directly established.
- `CONTRADICTED` — available implementation evidence conflicts with another specification, comment, document, SME assertion, or previously generated rule.
- `INSUFFICIENT_EVIDENCE` — an essential part of the rule cannot be established from the available project evidence.
- `REQUIRES_RUNTIME_VALIDATION` — static application evidence can define the hypothesis or expected behavior, but execution evidence is required to determine whether the behavior occurs under real runtime conditions.

Do not upgrade an inferred or unverified relationship simply because it is plausible.

# Optional contract-aware output

When the user explicitly requests Shared Analytical Artifact Contract output, read bundled `artifact-contract.md` before extraction. If unavailable, report installation gap and stop contract-mode work. Otherwise preserve the existing workflow and output below. Contract mode adds packaging, not broader discovery.

- Establish investigation ID, artifact ID and document revision with user-approved scope; check supplied manifest for collisions, disclose if unavailable. One artifact identity for the whole deliverable, not one per rule. Use mode BUSINESS_RULES_EXTRACTION and assembly_status not_applicable. Record all required envelope fields, unknown explicitly, including source index/local revisions separately and working tree status. Never infer alignment.
- Register supplied analytical inputs with pinned identities and source revisions; legacy wrappers only for legacy inputs. If consuming upstream material, follow contract consumer procedure including exact disposition reconciliation. If no inputs or ledger, state that explicitly.
- Keep BR-XXX identifiers unique and stable within artifact. Split independently testable decisions where material; preserve predicates, exceptions and ordering. Each rule has assertion kind, original evidence state, verification status, qualified upstream references where applicable, and available source path/range/revision; explicitly mark missing precision. Inherited evidence is REPORTED; source corroboration requires actual source inspection in this workflow. No invented citations or runtime claims.
- Give each acceptance scenario a unique BR-AC-XXX ID, linked BR IDs, preconditions, expected outcome, evidence/test status (design only unless execution evidence supplied). Provisional scenarios remain provisional. Assign material gaps BR-G-XXX IDs. Preserve conflicting assertions and proposed behavior separately; use exact qualified ledger endpoints and defined relationship vocabulary. Incompatible revisions are gaps, not supersession. Do not silently accept refinements.
- Return envelope, scope, input registry, existing rule inventory and acceptance scenarios, gaps, applicable ledger and disposition inventory, and proposed manifest entry for the single artifact. Use artifact-id@revision#local-id for cross-artifact references; check exact IDs, scenario predicates, evidence classifications and all targets before finalizing. No manifest or artifact writes, upload, commit, test execution or downstream skill execution without explicit authorization; return complete Markdown in conversation by default. No claim of exhaustive coverage or independent verification.

# Workflow

## 1. Establish Scope

Identify the business capability or workflow being investigated and define its boundaries.

Capture:

- User or actor
- Entry point or trigger
- Business outcome
- Known variants or configurations
- Relevant generated stories/specifications, if available

## 2. Establish the Current Behavioral Hypothesis

Use CoreStory to summarize what the application is believed to do within the selected scope.

If a Technical User Story, User Story, PRD, Tech Spec, or existing rule inventory exists, use it as a starting hypothesis rather than unquestioned truth.

## 3. Extract Candidate Rules

Identify rules that govern:

- Eligibility and validation
- Routing and selection
- Calculations and transformations
- State transitions
- Error and exception behavior
- Data access and persistence
- Authorization or entitlement behavior
- Configuration-driven behavior
- Channel, tenant, population, product, or environment variation
- Defaults, constants, thresholds, and fallback behavior

Prefer explicit conditional statements that can be challenged and verified.

## 4. Trace Each Rule to Evidence

For every candidate rule, trace the relevant path far enough to establish why the rule exists.

Where applicable, identify:

- Entry point
- Request/message/input mapping
- Configuration or routing decision
- Program, service, module, or handler
- Business logic condition
- Data structure or copybook
- Database or downstream dependency
- Response/output mapping
- Error or exceptional path

Record concrete artifact names and the relationship each artifact proves.

## 5. Compare Conflicting Evidence

When comments, generated specifications, documentation, configuration, and executable logic disagree:

- Record the contradiction explicitly.
- Prefer executable or authoritative implementation evidence when determining what the current application appears to do.
- Do not silently rewrite the original assertion.
- Identify what would need to be corrected or reviewed by a domain expert.

## 6. Evaluate Variants

If multiple channels, tenants, populations, configurations, environments, or sibling implementations exist, compare only those variants supported by available evidence.

For each variant, identify:

- What selects the variant
- Which artifacts differ
- Which business rules are shared
- Which rules diverge
- Whether input semantics, persistence, currency, data model, error handling, or output semantics change

Do not imply that a demonstrated variant model proves unobserved variants in another environment.

## 7. Derive Acceptance Criteria

For each sufficiently supported business rule, derive concise acceptance criteria that describe observable behavior rather than implementation details.

Acceptance criteria should state:

- Preconditions or inputs
- Relevant configuration or state
- Expected business outcome
- Expected error or exception outcome when material

If the rule is inferred or contradicted, mark the acceptance criteria as provisional.

## 8. Identify Validation Requirements

Separate what static application evidence can establish from what would require additional validation.

Examples of additional validation evidence include:

- Known input/output examples
- Existing automated tests
- SME confirmation
- Production or test logs supplied separately
- Runtime traces supplied separately
- Golden-master results
- Contract-test results

Never state that CoreStory executed, instrumented, or observed the running application unless such evidence was explicitly provided and is part of the investigation.

## 9. Produce the Business Rules Inventory

Assign stable identifiers in `BR-XXX` format within the output.

Group related rules by capability or workflow rather than source file.

# Required Output

Provide:

## Scope

- Capability/workflow investigated
- Entry point(s)
- Relevant variants/configurations
- Existing specification or story used as the starting hypothesis

## Behavioral Summary

A concise description of the end-to-end behavior supported by the evidence.

## Business Rules Inventory

For each rule:

### BR-XXX — <Rule Name>

- **Rule:** A concise, testable statement of behavior.
- **Evidence State:** One of the defined evidence states.
- **Business Context:** Why the rule matters or what outcome it governs.
- **Conditions / Inputs:** Preconditions, inputs, configuration, or state.
- **Behavior / Outcome:** What the application does.
- **Evidence:** Specific files, programs, mappings, tables, copybooks, configuration, or CoreStory findings supporting the rule.
- **Evidence Path:** The relevant relationship chain when the rule spans multiple artifacts.
- **Acceptance Criteria:** Observable criteria derived from the rule.
- **Contradictions / Unknowns:** Conflicting evidence or unresolved relationships.
- **Validation Needed:** Any SME, test, or runtime evidence needed before the rule can be treated as verified.

## Variant Comparison

When applicable, summarize how rules differ across supported entry points, channels, configurations, tenants, populations, environments, or sibling implementations.

## Contradictions and Gaps

List:

- Generated specifications that differ from implementation evidence
- Documentation/comments that differ from executable logic
- Missing or unresolved relationships
- Areas requiring domain-expert review
- Areas requiring runtime validation

## Recommended Next Steps

Recommend the smallest logical next workflow, such as:

- Additional Business Rules Extraction for another capability or variant
- Spec-Driven Test Generation for supported acceptance criteria
- Behavioral Verification when comparing an existing implementation to a modernized implementation
- Feature Gap Analysis when the investigation exposes a missing requested capability
- Human/domain-expert review for contradicted or unresolved rules

# Guardrails

- Ground every business rule in available application evidence.
- Distinguish generated specifications from underlying implementation evidence.
- Do not describe static call/dependency reconstruction as runtime tracing.
- Do not invent tenant, channel, population, configuration, or execution variants that are not represented in available evidence.
- Do not claim exhaustive rule coverage unless scope and evidence support that conclusion.
- Do not equate source references with behavioral proof when the referenced artifact only establishes part of the path.
- Do not suppress contradictions between generated documentation and executable logic.
- Prefer executable behavior over comments when they conflict, while preserving the contradiction in the report.
- Treat `INSUFFICIENT_EVIDENCE` and `REQUIRES_RUNTIME_VALIDATION` as valid outcomes.
- Do not modify application code as part of extraction.

# Completion Criteria

The extraction is complete for the selected scope when:

- The capability/workflow boundary is clear.
- Candidate rules have been converted into explicit BR-XXX statements.
- Each rule has an evidence state.
- Material rules have concrete supporting artifacts or are explicitly marked unresolved.
- Cross-artifact rules include an evidence path.
- Relevant supported variants have been compared.
- Contradictions and unknowns are documented.
- Acceptance criteria have been derived for sufficiently supported rules.
- Runtime or SME validation needs are clearly separated from static evidence.
- The next workflow, if any, is identified without being executed automatically.

# Core Principles

- Business rules define the behavioral contract.
- Understanding precedes implementation.
- Generated specifications are hypotheses to validate, not unquestionable truth.
- Evidence beats plausibility.
- Contradictions are valuable findings.
- Static evidence and runtime validation are different things.
- Use CoreStory to establish application-wide context, then retrieve only the evidence needed to defend each rule.
