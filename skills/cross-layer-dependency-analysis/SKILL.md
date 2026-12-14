---
name: cross-layer-dependency-analysis
description: Reconstruct evidence-backed dependency subgraphs for capabilities, entry points, business rules, artifacts, or proposed changes across application layers using the CoreStory Intelligence Layer.
version: 0.4.1
type: workflow-extension
status: draft
---

# Purpose

Reconstruct an evidence-backed cross-layer dependency subgraph so engineers and architects can understand how a bounded capability, entry point, business rule, artifact, or proposed change spans application layers.

This skill treats graph rendering as an output, not the analysis itself. The primary product is a typed node/edge inventory with evidence states, branches, contradictions, and unresolved relationships. Mermaid or another visualization may then render that model.

# When to Use

Use this skill when:

- A capability spans APIs, mappings, configuration, middleware, programs, copybooks or schemas, persistence, and response/output layers.
- A team needs a cross-layer trace rather than a language-local call graph.
- Similar entry points or channels may follow different implementation paths.
- An architect needs to understand what participates in a capability and how the artifacts relate.
- A business rule needs to be traced to the artifacts that implement it.
- A proposed change needs an evidence-backed dependency foundation before impact analysis.
- A visual dependency graph would make a complex implementation trace easier to inspect or communicate.

# When Not to Use

Do not use this skill when:

- The task is only to extract business rules; use Business Rules Extraction.
- The task is a localized defect investigation with a known failing behavior; use Agentic Bug Resolution.
- The task is broad application discovery without a bounded starting point; use Codebase Assessment.
- The task requires runtime telemetry or execution traces not present in the available evidence.
- The user only needs a package/library dependency listing that can be obtained directly from a build manifest.

# Required Inputs

At minimum:

- CoreStory project or workspace context.
- A bounded starting point: capability, endpoint, transaction, program, business rule, artifact, integration, or proposed change.

Useful optional inputs:

- Existing Technical User Story, specification, or Business Rules Extraction inventory.
- Known entry points or channels.
- Known configuration or routing artifacts.
- Specific variants to compare.
- A requested analysis mode.

# Analysis Modes

The mode model is intentionally extensible. Version 0.4 implements `CAPABILITY_TRACE`, draft `IMPACT_ANALYSIS`, and draft `PATH_COMPARISON`. All other modes remain placeholders. Execute only the requested implemented mode; do not automatically run another mode.

## CAPABILITY_TRACE — Implemented in v0.2

Starting from a bounded business or technical capability, reconstruct the relevant cross-layer dependency subgraph and preserve distinct implementation branches.

Typical question: "What participates in Account Balance Retrieval, and how are those artifacts related across layers?"

## DEPENDENCY_ANALYSIS — Placeholder

Starting from an artifact or component, identify the dependencies it uses or requires across supported layers.

Typical question: "What does INQACC depend on?"

Do not claim this mode is fully implemented or validated in v0.2.

## REVERSE_DEPENDENCY — Placeholder

Starting from an artifact, data structure, table, service, or other node, identify supported upstream dependents.

Typical question: "What depends on the ACCOUNT table?"

Do not claim this mode is fully implemented or validated in v0.2.

## IMPACT_ANALYSIS — Implemented in v0.3 (draft)

Starting from a proposed change, use dependency and reverse-dependency relationships to identify potentially affected artifacts, capabilities, interfaces, rules, tests, and variants.

Typical question: "What could be affected if ACCOUNT_AVAILABLE_BALANCE changes?"

Impact means potential effect based on supported relationships, not proof that every reachable node will change.

Use the dedicated IMPACT_ANALYSIS workflow below. It is not yet validated.

## PATH_COMPARISON — Implemented in v0.4 (draft)

Compare two or more supported implementation paths for a similar capability, entry point, channel, configuration, or variant.

Typical question: "Compare the CICS and IMS paths for balance retrieval."

Use the dedicated PATH_COMPARISON workflow below. This mode is not yet validated.

## RULE_TRACE — Placeholder

Starting from a stable business-rule identifier or rule statement, reconstruct the artifacts and relationships that establish, refine, contradict, or consume the rule.

Typical question: "Show every artifact involved in BR-008."

