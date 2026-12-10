# Analytics engine

Financial intelligence is the center of Cashly. This document defines how it is built: isolated from the interface, with real financial math, statistical and machine learning models on the device, and language models only to chat and explain. Adding a new analysis should cost one file, its tests and one registry line.

## Principles

1. **Numbers come from calculation, never from the language model.** Math and statistics calculate; ML models estimate with declared uncertainty; the LLM only narrates, answers and organizes. Every LLM answer is checked against the facts it received.
2. **Isolated in layers.** The engine knows neither SwiftUI nor SwiftData. It receives an immutable snapshot of the data and returns typed results. The features only display.
3. **Each analysis is a plugin.** It declares what data it needs, the minimum history, the version and the result type. A registry discovers, schedules, caches and ranks.
4. **Traceable.** Every result carries its origin: method, version, parameters, data revision, confidence and the transactions that serve as evidence. This is what feeds "Como calculamos" on the screen.
5. **Measured.** Forecasts go through backtesting with standard metrics. The choice of model is made by data, not by opinion.
6. **Private.** Everything runs on the device by default. Apple's Private Cloud Compute is optional for heavier reasoning. Nothing goes to third parties without the person's explicit choice.

## Layers

```mermaid
flowchart TB
    Store[(SwiftData)] -->|LedgerSource| L0
    subgraph CashlyAnalytics
      L0[Dataset<br/>LedgerSnapshot, lançamentos, calendário BR]
      L1[Séries<br/>reamostragem, cubo por categoria, tag, pessoa, estabelecimento]
      L2[Matemática<br/>juros, TVM, TIR, amortização, CET, estatística robusta]
      L3[Modelos<br/>previsão, detecção, simulação]
      L4[Motor<br/>Analysis, registro, agenda, cache, ranqueamento, origem]
      L0 --> L1 --> L3
      L2 --> L3 --> L4
    end
    ML[CashlyAnalyticsML<br/>Create ML, Core ML, NaturalLanguage] -.implementa.-> L3
    AI[CashlyAnalyticsAI<br/>Foundation Models: narração, assistente, ferramentas] --> L4
    L4 --> UI[FeatureInsights e superfícies das features]
```

### L0 Dataset

- **`LedgerSource`:** protocol defined in the engine and implemented by `CashlyData`, which delivers one `LedgerSnapshot` per revision.
- **`LedgerSnapshot`:** normalized, immutable facts.
  - **Postings:** one per installment and per accrual month, in signed cents, with category, tags, status, each participant's share, installment index and the source transaction.
  - **Budgets** and **calendar**: business days, national holidays and typical payment dates.
- **Incremental update:** the snapshot is rebuilt only when `datasetRevision` changes, and the series are updated by difference. This replaces the full reread of the month that the backlog points to as a bottleneck.

### L1 Series

- **`TimeSeries`:** daily, weekly or monthly, with resampling and calendar.
- **Aggregation cube:** person × category × tag × merchant × month.
- **Features for models:**
  - lags and moving averages;
  - day of month and business day;
  - payday week;
  - months with the 13th-month salary, IPVA, IPTU and school supplies (Brazilian seasonality from January to March and from November to December).

### L2 Math (`FinancialMath`, `Statistics`)

- **Time value of money:** PV, FV, PMT, NPV and IRR (Newton with a bisection safeguard). Rate conversion (monthly ↔ yearly, nominal ↔ effective).
- **Installment plans:**
  - Price and SAC tables;
  - **CET** (total effective cost) of an installment purchase;
  - **implicit cost of "installments with no interest"** when there is a cash discount;
  - comparison with the yield of idle money (CDI as entered).
- **Inflation:** real × nominal values by IPCA, to compare different years fairly.
- **Robust statistics:**
  - median, MAD and quantiles;
  - exponential moving average;
  - Welford's algorithm for incremental updates;
  - bootstrap for intervals.
- **Performance:** vectors with Accelerate (`vDSP`), to run years of history in milliseconds.

### L3 Models

