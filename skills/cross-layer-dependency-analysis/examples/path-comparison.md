# Synthetic example — PATH_COMPARISON

Illustrative source only; not a real CoreStory project or validation run. Revision synthetic-v1.

```text
01 function resolve(key):
02   if cache.contains(key):
03     return cache.get(key)
04   value = repository.find(key)
05   if value is absent: return NOT_FOUND
06   cache.put(key, value)
07   return value
```

Scope: compare cache-hit and cache-miss paths for the same key; cache freshness, repository implementation, failures and concurrency unknown. No measured performance.

| PC-P ID | Entry / predicate | Inputs | Steps / nodes | Output / side effects | Termination / fallback | Evidence |
|---|---|---|---|---|---|---|
| PC-P-001 | resolve; contains true | key | N1,N2,N3 | cached value; no explicit write | return at 03 | DIRECTLY_SUPPORTED 01–03 |
| PC-P-002 | resolve; contains false | key | N1,N2,N4,N5,N6,N7 | repository value or NOT_FOUND; explicit cache write on found | return at 05 or 07 | DIRECTLY_SUPPORTED 01–07 |

Mutually exclusive branches of this invocation under the shown predicate; no evidence of retry or fallback after a cache hit. Cache miss routes to repository.

| Node | Type | Resource class | Layer | Membership | Evidence state | Artifact / notes |
|---|---|---|---|---|---|---|
| N1 | function | PROGRAM | service | both | DIRECTLY_SUPPORTED | 01 |
| N2 | predicate | BUSINESS_RULE | service | both | DIRECTLY_SUPPORTED | 02 |
| N3 | return cached value | PROGRAM | service | PC-P-001 | DIRECTLY_SUPPORTED | 03 |
| N4 | lookup | PROGRAM | repository boundary | PC-P-002 | DIRECTLY_SUPPORTED | 04 |
| N5 | absence predicate | BUSINESS_RULE | service | PC-P-002 | DIRECTLY_SUPPORTED | 05 |
| N6 | cache write | PROGRAM | cache boundary | PC-P-002 | DIRECTLY_SUPPORTED | 06 |
| N7 | return found value | PROGRAM | service | PC-P-002 | DIRECTLY_SUPPORTED | 07 |
| N8 | return NOT_FOUND | PROGRAM | service | PC-P-002 | DIRECTLY_SUPPORTED | 05 |

| Source | Relationship | Target | Membership | Evidence state | Evidence |
|---|---|---|---|---|---|
| N1 | evaluates | N2 | both | DIRECTLY_SUPPORTED | 01–02 |
| N2 | selects hit | N3 | PC-P-001 | DIRECTLY_SUPPORTED | 02–03 |
| N2 | selects miss | N4 | PC-P-002 | DIRECTLY_SUPPORTED | 02–04 |
| N4 | supplies result | N5 | PC-P-002 | DIRECTLY_SUPPORTED | 04–05 |
| N5 | absent | N8 | PC-P-002 | DIRECTLY_SUPPORTED | 05 |
| N5 | present | N6 | PC-P-002 | DIRECTLY_SUPPORTED | 05–06 |
| N6 | continues to | N7 | PC-P-002 | DIRECTLY_SUPPORTED | 06–07 |

| PC-D ID | Dimension | PC-P-001 | PC-P-002 | Classification | Consequence / assumptions | Evidence |
|---|---|---|---|---|---|---|
| PC-D-001 | input | key | key | SAME | same function parameter | DIRECTLY_SUPPORTED 01 |
| PC-D-002 | lookup | cache get | repository find | DIFFERENT | different explicit access | DIRECTLY_SUPPORTED 03–04 |
| PC-D-003 | output | cached value | found value or NOT_FOUND | CONDITIONAL | equivalence requires cached value equal to repository value; freshness unknown | DIRECTLY_SUPPORTED return paths 03–07; INSUFFICIENT_EVIDENCE freshness |
| PC-D-004 | explicit write | none | cache put if found | DIFFERENT | miss can populate cache; hidden side effects unknown | DIRECTLY_SUPPORTED 03–07 |
| PC-D-005 | termination | immediate return | absent or found return | DIFFERENT | no repository fallback on hit shown | DIRECTLY_SUPPORTED 03–07 |

Scenarios: hit with fresh/stale value (PC-D-003); miss found (PC-D-002/004/005); miss absent (PC-D-003/004/005). No tests executed. Static hit avoids explicit repository lookup, but latency and correctness tradeoffs require workload and freshness evidence. No optimal-path ranking.

```mermaid
flowchart TD
 N1[resolve] --> N2{cache contains key?}
 N2 -->|true| N3[Return cached value]
 N2 -->|false| N4[Repository lookup]
 N4 --> N5{Absent?}
 N5 -->|yes| N8[Return NOT_FOUND]
 N5 -->|no| N6[Cache put]
 N6 --> N7[Return found value]
```

NO EDGE ESTABLISHED: cache hit to repository lookup; cache invalidation or freshness guarantee. Next: inspect actual cache contract and repository behavior if available. All line references are to synthetic-v1 above; no actual source or MCP calls.