Do not claim this mode is fully implemented or validated in v0.2.

# Opt-in analytical artifact contract (v0.4.1)

Apply this section only when contract-aware output or consumption is explicitly requested. Read the bundled artifact-contract.md before proceeding; stop if unavailable. Otherwise preserve the existing workflows and outputs. Applies to CAPABILITY_TRACE, IMPACT_ANALYSIS and PATH_COMPARISON only; no placeholder mode becomes implemented.

- Establish investigation ID, artifact ID and immutable document revision; check supplied manifest for collisions or disclose unavailable check. Use actual requested mode and assembly_status not_applicable. Register pinned inputs, ledger, scope, exclusions, assumptions, availability, separate indexed/local source revisions and working tree status; retain upstream bounded compatibility paths/results/limits without assuming global alignment.
- Reuse supplied findings as reported context, not proof of new graph relationships. Preserve original assertion kinds, evidence states, citations, predicates, exceptions, scenario inputs/outcomes/test status. Inherited verification is REPORTED; mark SOURCE_CORROBORATED only for claims actually inspected in this execution. Link every material finding to original citations or explicit missing locator and current evidence where inspected. Distinguish executable behavior, normative intent, configuration, hypothetical effects and runtime evidence.
- Use CoreStory-first targeted read-oriented discovery and bounded local inspection as needed to establish material relationships. No broad rediscovery merely because a mode changes. No conversation creation, message sending, document generation, rebuilds or other server mutations without explicit authorization. Report tool activity and failed reads; do not claim corroboration from failed reads.
- Give each node and edge a unique stable local ID (CL-N-XXX and CL-E-XXX); preserve typed source/target, resource class, relationship, branch predicate, evidence and direction. Distinguish dependency from chronology, field assignment from persistence, in-memory removal from entity removal. Do not infer edges from shared names, reachability or diagram completeness. Record NO EDGE ESTABLISHED as a gap, not a supported edge. Use CL-G-XXX for gaps and CL-S-XXX for trace scenarios; preserve CI-XXX impact and PC-D-XXX comparison identifiers and assign unique CI-S-XXX/PC-S-XXX scenario IDs. Keep graph inventory authoritative and check every rendered edge and node against it.
- For IMPACT_ANALYSIS require explicit bounded delta; distinguish current evidence from PROPOSED/HYPOTHETICAL effects and preserve unchanged branches. For PATH_COMPARISON retain branch triggers, shared nodes, ordering, conditional arbitration, differences and unmeasured performance boundaries. For CAPABILITY_TRACE retain distinct branches and stop at unsupported boundaries.
- Use qualified upstream references and explicit local IDs in all material findings, nodes, edges, scenarios and gaps. Preserve both null-sale fallback methods, conditional retention or other upstream exceptions when relevant; do not compress distinct predicates into generic relationships. Record refinements using exact qualified old/new finding endpoints, assertion, scope, predicate, revisions, evidence and rationale; only REFINES/SUPERSEDES/CONTRADICTS/DERIVED_FROM, with PROPOSED/ACCEPTED/UNRESOLVED as appropriate. No implicit acceptance or replacement. If an inherited endpoint is missing, retain original ledger ID and disclose the missing endpoint; never invent it.
- Independently enumerate expected material upstream IDs per artifact/category, including fields, transitions, nodes, edges, rules, scenarios, gaps and ledger. Emit one compact disposition row per qualified ID, with exact local targets or explicit exclusion/unresolved reason. No grouped ranges, generic destinations or empty-ledger pseudo-records. Many-to-one only when semantic content is preserved; scenario mapping must preserve original conditions and outcome. Compare actual IDs against expected; report missing, duplicate, unexpected and invalid destinations, repair or disclose incomplete accountability (assembly_status remains not_applicable). Use stable locator for genuinely material unnumbered legacy records.
- Return complete contract envelope, input registry, mode-specific inventories, citation-linked findings, scenarios, gaps, ledger, dispositions, reconciliation and one proposed manifest entry. Check all IDs resolve and graph matches inventory; preserve source and intent limitations. No automatic file writes, tests, commits, downstream skill execution or upstream rewriting. Markdown conversation output by default.

# Evidence Model