**Forecasting (`Forecaster`):**
- Models: naive, seasonal naive, robust mean, damped ETS/Holt-Winters and **Croston**, the latter for sporadic spending categories (medical, maintenance) where the mean misleads.
- **Automatic selection:** each series picks its model by backtest. The ensemble weights by error.
- **Output:** central value and interval (p10–p90). The interval coverage is measured.

**Detection:**
- **Outliers:** robust z-score by median and MAD.
- **Level shift:** CUSUM. Example: "since July your transport spending has moved to a higher level".
- **Recurrences and subscriptions:** periodicity plus description similarity.
- **Drift by category.**

**Simulation:**
- **Monte Carlo of cash flow:** chance of ending the month in the red and the likely date of reaching a goal.
- **Debt plan** (avalanche × snowball).
- **"What if" scenarios.**

**Prescription:**
- budget suggested by quantile of the history;
- cuts with the greatest effect and least effort;
- reallocation between categories.

**On-device ML (`CashlyAnalyticsML`, implementing L3 protocols):**
- **Global forecasting model:** `MLBoostedTreeRegressor` (Create ML, runs on the iPhone) trained with the L1 features of all of the person's categories. It joins the ensemble only when it wins the backtest.
- **Text and merchants:** NaturalLanguage sentence embeddings (`NLEmbedding.sentenceEmbedding`, which ships with the system; `NLContextualEmbedding` needs a resource download and returns per-token vectors) to group similar descriptions ("NETFLIX.COM", "Netflix *123") and suggest a category by nearest neighbors. Replaces the current Naive Bayes when it measures better.
- **Pretrained models (Core ML):** a description → category classifier trained off the device with synthetic and public Brazilian data, personalized on the device by the person's own neighbors.

### L4 Engine

```swift
protocol Analysis: Sendable {
    associatedtype Output: AnalysisOutput
    static var id: AnalysisID { get }
    static var version: Int { get }
    static var requirements: DataRequirements { get }
    func run(_ context: AnalysisContext) async throws -> Output
}
```

- **`AnalysisContext`:** gives access to the snapshot, the series, the models and the results of other analyses declared as dependencies. The engine builds a graph and runs in order.
- **Output types:**
  - `Metric`: number with unit and comparison;
  - `Forecast`: series with interval;
  - `Finding`: one relevant fact;
  - `Recommendation`: an action with estimated impact;
  - `Series`: for charts.
  - All carry `Provenance` (method, version, parameters, revision, confidence, evidence).
- **Schedule:** runs when the data changes (with a short delay) and with priority for the visible surface. Heavy work (retraining, backtest) goes to `BGProcessingTask`. Everything is cancelable and cached by revision.
- **Ranking:** impact in reais × urgency × confidence × novelty × the person's feedback (dismissed, found useful).
- **Analysis classes:** descriptive (what happened), diagnostic (why, such as decomposing the variation into price × quantity and contribution by category), predictive (what comes next) and prescriptive (what to do).

### L5 Language models (`CashlyAnalyticsAI`)

Uses Foundation Models on iOS 27 through the `LanguageModel` protocol, which allows swapping the provider without changing the rest:

| Provider | When | Plan |
| --- | --- | --- |
| `SystemLanguageModel` (on the device) | Insight narration, free text → transaction, short answers | Pro |
| `PrivateCloudComputeLanguageModel` | Questions that need more reasoning or context, such as the monthly report | Pro |
| Server model (e.g. Claude) | Only if the person turns it on, with a notice that the data leaves the device; needs a backend | Decision pending |

- **Narrator:** receives `Finding`s and `Metric`s and returns text by guided generation (`@Generable`). Each number cited is validated against the input; if it does not match, the text is discarded and a ready-made sentence template is used.
- **"Pergunte ao Cashly" assistant:**
  - tools (`Tool`) that call the engine: totals, series, forecasts, transactions by filter and simulations;
  - controlled tool-calling mode (`ToolCallingMode`);
  - the answers cite the evidence.
