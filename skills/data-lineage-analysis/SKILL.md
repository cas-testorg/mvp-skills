---
name: data-lineage-analysis
description: Trace the origin, conditional transformations, overrides, effective value and downstream consumption of a bounded business data element using CoreStory and source evidence.
version: 0.1.2
type: workflow-extension
status: draft
---

# Purpose

Reconstruct evidence-backed static field lineage within a bounded capability. Explain how a value is acquired, changed, retained and consumed. The field and transition inventories are authoritative; diagrams are optional representations.

# When to Use

Use for questions about value provenance, field assignments, parameter propagation, defaults, overrides, selected values, persistence and downstream consumption.

Do not use for broad enterprise data cataloging, runtime tracing, defect resolution, implementation, or exhaustive change impact. Use Business Rules Extraction for behavioral contracts and Cross-Layer Dependency Analysis for component topology.

# Required Inputs

- Approved CoreStory project or workspace.
- Named field or business concept and bounded capability, entry point or consumer.
- Optional existing BR identifiers, dependency nodes, known variants and source checkout.

Clarify ambiguous target identity or scope before asserting a lineage. If multiple identities remain plausible, report alternatives.

# Analysis Modes

Only FIELD_LIFECYCLE is implemented in this draft. OVERRIDE_ANALYSIS (multiple fields), CONSUMER_ANALYSIS (broader reverse/forward consumer inventory), and LINEAGE_COMPARISON are future proposals. Do not execute or claim support for those modes. Default to FIELD_LIFECYCLE for a bounded field question.

# Evidence Model

Use the same evidence states as Cross-Layer Dependency Analysis:

- DIRECTLY_SUPPORTED: executable or authoritative source establishes the field or transition.
- SUPPORTED_BY_CONFIGURATION: configuration, mapping, schema or metadata establishes it.
- INFERRED: plausible but not directly established.
- CONTRADICTED: evidence disagrees.
- INACTIVE: evidence establishes that the relationship is disabled or inactive on the selected static path.
- INSUFFICIENT_EVIDENCE: necessary evidence is unavailable or unresolved.
- REQUIRES_RUNTIME_VALIDATION: actual execution or effective deployment state is needed.

Classify field existence and transitions separately. Use NO EDGE ESTABLISHED for investigated but unsupported mappings; do not insert them into the supported path. Record exact artifact paths, line ranges and revisions for material claims. If ranges or revisions are unavailable, explicitly record that limitation rather than inventing them.

# Optional contract-aware input and output

When explicitly requested, read bundled artifact-contract.md before analysis; stop contract mode if unavailable. Preserve FIELD_LIFECYCLE methodology and scope. Establish investigation ID, single artifact ID and document revision; check supplied manifest or disclose unavailable collision check. Return complete required envelope with mode FIELD_LIFECYCLE and assembly_status not_applicable. Record current source revisions independently, preserve upstream revision provenance and bounded compatibility checks (including compared paths, result and limitations); never infer repository-wide alignment.

Register pinned upstream artifacts and relevant ledger. Use qualified upstream references in fields, transitions, scenarios and gaps; preserve original assertions, evidence states, citations, predicates, exceptions, concrete scenario values and test status. Inherited verification is REPORTED; distinguish newly inspected claims individually. Preserve executable behavior separately from disputed normative intent. Missing runtime verification does not negate supported static behavior. CoreStory-first targeted read-oriented discovery remains required; do not create conversations, send messages, generate documents, rebuild indexes or mutate server state without explicit authorization. Disclose unavailable read tools rather than substituting mutation.

Keep unique DL-F and DL-T identifiers; add DL-S-XXX for scenarios and DL-G-XXX for material gaps. For each material claim include assertion kind, evidence state, verification, available source path/range/revision and upstream references. Distinguish direct-return fallback from subsequent transformations; preserve create/update/retain/remove branches and exact guards. Do not infer database commit from entity synchronization. Retain scenario preconditions and concrete inputs/outcomes, design-only unless actual test evidence supplied.

If new evidence refines or contradicts an upstream claim, record exact qualified old/new endpoints, old/new assertions, affected predicate, scope/revision compatibility, evidence and rationale in the contract ledger. Use only defined relationships; new refinements PROPOSED pending approval, unresolved contradictions UNRESOLVED. Never silently rewrite upstream or invent supersession. Preserve original claims even when a refinement is proposed.

Independently enumerate all upstream material findings, scenarios, gaps and ledger records, including out-of-scope items. Reconcile exact disposition IDs per artifact with target IDs or reasons; report expected/actual counts and missing/duplicate/unexpected IDs. Correct discrepancies or disclose partial completion. Check semantic preservation as well as counts. Return envelope, scope, input registry, inventories, scenarios, gaps, ledger, dispositions and one proposed manifest entry for the whole artifact. No automatic writes, commits, tests or downstream execution. Existing non-contract output remains unchanged.

# Workflow — FIELD_LIFECYCLE

## 1. Establish scope and provenance

Record project, target business meaning, entry/consumer, variants, exclusions, indexed revision, local revision and working-tree status where available. Verify correspondence. If revisions differ or cannot be established, distinguish indexed discovery from local verification; do not silently combine evidence. Record unavailable source or tools. Keep traversal bounded to the requested field and capability.

## 2. Discover candidates

Use CoreStory first to establish candidate fields, artifacts and relationships. Discover available read-oriented tools rather than assuming a particular MCP tool name. Retrieve targeted evidence. Treat generated specs, previous rule inventories and graphs as hypotheses, not proof. If CoreStory is unavailable, disclose the blocker; do not silently substitute a source-only investigation.