Classify nodes and edges independently where appropriate.

Use these evidence states:

- `DIRECTLY_SUPPORTED` — executable or authoritative source directly establishes the node or relationship.
- `SUPPORTED_BY_CONFIGURATION` — configuration, mapping, metadata, schema, or declarative artifacts establish the node or relationship.
- `INFERRED` — evidence suggests the relationship but does not directly establish it.
- `CONTRADICTED` — available artifacts disagree about the node, relationship, or semantics.
- `INACTIVE` — an artifact or relationship exists but available evidence shows it is not on the active static path, for example commented or disabled logic.
- `INSUFFICIENT_EVIDENCE` — an essential relationship cannot be established from available project evidence.
- `REQUIRES_RUNTIME_VALIDATION` — static evidence defines a plausible or expected relationship, but execution evidence is required to determine actual runtime behavior.

Never add an edge merely because it would make the graph complete.

# Graph Model

## Node

Each material node should capture:

- `id` — stable identifier within the output.
- `name` — human-readable artifact or concept name.
- `type` — endpoint, mapping, configuration, middleware asset, service, transaction, program, copybook, schema, table, field, rule, response, UI/client, or another explicit type.
- `resource_class` — normalized semantic category used for visualization and downstream graph processing.
- `layer` — logical application layer or technology boundary.
- `evidence_state` — evidence classification.
- `artifact` — concrete source artifact when available.
- `notes` — relevant semantics, contradictions, or limitations.

Use these starter `resource_class` values where applicable:

- `API` — API endpoints and externally exposed operations.
- `MAPPING` — request, response, message, or transformation mappings.
- `CONFIGURATION` — configuration, routing, binding, connection, or selection artifacts.
- `ZOS_CONNECT` — z/OS Connect operations, services, assets, and related definitions.
- `CICS_IMS` — CICS or IMS services, transactions, regions, connections, and integration definitions.
- `PROGRAM` — COBOL or other executable application programs/modules.
- `DATA_STRUCTURE` — COMMAREA, copybooks, schemas, records, and material message/data structures.
- `DATABASE` — database tables, datastores, queries when modeled as nodes, and material fields/columns.
- `RESPONSE_OUTPUT` — externally meaningful response/output constructs when distinct from mappings.
- `BUSINESS_RULE` — business rules or derived behavioral conditions that materially affect the path.
- `CLIENT_UI` — frontend/UI/client callers.
- `OTHER` — material node types that do not fit the starter taxonomy; explain the classification in notes.

Do not infer a resource class solely from filename extension when CoreStory evidence provides a more specific semantic role. The node inventory is authoritative; visualization consumes `resource_class` rather than guessing node type from labels.

## Edge

Each material edge should capture:

- `source` — source node id.
- `target` — target node id.
- `relationship` — typed relationship.
- `evidence_state` — evidence classification.
- `evidence` — artifact or CoreStory finding that establishes the relationship.
- `notes` — contradiction, inference, inactive status, or limitation.

Prefer specific relationship types such as:

- `exposes`
- `routes_to`
- `maps_request`
- `invokes_via`
- `executes`
- `links`
- `uses_copybook`
- `governs_path`
- `reads`
- `writes`
- `populates`
- `maps_response`
- `selects_variant`
- `implements_rule`
- `contradicts`
- `unused_by`

Use a new relationship type when it more accurately describes the evidence; do not force every relationship into this starter vocabulary.

# Workflow — CAPABILITY_TRACE

## 1. Establish Scope

Identify:

- Capability or starting point.
- Known entry point(s).
- Requested or known variants/channels.
- Existing specifications or business-rule inventories used only as context.
- Explicit exclusions.

If an existing generated specification or Business Rules Extraction inventory is supplied, treat it as context and independently verify graph relationships against application evidence.

## 2. Discover Entry Points and Branches

Identify supported entry points and determine whether the capability has multiple implementation paths.

Do not collapse distinct REST, batch, CICS, IMS, messaging, UI, or other channels merely because they appear to implement the same business capability.

## 3. Trace Across Layers

Trace each branch only as far as evidence supports it. Relevant layers may include:

