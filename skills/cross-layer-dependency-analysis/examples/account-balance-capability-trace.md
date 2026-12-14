# Bank of Z — Account Balance Cross-Layer Dependency Trace

This example prompt was used as the baseline experiment for the `cross-layer-dependency-analysis` skill.

## Mode

`CAPABILITY_TRACE`

## Prompt

Using CoreStory project 733 as the authoritative application context, construct a cross-layer dependency graph for the Bank of Z Account Balance Retrieval capability, including `GET /accounts/{accountId}/balances`.

Use the Business Rules Extraction findings as behavioral context, but independently trace the application artifacts and relationships that implement the capability.

Include relevant:

- API endpoints and request mappings
- configuration and routing
- z/OS Connect operations/assets
- CICS and IMS services or transactions
- COBOL programs
- COMMAREA and copybook structures
- database tables and relevant fields
- response mappings
- business rules where they materially affect the path

For every node and edge, distinguish relationships directly supported by CoreStory evidence from relationships that are inferred or not established.

Where multiple implementation paths exist, represent them as separate branches rather than collapsing them into a single path.

Produce:

1. A concise summary of the dependency trace.
2. A node/edge inventory with relationship type and supporting evidence.
3. A Mermaid dependency graph showing the cross-layer relationships.
4. Any gaps, contradictions, or relationships that cannot be established from the available evidence.

Do not represent the graph as a runtime execution trace. Do not invent relationships solely to make the graph complete.

## Baseline Findings

The initial ad-hoc experiment discovered three relevant branches rather than forcing the capability into one path:

- CICS REST account-balance retrieval.
- IMS REST account-balance retrieval.
- 3270 transactions that share the CICS `INQACC` COBOL/Db2 implementation but not the REST mappings.

The result also produced a typed node/edge inventory, separated direct/configuration evidence from contradictions and inactive relationships, and explicitly left plausible relationships unconnected when evidence did not establish an edge.

Use this example to evaluate whether the skill improves repeatability of:

- topology discovery
- branch preservation
- relationship typing
- evidence classification
- contradiction handling
- unresolved-edge handling
- graph readability

The baseline result is a static dependency reconstruction from CoreStory project 733. It is not a runtime execution trace.