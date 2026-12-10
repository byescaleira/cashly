# Roadmap

What Cashly can gain after the restructuring, with the subscription as the axis. The data analysis engine (past, present and forecasts) is in [analytics.md](analytics.md). Each item says what it delivers and the technology; everything is part of Cashly Pro. The technical prerequisites are in [backlog.md](backlog.md).

## Where the app is

**Already does:**
- **Logging:** transactions with installments and status.
- **Splitting:** among participants.
- **Planning:** categories with a budget, tags and profiles.
- **Reports:** forecast and financial health (score from 200 to 1,000).
- **Search.**
- **Local intelligence:** category suggestion (Naive Bayes) and averages.
- **Data:** iCloud, JSON/CSV backup and automatic backup.
- **Reminders:** for due dates.
- **Settings:** alternate icons and theme.

**Does not use yet:** App Intents, WidgetKit, ActivityKit, Foundation Models, LocalAuthentication or Core Spotlight. StoreKit 2 and TipKit came in with phase 8.

**Product gaps:**
- accounts and cards (with a statement);
- recurrences (fixed bills, salary, subscriptions);
- savings goals;
- settling up between participants.

## 1. Subscription: Cashly Pro (main)

### Model

Free trial and then paid: everything unlocked during the trial and, after that, the app requires the subscription. Decided on 2026-10-09. The app has not been published yet, so there are no old users to preserve.

- **7-day free trial:** StoreKit introductory offer on both plans. Apple controls eligibility (once per Apple ID in the subscription group) and billing starts by itself at the end of the trial, unless the person cancels.
- **After it expires:** the data stays visible in read mode, and exporting (JSON and CSV) stays available. Logging, editing and the advanced features require the subscription. Locking in a person's data leads to bad ratings and review risk.
- **No artificial limit during the trial:** the person sees the whole app, including AI, widgets and reports.
- **Store items are separate:** what is bought in the Journey store stays the person's with or without a subscription. Without Pro, the Journey only pauses.

### Plans

- **Cashly Pro Monthly and Cashly Pro Yearly**, in the same subscription group (`cashly.pro.monthly`, `cashly.pro.yearly`). The yearly has an equivalent discount of about 40%.
- **Price:** R$ 14.90/month and R$ 99.90/year, adjustable later in App Store Connect.
- **Family Sharing** turned on, because household finances are a natural use.
- **Offers without a server:**
  - offer codes for partnerships and influencers;
  - win-back offers for those who canceled, set up in App Store Connect.

### Implementation (StoreKit 2, no server)

- **Domain:** `Entitlement` (trial, active, expired) and the `EntitlementProviding` protocol. Features ask `entitlement.canWrite` and do not know StoreKit.
- **`FeatureStore` target:**
  - `StoreModel` (`@Observable`) listens to `Transaction.updates` from the moment the app opens, reads `Transaction.currentEntitlements` and loads the `Product`s.
  - The paywall is the native `SubscriptionStoreView(groupID:)`, with Cashly's marketing header. Restore and redeem-code buttons via `.storeButton(.visible, for: .restorePurchases, .redeemCode)`, terms and privacy links via `.subscriptionStorePolicyDestination`.
  - `.subscriptionStatusTask(for:)` at the root keeps the status up to date.
  - Manage subscription via `.manageSubscriptionsSheet`.
- **Lock:** a `.requiresPro()` modifier on the write actions shows the paywall when there is no active subscription. The read screens and the export stay open.
- **Settings > Cashly Pro:** status, renewal, manage, restore and redeem code.
- **Status for widgets and intents:** a read-only copy in the App Group. The source of truth stays StoreKit, which validates the JWS on the device.
- **Tests:**
  - `Cashly.storekit` file in the scheme for the simulator;
  - `SKTestSession` (StoreKitTest) for purchase, renewal, expiration and refund;
  - subscription state tests (trial, active, expired, refunded) with a fake provider.
- **Metrics:** through App Store Connect (free-trial conversion, retention, cancellations). No third-party SDK, keeping the "Data Not Collected" privacy label.

### Where the paywall appears

- **At the end of onboarding**, offering the free trial: "Experimente 7 dias grátis".
- **On opening the app without an active subscription**, after the trial or a cancellation, over the data in read mode.
- **When trying to log or edit without a subscription.**
- **In Settings > Cashly Pro**, with status, manage, restore and redeem code.

### What stays with you

- **In App Store Connect:**
  - accept the paid apps agreement and fill in banking and tax details;
  - create the group and the products (`cashly.pro.monthly`, `cashly.pro.yearly`) with the free trial and pt-BR texts;
  - capture the paywall screen for review;
  - create sandbox testers.