- UI/client callers
- API endpoints
- Request/message mappings
- Configuration and routing
- z/OS Connect operations/assets
- CICS/IMS/MQ or integration definitions
- Programs/services/modules
- COMMAREA, copybooks, schemas, and data structures
- Business-rule conditions
- Database tables, datastores, and material fields
- Response/output mappings
- Downstream integrations

## 4. Build the Node Inventory

Create nodes for material artifacts and concepts required to explain the trace. Avoid graph noise from incidental implementation details that do not help establish the dependency path.

Assign each node both its specific `type` and normalized `resource_class`. Keep the classification semantic and evidence-based so the same typed graph can be rendered consistently by different visualization tools.

## 5. Build Typed Edges

For every relationship, state what the source does to or through the target and identify the evidence that establishes it.

Classify the edge independently from its nodes when necessary.

## 6. Preserve Branches and Variants

Keep materially different implementation paths separate. Identify shared nodes explicitly rather than duplicating or falsely merging paths.

## 7. Identify Contradictions and Gaps

Record:

- Conflicting configuration and executable definitions.
- Generated specifications that disagree with implementation evidence.
- Plausible joins that cannot be established.
- Inactive or dormant paths.
- Relationships requiring runtime or SME validation.

Use the phrase `NO EDGE ESTABLISHED` when a plausible relationship was investigated but the available evidence does not support adding it.

## 8. Render the Graph

After the structured inventory is complete, render a Mermaid graph when useful.

### Resource-Type Styling

Use semantic node styling so cross-layer structure is visible at a glance. Apply styling from `resource_class`, not from guessed filenames or label text.

Default Mermaid palette for v0.2:

| Resource Class | Meaning | Fill | Text |
|---|---|---|---|
| `API` | API endpoint / exposed operation | `#1E88E5` | `#FFFFFF` |
| `MAPPING` | Request/response/message mapping | `#64B5F6` | `#111111` |
| `CONFIGURATION` | Configuration / routing / binding | `#FDD835` | `#111111` |
| `ZOS_CONNECT` | z/OS Connect operation / asset | `#43A047` | `#FFFFFF` |
| `CICS_IMS` | CICS / IMS service or transaction | `#E53935` | `#FFFFFF` |
| `PROGRAM` | COBOL / executable program | `#8E24AA` | `#FFFFFF` |
| `DATA_STRUCTURE` | COMMAREA / copybook / schema | `#FB8C00` | `#111111` |
| `DATABASE` | Database table / field / datastore | `#00897B` | `#FFFFFF` |
| `RESPONSE_OUTPUT` | Response / externally meaningful output | `#90CAF9` | `#111111` |
| `BUSINESS_RULE` | Material business rule / condition | `#D81B60` | `#FFFFFF` |
| `CLIENT_UI` | Frontend / UI / client caller | `#5C6BC0` | `#FFFFFF` |
| `OTHER` | Other material resource | `#757575` | `#FFFFFF` |

When Mermaid supports `classDef`, define reusable classes and assign nodes to them.

When semantic resource-type coloring is used, include a compact `Resource Types` legend as part of the Mermaid diagram. The legend must:

- Contain only the `resource_class` values actually present in the rendered graph.
- Use the same `classDef` styling as the corresponding graph nodes.
- Be implemented as a small Mermaid subgraph or equivalent group of sample nodes; do not rely on a renderer-provided automatic legend.
- Prefer a horizontal (`direction LR`) layout when it remains readable.
- Identify resource classes only; do not restate individual graph nodes or artifacts.
- Remain visually secondary to the dependency graph and avoid introducing edges that could be mistaken for application relationships.

Color answers **what kind of resource is this?** Do not overload node fill color to communicate evidence confidence.

### Evidence Styling

Use edge/border treatment to communicate **how strongly is this relationship established?** independently from resource type:

- Solid edges: `DIRECTLY_SUPPORTED` or `SUPPORTED_BY_CONFIGURATION`.
- Dotted or dashed edges: `INFERRED`, `INACTIVE`, `INSUFFICIENT_EVIDENCE`, or `REQUIRES_RUNTIME_VALIDATION` when represented.
- Label `CONTRADICTED` relationships explicitly and use a warning-oriented border or edge treatment where Mermaid readability permits.
- Preserve the evidence state text in the node/edge inventory even when visualization styling is simplified.

