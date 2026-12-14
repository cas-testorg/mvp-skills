---
name: behavioral-test-coverage
description: Generate and validate behavioral test coverage from CoreStory business rules, acceptance criteria, invariants, and application specifications without mirroring implementation details.
version: 0.1.1
type: corestory-playbook
status: draft
---

# Purpose

Turn an evidence-backed behavioral contract into focused executable tests that verify what the application is expected to do rather than how the current implementation happens to do it.

This skill is the behavioral-testing workflow within Spec-Driven Test Generation. It is intentionally specification-first: establish the rules and acceptance criteria before inspecting local test code or generating tests.

# When to Use

Use this skill when:

- Business Rules Extraction has produced a BR-XXX inventory and supported rules need executable coverage.
- A bounded capability has important business logic with weak or unknown test coverage.
- A refactor, migration, modernization, or dependency change needs a regression safety net.
- Existing tests appear coupled to implementation details rather than observable behavior.
- A team needs to map business rules to existing, missing, and proposed tests.

# When Not to Use

Do not use this skill when:

- Business rules are still contradicted, unresolved, or insufficiently evidenced. Resolve those rules first.
- The task is to implement a new feature — use Feature Implementation.
- The task is to compare a legacy and modernized implementation for parity — use Behavioral Verification.
- The application has no existing test framework and the task would require designing test infrastructure from scratch.
- The request is primarily journey-level UI/API end-to-end testing — use E2E Test Generation when implemented.

# Required Inputs

At minimum:

- CoreStory project or workspace context.
- A bounded capability, domain, or workflow.
- Supported business rules, acceptance criteria, invariants, or specification evidence.
- Local source repository and existing test framework/conventions.

Preferred input:

- A prior Business Rules Extraction result with BR-XXX identifiers and evidence states.

# Rule Eligibility

A business rule may be converted directly into a generated behavioral test when its evidence state is:

- `DIRECTLY_SUPPORTED`
- `SUPPORTED_BY_CONFIGURATION`

A rule may be included only as a provisional or pending test specification when its evidence state is:

- `INFERRED`
- `REQUIRES_RUNTIME_VALIDATION`

Do not automatically generate a normative passing test from a rule marked:

- `CONTRADICTED`
- `INSUFFICIENT_EVIDENCE`

Route those rules to SME review, additional Business Rules Extraction, or a focused investigation before freezing them as expected behavior.

# CoreStory Usage

Use CoreStory as the specification expert before reading implementation details for the purpose of test design.

1. Identify the relevant BR-XXX inventory or equivalent specification.
2. Confirm the business outcome, preconditions, variants, invariants, error behavior, and acceptance criteria.
3. Identify only the application relationships needed to understand observable test boundaries.
4. Inspect the local repository after the behavioral specification is established to learn existing test conventions and available seams.
5. Use CoreStory again when a generated test exposes ambiguity or a failing assertion challenges the specification.

Do not derive expected behavior solely from the same implementation that the test is intended to verify.

# Opt-in contract-aware design-only workflow (v0.1.1)

When explicitly requested, use BEHAVIORAL_COVERAGE_DESIGN with Shared Analytical Artifact Contract v0.1. Read bundled artifact-contract.md or stop. This mode overrides normal generation/execution and completion requirements: inspect existing tests read-only when authorized, design scenarios only, never write or run tests. Other workflows remain unchanged.