## 3. Resolve field identity

Assign a unique DL-F-XXX identifier to each independently participating material field or computed value. Group related fields for presentation only; do not share identifiers across independently assigned or consumed values. Record qualified program/class, record/object, field, scope, type, aliases, parameter direction and role where supported. Distinguish input, candidate, working, selected, persisted and consumed values. Same names, types or layouts alone do not establish identity or aliasing. Verify copybooks, parameter positions, mappings, object references and schema relationships where relevant.

## 4. Trace backward

From the selected consumer or target, identify reaching definitions, initial sources, defaults, configuration, reads and calculations. Preserve alternative definitions and branch conditions. Do not assume the nearest textual assignment is the effective definition. Identify missing caller, dynamic dispatch, external data or configuration boundaries.

## 5. Trace forward

Follow material assignments, copies, derivations, conditional overrides, resets, parameter transfers, reads, persistence and output mappings. Assign DL-T-XXX identifiers. For each transition establish source, target, operation, predicate, alternate outcome and supported ordering. For a read or consume operation, identify the consuming expression or artifact; do not invent a destination field. Preserve loops and repeated writes without claiming a fixed iteration count. Distinguish null, blank, zero and absent values when evidence supports different semantics. Record whether a write replaces, accumulates or retains a value. Stop unsupported paths at the evidence boundary.

## 6. Establish effective-value scenarios

Identify the value that reaches each material consumer under supported conditions. Distinguish candidate calculation from selection and actual consumption. Include replacement and retention branches, fallback, rejection or termination where relevant. Do not infer precedence from source listing order alone. If ordering, aliasing, mutation or deployment configuration is unresolved, mark the scenario provisional. Use symbolic values rather than fabricated production data.

## 7. Review evidence and gaps

Reopen material source ranges to check direction, predicate, assignment and consumer. Record contradictions, inactive paths, unresolved mappings, source gaps and runtime/SME needs. Report searched scope and stopping boundaries. Do not claim complete lineage outside that scope.

## 8. Produce output

Provide the following sections. Keep identifiers stable within the artifact; preserve supplied BR and dependency identifiers as cross-references, not as proof.

### Scope and summary

Project and revisions, target identity, capability, entry/consumer, variants, searched scope, exclusions and concise business explanation.

### Field inventory

| ID | Qualified identity | Type/scope | Role | Evidence state | Artifact:lines / revision | Notes |
|---|---|---|---|---|---|---|

### Transition inventory

| ID | Source | Operation | Target/consumer | Predicate and alternate outcome | Ordering | Evidence state | Artifact:lines / revision | BR/node references |
|---|---|---|---|---|---|---|---|---|

Reference defined DL-F identifiers for material field sources and targets, including intermediate collections and selected values. Explicitly identify non-field expressions and external boundaries. Use operation labels such as initialize, read, copy, derive, override, reset, pass, persist and consume. Use explicit symbolic expressions or literals for non-field sources. Explain any additional operation labels.

### Effective-value scenarios

| Scenario | Initial value | Conditions | Transition IDs | Retained/replaced value | Final consumer | Evidence state / assumptions |
|---|---|---|---|---|---|---|

Reference applicable DL-T identifiers in every scenario, and DL-F identifiers for material values and consumers. Separate supported scenarios from provisional ones. Do not present an unresolved path as a confirmed effective value.

### Optional lineage diagram

When requested, render a bounded Mermaid flowchart derived from the inventories, with DL-F node identifiers and DL-T edge or operation labels. Keep large graphs scoped to a scenario or subpath. Do not introduce new relationships for visualization. Derive from the inventories. Label conditional branches and unresolved boundaries. Distinguish supported from inferred edges. Do not imply observed runtime chronology. The inventory takes precedence over the diagram.

### Contradictions, gaps and validation

List investigated but unestablished edges, unavailable evidence, revision limitations, runtime and SME validation needs, and the smallest useful next investigation. Do not execute downstream workflows automatically.

# Output consistency checkpoint

Before responding, check that each material field has its own identifier, all field and transition references resolve, intermediate values are represented or explicitly unresolved, and every scenario references its applicable transitions. Preserve exact available source citations; disclose missing ranges rather than inventing them. Do not restart broad discovery solely to improve formatting.

# Guardrails

- Read-only investigation: no application/configuration changes, test execution, external writes or administrative operations.
- Use approved project context and evidence only.
- Do not infer field identity, mapping, overwrite or execution order from similarity or plausibility.
- Do not treat generated documents or a call graph as proof of value propagation.
- Do not equate potential consumer reachability with proven behavioral impact.
- Never claim observed runtime values or exhaustive lineage from static evidence.
- Missing evidence is a valid result; report it rather than filling gaps.

# Completion Criteria

A bounded investigation is complete when target identity and scope are explicit; material origins, transitions and consumers are supported or explicitly unresolved; alternative definitions and retention/replacement conditions are preserved; evidence states and exact available source ranges are recorded; revision limitations and searched boundaries are disclosed; and effective-value scenarios distinguish supported outcomes from hypotheses. If essential lineage remains unresolved, report partial completion rather than a functional pass.

# Handoffs

Business Rules Extraction supplies behavioral hypotheses; Cross-Layer Dependency Analysis supplies candidate topology. Data Lineage supplies field/transition inventories and effective-value scenarios to future Change Impact Analysis, Behavioral Test Coverage or Functional Specification Assembly. Recommend the next workflow only; dispatcher integration is not part of this draft.