Use subgraphs to separate major application layers or implementation branches when that improves readability. Keep the graph readable; the node/edge inventory remains authoritative if visualization requires simplification.

Do not imply that Mermaid edge direction represents runtime chronology unless the evidence establishes that interpretation.

# Required Output — CAPABILITY_TRACE

Provide:

## Scope

- Capability/start point
- CoreStory project context
- Entry points
- Variants/channels included

## Dependency Trace Summary

A concise explanation of the discovered topology and major branches.

## Cross-Layer Dependency Graph

A Mermaid visualization derived from the structured node/edge inventory. Apply resource-class styling. When semantic coloring is used, include a compact `Resource Types` legend containing only the resource classes present in the graph.

## Node Inventory

For each material node:

| Node | Type | Resource Class | Layer | Evidence State | Artifact | Notes |
|---|---|---|---|---|---|---|

## Edge Inventory

For each material edge:

| Source | Relationship | Target | Evidence State | Evidence | Notes |
|---|---|---|---|---|---|

## Branch / Variant Summary

Describe distinct implementation paths and shared nodes.

## Contradictions and Gaps

Separate:

- `CONTRADICTED`
- `INACTIVE`
- `INFERRED`
- `INSUFFICIENT_EVIDENCE`
- `REQUIRES_RUNTIME_VALIDATION`
- `NO EDGE ESTABLISHED`

## Recommended Next Steps

Recommend the smallest useful next investigation, such as:

- Business Rules Extraction for behavioral semantics.
- A narrower dependency trace for an unresolved relationship.
- Path Comparison when multiple implementations need detailed comparison.
- Impact Analysis when a concrete proposed change is available.
- Behavioral Test Coverage for supported rules.
- SME or runtime validation where static evidence is insufficient.

Do not automatically execute the next workflow.

# Workflow — IMPACT_ANALYSIS

## 1. Establish the change

Require a bounded proposed delta, current and desired behavior, approved project and exclusions. Clarify ambiguous desired behavior. Record index/local revisions and working-tree status where available; distinguish indexed discovery from local verification when alignment is unresolved. Separate a business requirement from an implementation hypothesis.

## 2. Reuse evidence and identify the change surface

Use CoreStory for targeted discovery when existing evidence is insufficient; reuse prior CoreStory-backed BR, DL and dependency inventories when relevant. Record reused artifacts, revisions and any new tool calls. Reopen material source to corroborate current behavior and causal relationships; prior generated artifacts are hypotheses, not proof. Do not restart broad discovery solely because a new mode is invoked. Disclose unavailable CoreStory or source evidence. Identify direct candidate logic, fields, configuration and contracts.

## 3. Trace potential consequences

Follow supported causal paths from the proposed delta to material consumers, rules, interfaces, data and configuration. Preserve conditions, alternate branches, ordering and retention. Distinguish a structural dependency from a mechanism by which the proposed delta could affect behavior. Stop at missing evidence, unresolved dispatch or external boundaries; report searched scope. Do not claim all reachable nodes are affected. Examine relevant unchanged branches and invariants as well as changed branches.

## 4. Classify impact

Assign CI-XXX identifiers to distinct material effects. Use dispositions DIRECT_CHANGE_CANDIDATE, CONDITIONAL_DOWNSTREAM_EFFECT, INVESTIGATED_UNCHANGED, UNRESOLVED_EFFECT. Separately classify evidence for existing behavior using the Evidence Model. State assumptions and conditions for hypothetical consequences; DIRECTLY_SUPPORTED existing code does not prove an unimplemented change's runtime effect. Use NO EDGE ESTABLISHED for investigated unsupported relationships. Distinguish unchanged monetary values from possible changes in metadata, state or contracts.

## 5. Identify validation candidates

Identify regression scenarios and invariants linked to CI identifiers, including positive, negative, boundary and unchanged cases. Record runtime/SME questions. Do not create, modify or execute tests or implement changes.

## 6. Check and render