- **Input and documents:** free text → structured transaction; receipt by image with `OCRTool`.
- **Evaluation:**
  - set of questions with expected answers, running in `CashlyAudit`;
  - repeat at every iOS version, because the system model changes with updates;
  - token and latency measurement with the Xcode instrument.

## Code structure

```
CashlyAnalytics/          sem UI, sem SwiftData, sem frameworks de ML
  Dataset/                LedgerSource, LedgerSnapshot, Posting, BrazilianCalendar
  Math/                   TimeValue, Amortization, EffectiveCost, Inflation, Statistics
  Series/                 TimeSeries, Resample, Cube, Features
  Forecast/               Forecaster, Naive, SeasonalNaive, ETS, Croston, Ensemble, Backtest
  Detect/                 Outliers, Changepoint, Recurrence, Drift
  Simulate/               MonteCarlo, DebtPayoff, Goals, Scenario
  Engine/                 Analysis, Registry, Scheduler, Cache, Ranking, Provenance
  Analyses/               um arquivo por análise
CashlyAnalyticsML/        Create ML, Core ML, NaturalLanguage
CashlyAnalyticsAI/        Foundation Models: Narrator, Assistant, Tools, Evaluation
FeatureInsights/          destaques, detalhe com "Como calculamos", assistente
```

- **Dependencies:** `Domain` ← `Analytics` ← (`AnalyticsML`, `AnalyticsAI`) ← `FeatureInsights`. `CashlyData` implements `LedgerSource`.
- **Shared components:** an `InsightsModel` in `FeatureCore` serves the components that other features use (notice in the editor, card on Início), without one feature importing another.

## Quality

- **Synthetic personas in `CashlyMock`:** salaried worker, self-employed with irregular income, family with installment plans, student, retiree. That is 3 to 5 years of data with Brazilian seasonality, used in tests and in the backtest.
- **Property tests on the math.** Examples: NPV at the IRR is zero; the sum of SAC installments equals principal plus interest; resampling preserves totals.
- **Backtest in `CashlyAudit`:** `analytics backtest` reports MAE, MASE and interval coverage by persona and by model. CI fails if a change worsens the metrics beyond a margin.
- **Performance budget:** run the default set of analyses on 5 years of data under a limit measured in `benchmark`.
- **Cold start:**
  - with little history, use rules and certain information (installments, marked recurrences);
  - show "ainda aprendendo" instead of making things up;
  - confidence grows with the data.

## Data worth keeping

1. **Due date and payment date** separate from the purchase date (accrual, in the backlog). They allow real cash flow and late payments.
2. **Recurrence marked by the person**, to complete automatic detection.
3. **Normalized merchant**, separate from the free description. Comes from Wallet, the receipt and the assistant.
4. **Record creation date**, to measure habit without depending on the purchase date.
5. **Feedback on insights** (dismissed, useful), stored locally for the ranking.

## First analyses

| Analysis | Class | Basis |
| --- | --- | --- |
| Installment commitments in the coming months | Predictive (certain) | Postings |
| Pace of the month and projected close | Predictive | Daily series + typical curve of the month |
| How much I can spend per day | Prescriptive | Remaining budget ÷ days, minus upcoming recurrences |
| Category out of pattern | Diagnostic | Robust mean + z-score |
| Comparison at the same point of the month | Descriptive | Daily series |
| Subscriptions and recurrences | Descriptive | Recurrence + embeddings |
| Forecast by category with a range | Predictive | Ensemble + backtest |
| Suggested budget | Prescriptive | Forecast quantiles |
| Real cost of the installment plan (CET) | Diagnostic | TVM + CDI |
| Risk of ending in the red | Predictive | Monte Carlo |
| Decomposition of the month's variation | Diagnostic | Contribution by category |

## Início organized by questions

On 2026-10-16 Início started answering four questions, and the intelligence was replanned in stages I1 to I6. Until then the engine had five direct-calculation analyses, only about how much was spent against the plan, and a parallel intelligence (means and Naive Bayes with manual training) outside it.

