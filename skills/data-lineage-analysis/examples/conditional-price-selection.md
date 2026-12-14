# FIELD_LIFECYCLE — illustrative conditional price selection

Synthetic example only. Not extracted from any application or validated against CoreStory. All line numbers below refer to this numbered illustrative listing, not repository source.

## Illustrative source

```text
01 function calculate(item, policy):
02     candidate = item.retail
03     if policy.allowSale and item.sale is not null:
04         if item.sale < candidate:
05             candidate = item.sale
06     item.effective = candidate
07     return calculateSubtotal(item.effective, item.quantity)
```

## Scope
One item price, from retail/sale inputs to subtotal consumer. No external configuration, persistence or runtime evidence. Revision: synthetic example v1.

## Field inventory

| ID | Qualified identity | Type/scope | Role | Evidence state | Lines |
|---|---|---|---|---|---|
| DL-F-001 | calculate:item.retail | item field; type unspecified | input | DIRECTLY_SUPPORTED | 02 |
| DL-F-002 | calculate:item.sale | item field; type unspecified | candidate input | DIRECTLY_SUPPORTED | 03–05 |
| DL-F-003 | calculate:policy.allowSale | policy field | guard | DIRECTLY_SUPPORTED | 03 |
| DL-F-004 | calculate:candidate | local | working value | DIRECTLY_SUPPORTED | 02–06 |
| DL-F-005 | calculate:item.effective | item field | selected value | DIRECTLY_SUPPORTED | 06–07 |
| DL-F-006 | calculate:item.quantity | item field | consumer input | DIRECTLY_SUPPORTED | 07 |

## Transition inventory

| ID | Source | Operation | Target/consumer | Predicate and alternate | Ordering | Evidence state | Lines |
|---|---|---|---|---|---|---|---|
| DL-T-001 | DL-F-001 | initialize | DL-F-004 | unconditional within function | before selection | DIRECTLY_SUPPORTED | 02 |
| DL-T-002 | DL-F-002 | override | DL-F-004 | allowSale and non-null sale and sale below candidate; otherwise retain | after T001, before T003 | DIRECTLY_SUPPORTED | 03–05 |
| DL-T-003 | DL-F-004 | copy | DL-F-005 | after selection | before T004 | DIRECTLY_SUPPORTED | 06 |
| DL-T-004 | DL-F-005 | consume | calculateSubtotal argument 1 | on reaching return expression | after T003 | DIRECTLY_SUPPORTED | 07 |

All references are to synthetic example v1; abbreviated T identifiers in ordering refer to the corresponding DL-T identifiers. No BR or dependency IDs supplied.

## Effective-value scenarios

| Scenario | Initial | Conditions | Transitions | Selected value | Consumer | Evidence |
|---|---|---|---|---|---|---|
| Sale selected | retail | allowSale, sale non-null, sale below retail | DL-T-001/002/003/004 | sale | calculateSubtotal arg 1 | DIRECTLY_SUPPORTED |
| Policy disabled | retail | not allowSale | DL-T-001/003/004 | retail retained | same | DIRECTLY_SUPPORTED |
| Sale absent | retail | allowSale, sale null | DL-T-001/003/004 | retail retained | same | DIRECTLY_SUPPORTED |
| Sale not lower | retail | allowSale, sale non-null, sale >= retail | DL-T-001/003/004 | retail retained | same | DIRECTLY_SUPPORTED |

Assume valid comparable inputs and normal completion. No runtime execution performed.

## Gaps and validation
Input origins outside function unknown. Policy binding and calculateSubtotal implementation absent. NO EDGE ESTABLISHED to persistence or final order total. Do not infer subtotal formula from function name. Verify caller and consumer implementation if scope requires it.