Check all references resolve, each effect has a causal mechanism or explicit gap, and evidence and hypothetical consequences remain distinct. When requested or useful, render a bounded Mermaid impact graph from the inventory and supported node/edge model. Use stable CI and existing node identifiers; label proposed change, conditional effects, unchanged and unresolved boundaries. Use dashed edges for hypothetical propagation and explicitly label them; solid edges only for established current relationships. Resource colors, if used, retain the existing resource legend and do not encode impact disposition. Do not add edges solely for visual completeness.

# Required Output — IMPACT_ANALYSIS

- Scope and provenance: project, revisions, reused artifacts, searched scope, exclusions, assumptions.
- Current versus proposed behavior and direct change surface.
- Typed node/edge inventory for material causal paths (reuse existing Graph Model; cite exact available paths/ranges and revision).
- Impact inventory:

| CI ID | Artifact/field/rule | Category (structural/behavioral/data/contract/configuration) | Disposition | Causal path and predicate | Current evidence state and source range/revision | Hypothetical consequence and assumptions | BR/DL/node references |
|---|---|---|---|---|---|---|---|

- Invariants and investigated unchanged behavior, with conditions and CI references.
- Regression candidates linked to CI IDs; design only.
- Optional Mermaid graph derived from the inventory.
- Contradictions, unresolved effects, missing evidence, runtime/SME needs and smallest next action. Disclose unavailable exact citations rather than inventing them.

# Completion Criteria — IMPACT_ANALYSIS

Complete when the bounded delta is explicit, direct candidates and material potential consequences have evidence-backed causal paths or explicit gaps, unchanged behavior is investigated, hypothetical consequences are qualified, regression candidates and references are consistent, and scope/revision limitations are disclosed. Report partial completion if essential effects cannot be investigated. No exhaustive blast-radius or runtime correctness claim.

# Workflow — PATH_COMPARISON

## 1. Establish scope and comparison basis

Require an approved project, common capability, two bounded named or discoverable paths, comparison objective and boundary. Record comparable input and configuration assumptions, exclusions, index/local revisions and working-tree status where available. Clarify essential ambiguity. Determine whether paths are mutually exclusive, sequential/interacting, concurrent, or competing candidate evaluations; do not assume alternatives. Mark unresolved ordering explicitly.

## 2. Discover and corroborate

Use CoreStory first for targeted discovery. Reuse relevant prior BR, DL and dependency inventories where available, recording provenance and revision compatibility. Treat generated artifacts as hypotheses; verify material relationships in source. Record new calls and searched scope; disclose unavailable CoreStory/source evidence and revision mismatches. Do not restart broad discovery unnecessarily.

## 3. Establish each path

Assign PC-P-XXX identifiers. Identify entry, selection predicate and alternate outcome, inputs, lookup keys, data sources, filters, transformations, ordering, shared/distinct nodes, outputs, side effects, termination and fallback. Distinguish absent behavior established by evidence from unknown behavior. Use the existing typed Graph Model, adding path membership to nodes and edges. Preserve shared identity only where established. Use NO EDGE ESTABLISHED for investigated unsupported joins.

## 4. Compare aligned dimensions

Assign PC-D-XXX identifiers to material comparison findings. Classify SAME, DIFFERENT, CONDITIONAL, NOT_APPLICABLE or UNRESOLVED independently from evidence state. SAME requires established equivalence for the stated dimension and assumptions, not merely similar names or output types. NOT_APPLICABLE is not missing evidence. Explain predicates, business consequences and assumptions; cite exact available source paths/ranges and revisions. Include relevant BR/DL/node references only when established. Compare selection, input/data access, qualification/filtering, processing, output, side effects, termination/fallback and interaction/ordering.

## 5. Assess optimization when requested

Define the optimization criterion and comparable workload/business constraints. Distinguish static work (queries, loops, repeated work, early exits, access patterns) from measured latency, throughput, execution plans or actual iteration counts. Do not rank paths without sufficient comparable evidence and an explicit criterion. Explain conditional tradeoffs, correctness constraints and measurements needed. Do not treat sequential complementary stages as interchangeable alternatives.

## 6. Identify equivalence boundaries and validation scenarios

Identify where outcomes are equivalent, differ or remain unknown. Provide discriminating scenarios linked to PC-D IDs, including alternate outcomes, termination/fallback and interacting stages when applicable. Record contradictions, runtime/SME questions and the smallest next investigation. Design only; no test execution or implementation.