- Establish artifact identity, pinned inputs, manifest collision check or disclosure, scope, exclusions, source revisions separately, working tree status, bounded compatibility and limitations; assembly_status not_applicable. Reuse upstream specifications before targeted CoreStory or local test discovery. No server mutations, broad rediscovery, writes, commits or automatic downstream execution.
- Separate normative behavioral assertions supported by an established specification from CURRENT_STATE characterization candidates derived from reported implementation, and PROPOSED/HYPOTHETICAL change scenarios. DIRECTLY_SUPPORTED source behavior alone does not establish approved business intent. Contradicted or insufficiently evidenced normative rules remain PENDING_RULE_REVIEW; separately label characterization of supported executable behavior, never freeze disputed intent. Preserve original evidence state, assertion kind, qualified references, exact citations, predicates, exceptions, concrete values and verification; inherited evidence REPORTED, newly inspected claims SOURCE_CORROBORATED only where actually supported.
- Use unique BTC-C-XXX coverage findings, BTC-S-XXX design scenarios, BTC-G-XXX gaps. Map each scenario to explicit upstream findings and relevant field/transition/node/edge IDs, observable preconditions, trigger, inputs, expected outcome, variant, oracle type (normative, characterization, provisional), proposed test seam and execution NOT_RUN. Preserve distinct null-sale methods, conditional retention, transient/mapped values, currency-zero getters, duplicate collection cleanup versus entity removal when relevant. Do not infer database commit/reload from mapping or assignment.
- Existing coverage classifications require actual test assertion evidence, not method names or reachability. If not inspected or search insufficient, report UNKNOWN (design-mode extension), not UNCOVERED. Cite inspected tests with path/range/revision and identify exact conditions asserted; separate static coverage from execution. No fabricated tests or results. Report search scope and limits.
- Independently enumerate expected material upstream identifiers per artifact/category (including nodes, edges, fields, transitions, rules, scenarios, gaps and ledger). Emit one compact disposition per qualified ID with explicit defined local target or reason for exclusion/unresolved. No grouped ranges, generic destinations or empty-ledger pseudo-records. Many-to-one allowed only with preserved semantic distinctions; not every structural record requires a test. Compare expected and actual sets, report missing/duplicate/unexpected/invalid destinations and repair or disclose incomplete accountability. Preserve original scenario identities and concrete conditions. Do not recursively count upstream disposition rows as new findings.
- Preserve original ledger identities and PROPOSED dispositions; exact qualified finding endpoints for new relationships, disclose missing inherited endpoints without invention. No silent acceptance. Use only contract relationship tokens and separate disposition.
- Return complete contract envelope, input registry, scope/activity, coverage matrix, scenario designs, citation-linked findings, gaps, ledger, individual dispositions, reconciliation and proposed manifest entry. Report design-only completion separately from test coverage and execution; generated files none, executed tests zero, all proposed scenarios NOT_RUN. No target coverage percentage unless supplied. Verify local destinations and semantic fidelity before finalizing.

# Workflow

## 1. Establish Test Scope

Select one bounded capability or domain per session.

Record:

- Capability/workflow
- Entry point(s)
- Relevant BR-XXX rules
- Supported variants
- Existing acceptance criteria
- Rules excluded because they are contradicted or unresolved

## 2. Build the Behavioral Contract

For each included rule, express:

- Given / preconditions
- When / trigger or input
- Then / observable outcome
- Error or exception outcome where relevant
- Variant/configuration context where relevant

Prefer externally observable behavior and state changes over internal method calls.

## 3. Discover Existing Test Conventions

Inspect the local repository to identify:

- Test framework
- Test locations and naming
- Fixture patterns
- Setup/teardown conventions
- Assertion style
- Integration test infrastructure
- Existing mocks/stubs and whether they are required at the system boundary

Match existing conventions rather than introducing a parallel testing style.

## 4. Map Rule Coverage

For each eligible BR-XXX rule, classify coverage as:

- `COVERED` — existing tests substantively verify the behavioral contract.
- `PARTIALLY_COVERED` — some conditions or outcomes are covered.
- `UNCOVERED` — no meaningful behavioral test exists.
- `BLOCKED` — test cannot be generated or executed because required infrastructure, fixtures, or environment are unavailable.
- `PENDING_RULE_REVIEW` — expected behavior is contradicted or unresolved and must not be frozen into a test yet.

Do not count an implementation-mirroring test as full behavioral coverage merely because it touches the same code.

## 5. Design Tests Before Writing Them

For each uncovered or partially covered eligible rule, propose test cases that cover:

- Normal behavior
- Boundary values
- Negative/error behavior
- Meaningful configuration or variant differences
- Invariants that must remain true across refactors

