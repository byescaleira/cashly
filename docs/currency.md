# Currencies and exchange rates (2026-10-15)

Goal: let Cashly handle more than one currency without losing the honesty of the numbers. Every conversion is a **supporting estimate**: banks apply their own rates, spread and closing dates, so the statement amount may differ. Every screen that shows a converted amount says so.

## Rate sources

| Order | Source | Use |
| --- | --- | --- |
| 1 | `fawazahmed0/exchange-api` on jsDelivr (`cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@{data}/v1/currencies/{base}.min.json`) | Main. Free, no key, CDN (~0.3 s), about 150 currencies, any base, history since 2024-03-02, weekends included |
| 2 | Mirror of the same API on Cloudflare Pages (`{data}.currency-api.pages.dev`) | When jsDelivr fails |
| 3 | Frankfurter (`api.frankfurter.dev/v1/{data}?base=`) | Fallback. ECB reference rates since 1999, about 30 currencies, business days only |

- No API key, so nothing secret goes in the app.
- The `CashlyExchange` target handles the network and the cache; the features only know the `ExchangeRateProviding` protocol of the domain.
- One request brings the whole table of a base on a date (`ExchangeTable`). The table of a past date never changes and stays in the cache forever; today's (`latest`) is valid for one hour.
- The currencies offered for payment are the ones the API lists and the system recognizes as an ISO currency (no metals or cryptocurrencies). Without a network, the list falls back to the app's 10 currencies.

## 1. Changing the app currency

Each record keeps the currency it was saved in (`currencyCode`). When the person changes the app currency, Cashly fetches right away the rates from all the app's currencies to the new one and stores a `CurrencyCorrection` (target currency, date, rates) in the settings.

- On read, records saved in another currency appear converted by the correction, marked as an estimate (`CurrencyEstimate` on `Transaction` and on `Budget`). Totals, budgets and charts use the converted amount.
- **The converted amount is never saved.** In the editor, the amount, installments and participants of an estimated record are locked, and saving returns the original amount and currency. Description, category, date, tags and status stay editable.
- Going back to the old currency creates a new correction, with the rates of that moment; the records in that currency show again without conversion.
- Without a network at the moment of the change, the currency changes without a correction (as before: only the symbol) and Ajustes › Moeda offers to fetch the rates again.

## 2. Transaction paid in another currency (Cashly Pro)

In the editor, "Paga em" chooses the payment currency. The amount field becomes the amount paid in that currency, and right below it appears the real amount in the app currency.

- The rate is the one from the **transaction date**, fixed: the person does not edit it. Changing the date or the currency fetches the rate again; changing the amount only redoes the calculation.
- Saved in `TransactionEntity`: `paidCurrencyCode`, `paidMinorUnits`, `exchangeRate` (exact decimal text: 1 paid unit = rate in the record's currency) and `exchangeRateDate`. The real amount goes in the usual `amountMinorUnits`, so installments, participants, budgets and reports do not change.
- Choosing a currency different from the app's requires Cashly Pro; without Pro it opens the paywall.
- The transaction row shows the paid amount in the background (for example "¥ 1.500").

## 3. Quick converter

Button on the Início toolbar, route `.converter`, target `FeatureConverter`. Amount, source currency, target currency, quick swap and a result with the rate and the time of the quote. It uses the most recent rate (`latest`), with the estimate notice in the footer.

## Database and backup

- Schema V6: the four optional fields in `TransactionEntity`. V5 stays frozen in `CashlySchemaV5`. Lightweight migration, CloudKit compatible.
- Backup: `TransactionRecord` gains `currency` and the data of the payment in another currency; `BudgetRecord` gains `currency`. All optional, so old backups keep opening with the file's currency.

## Steps

| Step | Delivery |
| --- | --- |
| a | Domain (`ExchangeTable`, `ExchangeRateProviding`, `TransactionExchange`, `CurrencyEstimate`, `CurrencyCorrection`, `Money` conversion), `CashlyExchange` with cache, schema V6 and backup |
| b | Correction when changing the currency, converted reading and locked editors for estimated records |
| c | Transaction paid in another currency in the editor, with Pro |
| d | Quick converter |
| e | Test on the physical iPhone |