## 7. Check and render

Ensure all PC-P, PC-D and node references resolve, material findings have evidence or explicit gaps, and path membership and ordering agree with the inventory. When requested or useful, render a bounded Mermaid comparison from the typed inventory. Use separate branches or sequential stages as supported; label selection, ordering, termination and fallback. Shared nodes appear once only when identity is established. Apply existing resource-class styling and legend when semantic coloring is used; evidence styling remains independent. Do not draw unsupported convergence, fallback or chronology. Represent unresolved boundaries explicitly without inventing edges.

# Required Output — PATH_COMPARISON

- Scope and provenance: project, revisions, comparison objective, inputs/assumptions, reused evidence, searched scope, exclusions.
- Path inventory:

| PC-P ID | Entry / selection predicate | Inputs / keys | Ordered steps / node refs | Outputs / side effects | Termination / fallback | Evidence state and source ranges / revision |
|---|---|---|---|---|---|---|

- Execution relationship and shared/distinct processing summary.
- Typed node/edge inventory using the Graph Model, with path membership and exact available source paths/ranges/revision.
- Comparison matrix:

| PC-D ID | Dimension | Path A (PC-P ID) | Path B (PC-P ID) | Classification | Consequence / assumptions | Evidence state and source ranges / revision | BR/DL/node refs |
|---|---|---|---|---|---|---|---|

- Conditional equivalence boundaries and discriminating scenarios linked to PC-D IDs.
- Optimization assessment if requested, with criterion, static evidence, limitations and required measurements.
- Optional Mermaid graph derived from inventory.
- Contradictions, unresolved paths, missing evidence, runtime/SME needs and smallest next action. Disclose unavailable citations rather than inventing them.

# Completion Criteria — PATH_COMPARISON

Complete when both bounded paths and their execution relationship are established or explicitly unresolved, aligned comparison dimensions have evidence-backed findings or gaps, termination/fallback and side effects are accounted for, scenarios and references resolve, and scope/revision limitations are disclosed. Report partial completion when essential paths cannot be established. No runtime equivalence, exhaustive coverage or performance claim without supporting evidence.

# Guardrails

- Treat CoreStory project evidence as authoritative only within the requested project and ingestion state.
- Independently verify relationships even when prior generated documents or rule inventories are supplied.
- Do not invent edges to create a visually complete graph.
- Preserve distinct branches and shared nodes accurately.
- Distinguish application dependency reconstruction from runtime execution tracing.
- Do not state that CoreStory executed, instrumented, or observed the running application unless such evidence was explicitly supplied.
- Preserve contradictions rather than choosing the most convenient relationship.
- Do not claim exhaustive application coverage from a bounded subgraph.
- Keep visualization secondary to the evidence-backed node/edge model.
- Resource color communicates semantic type, not evidence confidence.
- Evidence confidence must remain explicit in the inventory even when edge styling is visually simplified.
- For impact analysis, distinguish graph reachability from proven behavioral impact.
- PATH_COMPARISON is read-only: no application/configuration changes, test execution, external writes or administrative operations.
- IMPACT_ANALYSIS is read-only: no application/configuration changes, test execution, external writes or administrative operations.

# Completion Criteria — CAPABILITY_TRACE

The analysis is complete for the selected scope when:

- Entry points and material supported branches are identified.
- Material nodes have types, normalized resource classes, layers, evidence states, and artifacts where available.
- Material edges have explicit relationship types and supporting evidence.
- Shared and divergent paths are represented without false merging.
- Contradictions, inactive paths, unresolved joins, and validation requirements are preserved.
- A readable, semantically styled graph is produced when visualization is useful, with a resource legend when semantic coloring is used.
- The output states that the graph is a static dependency reconstruction when runtime evidence was not provided.

# Core Principles

- The graph is an evidence model before it is a picture.
- Evidence beats graph completeness.
- Cross-layer relationships matter more than language-local call depth.
- Preserve branches; do not flatten variants.
- Contradictions and missing edges are findings.
- Resource type and evidence confidence are separate visual dimensions.
- Static dependency reconstruction and runtime tracing are different things.
- Build the smallest graph that answers the engineering question.