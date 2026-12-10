# Income, expenses and planning by period

Implemented on 2026-10-04, following the guidance to decouple budget and transaction.

## Current model

`Transaction` has an explicit owner, category, type (`expense`/`income`), a positive value in BRL cents, date, status and installment/split information. It has no `Budget`, `budgetID` or mandatory budget. The commands receive `categoryID`, `TransactionKind` and `Money`, instead of budget snapshots and monetary values in `Double`.

`Budget` still represents planning by category and month. The read association uses `FinancialPeriodKey(ownerID, categoryID, month)`. The month represents the accrual of the operation or installment. Each budget receives only the consumption of the matching expenses; income does not offset budget consumption.

```mermaid
flowchart LR
    T[Transação: entrada ou saída] --> C[Categoria e proprietário]
    T --> D[Data e competência das parcelas]
    C --> K[FinancialPeriodKey]
    D --> K
    B[Orçamento: limite planejado] --> K
    K --> Q[Consulta de consumo por período]
```

Creating, editing or deleting a budget does not rewrite entries. An operation can exist before there is any planning; adding the budget later makes the consumption appear in the query for the matching month/category. Budget conflicts affect planning, without blocking valid entries. Conflict resolution does not remap transactions.

The transaction mapper queries categories and participants, without fetching budgets or walking aliases. The category and type filters are applied in the persisted query. The budget association uses an in-memory index by period key, avoiding comparing each transaction with the whole budget history.

## Income behavior

Income is supported in the domain contracts, in persistence, in queries and in calculations. There is no income/expense selector, no type filters and no dedicated labels in the list. The editor creates expenses by default and preserves the type when editing; creating income through the interface is not yet in scope.

The result is the difference between valid income and expense entries in the period, including the accrual of installments. It does not represent a reconciled bank balance: there are no independent accounts or settlements yet. Canceled entries have zero contribution. The "to receive" status is not the same concept as the income type; the type is explicit and is not inferred from the status.

Splitting between participants remains a capability of expenses. The write domain rejects income with participants. Income can have installments, using the same deterministic distribution in cents. Spending forecasts are trained exclusively with expenses; category selection by that classifier stays restricted to expenses.

The transaction draft keeps a catalog of categories and tags, independent of month/budget. The `TransactionEditorModel` preserves the type when editing an existing entry and measures the impact of the edit on the budget without counting the original transaction twice. The earlier planning notices and indicators remain presentation information, without making a budget mandatory to save the transaction. Removing a category is blocked when there are entries that use it, even when there is no budget.

## V3 migration

V1 and V2 have frozen historical layouts. V3 adds `categoryID` and `kind` to transaction storage; old records assume `expense` (raw value 0), preserving the existing interpretation of expenses. The structure migration is additive V1 → V2 → V3, followed by data normalization.

Normalization extracts the category/owner from the old link when necessary. References not yet received by CloudKit are still preserved and are resolved later. The legacy column `TransactionEntity.budget` stays in the schema for storage compatibility, used only as a migration input. New writes leave this column empty; the domain, forms, operation queries and budget consumption do not use it as a relationship.

Deleting a budget requires that its pending legacy records can be normalized, avoiding the loss of the only information that allows recovering them. Budgets with historical resolution aliases keep the existing protection; removing all budgets also removes those planning records, preserving already normalized transactions.

Do not erase stores to migrate. Publishing the CloudKit schema and coexistence with old clients need verification on signed devices. Old clients that keep editing the legacy link may diverge from V3's independent classification; there is no promise of two-way editing between these architectures.

## Automated verification

`CashlyDataTests` (`FinancialFlowTests`), `FeatureCoreTests` and the `Feature…Tests` use an in-memory database, without touching the user's database. They verify creation without a budget, association by accrual, change/removal of planning, income/expense, cancellation, profile isolation and creation/editing through the editor models. They also confirm that income does not take part in the expense estimator's samples.

The tests verify R$ 1,200.05 of income, R$ 133.35 of expense in the first month and R$ 1,066.70 of result. An expense of R$ 100.01 in three installments produced R$ 33.34 / R$ 33.34 / R$ 33.33. All entries remained after deleting the budget.

The migrations were run on copies of the V1 and V2 fixtures: they preserved 2 users, 1 category, 1 budget, 1 tag, 1 transaction and 1 participant, with no pending references. The original value of 10,001 cents stayed equal to the sum of the splits, and the owner's installments added up to their 5,001 cents. The existing diagnostics for tags, conflicts, isolation and preview also passed.

The validation steps are in [validation.md](validation.md). Accounts, obligations, settlement, Siri, App Intents and Foundation Models are in [backlog.md](backlog.md).