Keep the planned set focused. Prefer 10–30 high-value cases for one domain over exhaustive low-value permutations.

## 6. Generate Tests

Write tests in the existing project framework and conventions.

Tests should:

- Assert observable business outcomes.
- Reference BR-XXX identifiers in comments or test descriptions when practical.
- Avoid asserting private method names, call counts, or internal wiring unless that behavior itself is the contract.
- Avoid duplicating the production algorithm inside the test.
- Use the smallest stable boundary that can validate the rule.

## 7. Execute and Interpret Results

Run the relevant tests when the environment permits.

Classify outcomes:

- `PASS` — implementation satisfies the behavioral assertion in the exercised environment.
- `ASSERTION_FAILURE` — implementation and specification disagree; treat as discovery requiring investigation.
- `SETUP_FAILURE` — environment, fixture, dependency, or test infrastructure prevented meaningful execution.
- `NOT_RUN` — execution was unavailable or intentionally deferred.

Do not automatically weaken a behavioral assertion because the current implementation fails it.

## 8. Reconcile Failing Assertions

For an `ASSERTION_FAILURE`:

1. Re-check the BR-XXX evidence and acceptance criteria in CoreStory.
2. Determine whether the rule is wrong, the implementation is wrong, or the environment/variant differs.
3. Reclassify the rule if new evidence warrants it.
4. Escalate unresolved contradictions rather than forcing the test to pass.

# Required Output

Provide:

## Test Scope

- Capability/workflow
- CoreStory project
- BR-XXX rules included
- Rules excluded/pending and why
- Test framework and conventions discovered

## Behavioral Coverage Matrix

For each rule:

| Rule | Behavioral Contract | Existing Coverage | Proposed/Generated Tests | Execution Result | Notes |
|---|---|---|---|---|---|

## Generated Tests

List created or modified test files and map them to BR-XXX identifiers.

## Execution Results

Summarize PASS, ASSERTION_FAILURE, SETUP_FAILURE, and NOT_RUN outcomes.

## Specification Conflicts

List any failing assertions or repository evidence that challenge the expected business behavior.

## Remaining Gaps

Identify rules still uncovered, blocked, contradicted, or requiring runtime/SME validation.

## Recommended Next Step

Recommend the smallest next action, such as:

- Additional Business Rules Extraction
- Fixing a confirmed application defect through Agentic Bug Resolution
- Expanding Behavioral Test Coverage to another rule set
- E2E Test Generation for a critical user journey
- Behavioral Verification during modernization
- SME review of contradicted rules

# Guardrails

- Specification before code: establish expected behavior before deriving tests from implementation.
- Do not turn implementation details into the expected contract merely because they are easy to assert.
- Do not generate normative tests from `CONTRADICTED` or `INSUFFICIENT_EVIDENCE` rules.
- Treat assertion failures as potentially valuable evidence, not automatically as bad tests.
- Do not claim execution occurred unless the tests were actually run.
- Do not describe static CoreStory evidence as runtime observation.
- Preserve variant context; a rule supported for one channel, tenant, backend, or configuration must not be generalized to another without evidence.
- Prefer a small set of high-value behavioral tests over broad shallow coverage.

# Completion Criteria

The workflow is complete for the selected scope when:

- Eligible business rules are mapped to test coverage.
- Contradicted and unresolved rules are excluded or clearly pending.
- Existing test conventions are understood.
- High-value missing tests have been generated where practical.
- Generated tests map back to BR-XXX rules.
- Tests have been executed when the environment allows.
- Assertion failures are reconciled against CoreStory evidence rather than silently weakened.
- Remaining coverage gaps and validation needs are explicit.

# Core Principles

- Test what the system should do, not how the current implementation happens to do it.
- Business rules are the contract; tests are executable evidence against that contract.
- A failing behavioral assertion can reveal either a bad specification or a bad implementation.
- Evidence and variant context matter more than apparent coverage percentage.
- Keep test generation bounded, traceable, and reviewable.
