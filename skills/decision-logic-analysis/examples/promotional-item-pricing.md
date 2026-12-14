# Illustrative decision reconstruction — promotional item pricing

This is a bounded teaching example based on prior AH01 findings, not a fresh source audit or a complete artifact. See [handoff validation](../../../validation/analytical-handoff/README.md). Evidence is inherited/reported; exact source locators must be retrieved during DEC01.

| Decision | Purpose |
|---|---|
| DEC-D-001 | Select adjusted price basis |
| DEC-D-002 | Determine whether selected adjustment improves applicable base |

| Predicate | Expression (semantic paraphrase, not literal source) | True | False |
|---|---|---|---|
| DEC-P-001 | Sale price non-null and unequal to retail | DEC-P-002 | DEC-O-002 |
| DEC-P-002 | Sale adjusted unit price <= retail adjusted unit price | DEC-O-001 | DEC-O-002 |
| DEC-P-003 | Selected adjusted total strictly less than applicable base total | DEC-O-003 | DEC-O-004 |

DEC-P-003 belongs to DEC-D-002; the comparison base is sale when on-sale, even if retail candidate wins, otherwise retail. DEC-P-001/002 belong to DEC-D-001.

| Outcome | Effect / continuation |
|---|---|
| DEC-O-001 | Select sale candidate; proceed to improvement decision |
| DEC-O-002 | Select retail candidate; proceed to improvement decision |
| DEC-O-003 | Retain improvement; later finalization outside this example |
| DEC-O-004 | Clear adjustments and restore applicable base; later finalization outside this example |

DEC-S-001: illustrative quantity 1, retail 100, sale 80, adjusted candidates both 70; on-sale true, tie selects sale, 70 < 80, retain improvement. NOT_RUN.
DEC-S-002: same bases, adjusted candidates both 80; tie selects sale, equality fails strict improvement, clear/restore. NOT_RUN.
DEC-G-001: no-candidate fallback, null-sale method distinctions, early guard, negative rejection and synchronization not represented in this subset. DEC01 must inspect them where material.
DEC-G-002: executable on-sale predicate differs from documentation suggesting sale below retail; normative intent unresolved.
DEC-G-003: exact source paths/ranges/revisions and evaluation ordering require fresh evidence. No claim of runtime execution.