- **In `Info.plist`:** fill in `CashlyTermsURL` and `CashlyPrivacyURL`. Guideline 3.1.2 requires terms (EULA) and privacy on the paywall and in the store description.

## 2. Onboarding and usage tips

- **Onboarding of 3 to 4 screens:**
  - what Cashly does;
  - create the profile;
  - choose the currency and the suggested categories;
  - set the first budget.
  - An "Explorar com dados de exemplo" option (`SampleData` already exists).
  - Permissions are asked for at the moment of use; the notifications one, for example, only when turning on a reminder.
- **TipKit** (done in phase 8.6): contextual tips with event rules (`CashlyTips.transactionSaved`, `journeyOpened`) and parameters, at most one per day, state synced through iCloud. Siri and widget tips come with phase 9.
- **In-app help:** local frequently asked questions and the What's New screen, which already exists.

## 3. System integrations

**Prerequisites:**
- composition outside the window ("Services outside the window" in the backlog);
- an App Group.

Widgets read a small snapshot (JSON) that the app writes to the App Group on every change. This avoids moving the SwiftData database, which would require a migration.

| Feature | What it delivers | Technology |
| --- | --- | --- |
| Siri and Shortcuts | "Adicionar gasto", "Quanto gastei este mês?", "Quanto sobra em Mercado?", "Marcar conta como paga"; they appear in Spotlight and in the Shortcuts app with no setup | App Intents, `AppShortcutsProvider`, `AppEntity` for category, tag and profile |
| Wallet automation | On paying with Apple Pay, Shortcuts sends the amount and merchant to "Adicionar gasto"; Cashly offers the ready-made shortcut and a walkthrough | Shortcuts "Transaction" automation + App Intent |
| Action Button and Control Center | "Novo gasto" in one tap | `ControlWidget` + App Intent |
| Widgets | Month balance, budget per category (`Gauge`), upcoming due dates, a "mark as paid" button; Lock Screen, StandBy, Mac and visionOS | WidgetKit, interactive widgets |
| Live Activities | "Fatura vence hoje" with a pay action; travel mode with the tag's spending in real time | ActivityKit (local update) |
| Notifications | Budget alerts at 80% and 100%, weekly summary, "Marcar paga" and "Adiar 1 dia" actions, due date as Time Sensitive | UserNotifications (categories and actions) |
| Face ID | Optional lock, discreet mode that hides amounts, blur in the app switcher | LocalAuthentication |
| Spotlight | Transactions and categories searchable in the system | `IndexedEntity` |
| Calendar | Due dates and installments in the Calendar | EventKit (write-only access) |
| Contacts | Pick participants from Contacts | `ContactAccessButton` |
| Receipt | Photograph a receipt or invoice and fill in amount, date and merchant | Vision (document recognition) + Foundation Models |
| Foundation Models | Free text becomes a transaction ("almoço 45 com João ontem"); month summary; "Pergunte ao Cashly" with tools that query the local database | `LanguageModelSession`, `@Generable`, `Tool`; fallback when `SystemLanguageModel.default` is not available |
| Import | OFX/CSV statements with a category suggestion | `fileImporter` + parser |
| Mac | Add from the menu bar, keyboard shortcuts | `MenuBarExtra`, `keyboardShortcut` |
| Apple Watch | Balance complication and spending by voice | watchOS + App Intents |

Out of reach without a server:
- **Open Finance (automatic connection to banks):** requires a contracted aggregator and a backend.
- **FinanceKit:** from what the documentation showed so far, it does not cover Brazilian accounts (to be confirmed).

### Phase 9 steps

| Step | Delivery |
| --- | --- |
| 9.1 | Base outside the window: App Group, `CashlyServices` (composition with no screen, with profile and database as parameters), JSON snapshot of the month written to the App Group on every change — done |
| 9.2 | App Intents: "Adicionar gasto", "Quanto gastei este mês?", "Quanto sobra em <category>?", "Marcar conta como paga"; `AppEntity` for category, tag and profile; `AppShortcutsProvider`; Spotlight with `IndexedEntity` — done |
| 9.2a | Expense capture (`capture.md`): `Capture` and `MerchantMemory`, schema V5, `CaptureTransactionIntent` for the Wallet automation, a notification per capture with actions and an icon counter — done |
| 9.3 | Widgets: month balance, budget per category, upcoming due dates (a tap opens the bill in the app); Lock Screen, StandBy, Mac and visionOS — done |
| 9.4 | Control Center and Action Button ("Novo gasto"); Wallet automation with the ready-made shortcut and the walkthrough — done |
| 9.5 | Notifications with actions: budget alerts at 80% and 100%, weekly summary, "Marcar paga" and "Adiar 1 dia", Time Sensitive due date — done |
| 9.6 | Face ID: optional lock, discreet mode and blur in the app switcher — done |