| Block | What it answers | Stage |
| --- | --- | --- |
| Resumo do Cashly | two or three sentences and one action, narrated from the month's facts (Pro) | I5 |
| Como está o mês | summary, forecast, available and health | already exists |
| Para onde vai o dinheiro | variation by frequency × amount, merchants, small purchases that add up, day of the week | I2 |
| Onde dá para economizar | recurring charges with yearly cost and budgets to create; the return to the usual level stays as a recommendation of Fora do padrão | I3 |
| O que vem aí | installments, how much is freed when they end and risk of ending in the red | I3 and I4 |

### Facts, recommendations and ranking

- **`Finding`:** one relevant fact from an analysis, with a subject (category, merchant), theme (`month`, `spending`, `saving`, `upcoming`), monthly impact in cents, confidence and evidence. It may carry a `Recommendation` with the estimated monthly saving.
- **`InsightRanking`:** orders the facts by impact × confidence × the person's feedback. Used where the person gives feedback (Fora do padrão and, in I3, Onde dá para economizar); the descriptive sections of I2 show the facts in the order of the analysis itself.
- **`InsightFeedback`:** the person marks a fact as expected this month and it disappears until the next month. Kept only on the device, per profile. In the saving suggestions, "Manter" (recurring charge) and "Não sugerir" (budget to create) hide the suggestion for good (`dismissed`).
- **Suggestions without training (`Suggestions`):** budget value by `BudgetRule` (median of the months with spending among the six calendar months before, rounded up to the ten) and category by description (Naive Bayes), calculated from the snapshot on the spot. The manual training, the Ajustes › Inteligência screen and the forecast by tag (which nothing used) are gone; the suggestions remain behind the `intelligence` flag.

## Phases

| Phase | Delivery |
| --- | --- |
| A. Foundation (done) | `CashlyAnalytics` with dataset, series, math, engine and provenance; `LedgerSource` in `CashlyData`; three certain analyses (installments, pace, how much I can spend) |
| A+. Início (done) | Comparison at the same point of the month and categories out of pattern; sections Este mês, Comparado aos outros meses, Fora do padrão and Próximos meses on Início |
| I1. Facts and ranking (done) | `Finding`, `Recommendation`, `InsightRanking` and `InsightFeedback`; current analyses emit facts; "Esperado neste mês" in Fora do padrão; suggestions calculated from the snapshot in place of the trained service |
| I2. Where the money goes (done) | `SpendingDrivers` (frequency × amount), `TopMerchants`, `SmallPurchases`, `WeekdayPattern`; sections O que mudou, Compras que se repetem, Compras pequenas and Por dia da semana on Início |
| I3. Where to save (done) | `RecurringCharges` (subscriptions and fixed bills with yearly cost), `SuggestedBudgets`, `EndingInstallments`; sections Cobranças recorrentes and Orçamentos para criar, and "Livre a partir de" in Próximos meses; "Manter" and "Não sugerir" hide the suggestion for good |
| I4. Models (done) | `Forecaster` (naive, seasonal, median, exponential smoothing and Croston, chosen by backtest with a p10–p90 range) and `NextMonthForecast` in Próximos meses; `OverPlanRisk` (Monte Carlo with a seeded generator) in the month's Previsão; `CashlyAnalyticsML` with `EmbeddingClassifier` (NaturalLanguage sentence embeddings) competing with Naive Bayes on accuracy on the person's own data |
| I5. Narration (done) | `CashlyAnalyticsAI`: Resumo do Cashly at the top of Início, written on the device by `SystemLanguageModel` with `@Generable` from the facts the sections show, without numbers; each sentence must cite the fact's name and appears under the name of the section it comes from. Any digit, currency symbol, percentage or nonexistent fact discards the text, and the section disappears. The weekly summary by notification went to the backlog |
| I6. Pergunte ao Cashly | assistant with engine `Tool`s on Private Cloud Compute; receipt by image |

Phases B to G from before were redistributed: forecasting and ML in I4, detection in I2 and I3, applied math in I3 and I4, language in I5 and I6, interface in each stage.
