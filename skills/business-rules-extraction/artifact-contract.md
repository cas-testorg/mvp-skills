# Shared Analytical Artifact Contract — draft v0.1

## Purpose and scope
A portable Markdown handoff convention for read-only BR, capability trace, DL, PC, CI, behavioral coverage and FS workflows. Preserve existing skill-specific inventories; this is an envelope, not a replacement schema. No new service, MCP capability, database, automatic routing or mandatory file writes. Adoption is opt-in until validated.

## Identity and storage
Use a user-approved investigation directory outside application source by default. Suggested layout: manifest.md and artifacts/<artifact-id>--r001.md. Choose an investigation-local unique immutable artifact ID, e.g. PROMO-PC-001; check existing IDs before allocation. Revision r001 is the document revision, not source commit. Never overwrite a published revision; create r002 and retain r001. A reference is artifact-id@revision#local-id (e.g. PROMO-PC-001@r001#PC-D-012). Cross-investigation references additionally require investigation identity. File names are locators, not evidence. No implicit upload, commit, export or write; if no approved destination, return the envelope in conversation for manual saving.

## Required envelope
Markdown front matter or equivalent explicit header:
```yaml
contract_version: "0.1"
investigation_id: promo-example
artifact_id: PROMO-PC-001
artifact_revision: r001
skill: cross-layer-dependency-analysis
skill_version: "0.4.0"
mode: PATH_COMPARISON
project: "approved project identifier"
capability: "bounded capability"
source_index_revision: unknown
source_local_revision: unknown
working_tree_status: unknown
assembly_status: not_applicable
```
Record scope, exclusions, assumptions, source availability, discovery/verification activity, input artifact IDs and pinned revisions, and unresolved boundaries in the body. Unknown is explicit; do not infer revisions from another artifact. For legacy artifacts assign a wrapper identity without modifying the original; record missing metadata and original filename. Manifest lists identity, revision, locator, scope, producer, status and input references; it is a navigation aid, not a source of truth or automatic latest-wins policy.

## Assertion and evidence model
Each material claim retains its local skill ID, assertion kind CURRENT_STATE / PROPOSED / HYPOTHETICAL / UNRESOLVED, predicate, upstream references, available original source citations (path, range, revision or explicit missing precision), original evidence state and verification status. A hypothetical claim may cite current-state evidence but must not become current behavior. Preserve baseline references, disputed baseline status, implementation conditions and assumptions. Preserve skill-specific classifications separately. Repeated generated claims do not establish independent corroboration. SOURCE_CORROBORATED requires actual source inspection in the current workflow; inherited verification is REPORTED with original provenance. Runtime verification requires actual runtime evidence. Do not invent source citations or collapse incompatible revisions.

## Refinement and conflict ledger
Each downstream correction or clarification records a new local finding ID, exact prior qualified reference, relationship REFINES / SUPERSEDES / CONTRADICTS / DERIVED_FROM, affected predicate and scope, old and new assertion, evidence and rationale, disposition PROPOSED / ACCEPTED / UNRESOLVED. Use only the four exact relationship values; incompatible source revisions alone are a gap, not a supersession. Record exact qualified endpoints. SUPERSEDES is explicit and applies only to the named claim within compatible scope and source revision; acceptance requires user review or explicit delegated approval, not recency. REFINES adds precision without silently replacing the original. Keep original artifacts immutable. Consumers read relevant accepted refinements and unresolved conflicts from the manifest/ledger; if unavailable disclose that limitation. Do not silently treat a downstream report as authoritative source. No automatic propagation or rewriting upstream documents.

## Consumer procedure
1. Read supplied artifacts and relevant ledger; register pinned identities, availability, scope and revisions.
2. Check compatibility and references; distinguish missing evidence, incompatible snapshots, contradictory claims and hypothetical changes.
3. Preserve conditions, ordering, exceptions, original evidence and source citations. Deduplicate only equivalent claims; keep all contributing references.
4. Reconcile with actual evidence when necessary and authorized; otherwise retain conflict. Record any new refinement rather than rewriting input.
5. Account for every material upstream finding and validation scenario within requested scope: INCLUDED, MERGED (target IDs), OUT_OF_SCOPE (reason), UNRESOLVED (reason). Preserve original scenario identity, revision, predicates, test status and expected outcome; do not invent execution.
6. Independently enumerate material upstream finding, scenario and ledger IDs (including legacy wrapper locators), reconcile against disposition IDs, report expected/actual counts per artifact and missing/duplicate/unexpected IDs. Correct discrepancies or report partial assembly. Items retained in a hypothetical appendix are included or merged, not excluded solely for being non-current. Check exact references resolve or are explicitly unavailable, and optional diagrams agree with inventories. Return output and proposed manifest/ledger additions; write only to approved destination.

## Completion dimensions
Separate execution completion (COMPLETE_FOR_ASSEMBLY or PARTIAL_ASSEMBLY for FS) from representation counts and evidence verification. Complete assembly means accessible required inputs and material in-scope claims/scenarios accounted for, with required output sections and gaps; unresolved runtime or SME questions alone do not make assembly incomplete. Missing required inputs or unaccounted material findings make assembly partial. Coverage uses fixed agreed denominator; a documented gap or contradiction is not full representation. A material unresolved required outcome prevents REPRESENTED; PARTIAL requires some substantive required behavior, NOT_REPRESENTED means none established. Missing independent verification alone does not reduce static representation; no contractual or accuracy claim from structural counts.

## Controlled example
Synthetic example, not source evidence: PROMO-PC-001@r001#PC-D-012 says order candidates rechecked after item discounts. PROMO-FS-001@r001#FS-R-012 distinguishes match-rule recheck from subsequent application subtotal checks. Record REFINES with both claims, predicate, reported source provenance and PROPOSED disposition until reviewed. A later assembly consumes both and retains the distinction if accepted and compatible; otherwise records unresolved precision. A separate CI proposal to prefer retail on equal adjusted prices remains HYPOTHETICAL; it cannot supersede a current sale preference. A deliberately incompatible source revision must be flagged, not merged.