## 4. Missing finance features

- **Recurrences:** fixed bills, salary and subscriptions generate entries and due dates on their own. The app detects subscriptions by the spending pattern and shows "Suas assinaturas: R$ X/mês".
- **Goals (savings pots):** objective, deadline, suggested monthly contribution and progress. They link to gamification and content.
- **Settling up:** resolves the P1 "Who paid" in the backlog. Shows who owes whom and generates the charge (section 7).
- **Accounts and cards:** balance per account; card with closing, due date and statement; transfers. It is the biggest domain change and goes together with the accrual and `Obligation` items in the backlog.
- **Net worth:** investment balances entered by hand (no quotes) and the evolution of net worth.
- **Debts:** snowball or avalanche plan, with a payoff date.

## 5. Journey and store

Gamification (level, streak, achievements, challenges and missions) and the store of items bought with real money live in the Journey tab. Rules, catalog, prices and build are in [gamification.md](gamification.md). Moved up to phase 8 on 2026-10-12, together with the subscription.

## 6. Content and investments

- **Financial education pills:**
  - short texts inside the app, optionally updated by a remote file;
  - tracks: emergency fund, getting out of debt, 50/30/20, first investment.
- **Calculators with real data:**
  - emergency fund from the average spending of the last months, the difference from generic calculators;
  - compound interest;
  - how much to save per month for a goal;
  - CDI versus savings account, with Selic, CDI and IPCA from the Central Bank's public API (SGS, free) or typed in.
- **Tips from the data:** for example, "Delivery subiu 30% em relação à sua média". They use local statistics and, when available, text from Foundation Models.
- **Regulatory care:** recommending specific assets is an activity regulated by the CVM (accredited analyst or advisor). The app stays on education and simulation, with the notice "não é recomendação de investimento". Partnerships with brokers only after legal analysis.

## 7. Data sharing

- **Month report** as an image or PDF, with `ImageRenderer` + `ShareLink`.
- **Split billing:**
  - a ready message with the amount and a Pix Copia e Cola generated on the device (static BR Code with the person's Pix key);
  - a reminder to charge again.
- **Shared household budget:**
  - CloudKit sharing (`CKShare`) with a partner or family.
  - **Investigate first:** whether SwiftData already exposes the shared database. If not, the shared part uses `NSPersistentCloudKitContainer` or `CKSyncEngine`. It is the highest-risk item on this list.
- **Export for the accountant:** the CSV already exists; filtering by period and category is missing.

## 8. Easter eggs

Small surprises that reinforce the retro identity without getting in the way of use. All stay on the device, do not affect data and do not appear in review or import flows.

- **Secret icons:** an extra icon in the picker that only appears after something rare, like closing three months in a row within budget or tapping seven times on the current icon in Settings › Icon.
- **Score of 1,000:** on reaching the maximum score, the number glows with an SF Symbols effect and a short vibration, once a month.
- **Dates:** confetti on the first day of the year, bats passing across Home on October 31, discreet snow on December 25.
- **Curious amounts:** logging exactly R$ 42.00 or R$ 1,234.56 shows a fun message in the transaction footer.
- **Icon dollar sign:** holding the dollar sign on the welcome screen makes it spin like a coin.
- **Hidden credits:** pulling the "About" screen past the end reveals the credits in end-of-movie style.
- **Rules:** respect "Reduce Motion" and "Reduce Transparency", never block an action, appear at most once per session and have a switch in Settings › Development to test.

## Suggested order

| Phase | Delivery | Why |
| --- | --- | --- |
| 8 | **Journey, store and Cashly Pro:** gamification engine and durable events, Journey tab, StoreKit with items and plans, paywall with a free trial, read mode after expiring, Settings › Cashly Pro, onboarding, TipKit (steps in [gamification.md](gamification.md)) | It is the priority and goes live with the first launch |
| 9 | **Quick capture:** App Group, shared composition, App Intents, Wallet automation, Control Center, widgets, notifications with actions, Face ID and discreet mode | Logging fast is what keeps the person in the app after the trial |
| 10 | **Essential finances:** recurrences, goals, settling up with Pix | Closes the gaps that competitors already cover |
| 11 | **Intelligence:** Foundation Models (free text, summary, questions), receipt, PDF report, Live Activities | A differentiator that justifies the price |
| 12 | **Engagement:** content and calculators (which enter the store as items), tips from the data, easter eggs | Retention and renewal |
| 13 | **Expansion:** accounts and cards with a statement, shared budget, OFX import, Apple Watch, Mac in the menu bar | Biggest effort and domain risk |
