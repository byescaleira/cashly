# Validation

How to verify Cashly, from the automatic checks to what depends on real devices and data.

## Automatic

Run before each commit; Xcode Cloud repeats the same steps (see [architecture.md](architecture.md#continuous-integration)).

```sh
scripts/lint.sh
scripts/build.sh Debug
scripts/test.sh
scripts/audit.sh
```

For the layout on large screens, `scripts/ui-test.sh` runs the `CashlyUITests` scheme (default: iPad Pro 13", iOS 27; another destination with `CASHLY_TEST_DESTINATION`, a single test with `-only-testing:CashlyUITests/<Classe>/<teste>`). At the end it exports captures and measurements to the folder printed after `Captures:`. The captures of the iPad in landscape are rotated in the file, but they show the whole screen.

`scripts/audit.sh` builds `CashlyAudit` in Release and runs `check`, which fails with exit code 1 if any check differs:

| Group | What it checks |
| --- | --- |
| Migration | Synthetic V1 database opened in the current schema: 2 users, 1 category, 1 budget, 1 tag, 1 transaction and 1 participant; R$ 100.01 becomes 10,001 cents, an equal split adds up to the original and the owner's three installments add up to 5,001 cents; the legacy tag becomes an ID |
| Preview | `SampleDatabase` loads 5 users and 10 transactions |
| Volume | 1,000 records: first page of 50, next page without repeating IDs, the user's total in cents, detail by ID, another user cannot see the record, budget conflict resolved with one alias preserved |

## Purchases (StoreKit)

`SKTestSession` only works in a test bundle hosted in the app: in the package tests the process is `com.apple.dt.xctest.tool`, StoreKit refuses the configuration (`SKServiceErrorDomain Code=2`, "Error saving configuration file") and no product loads (verified on Xcode 27.0 beta 6 with iOS 27.0). For that reason the purchase tests live in the `CashlyStoreTests` target (folder `Cashly/CashlyStoreTests`, iOS, hosted in `Cashly.app`), with the shared scheme `CashlyStoreTests` and the test plan `Cashly/StoreKit.xctestplan`, which points to `Cashly/Cashly/Cashly.storekit` and runs serially.

```sh
scripts/store-test.sh
scripts/store-test.sh -only-testing:CashlyStoreTests/StoreKitTests/Subscription
```

Default: iPhone 17, iOS 27; another destination with `CASHLY_TEST_DESTINATION`. Each test opens a new `SKTestSession` (`resetToDefaultState`, `disableDialogs`, `clearTransactions`) and uses the real `StoreKitClient` and `StoreModel`, with an in-memory database and one user for the Journey credits.

| Group | What it checks |
| --- | --- |
| Catalog | All `ShopItem`s load; displayed price, period and 7 free days of Monthly and Annual; store prices; cents of `Product.price` (known issue, below) |
| Subscription | Free trial on each plan and eligibility before and after (the whole group loses it); forced renewal becomes paid; expiring (renewal off and accelerated time); turning renewal off keeps Pro; refund revokes; Ask to Buy pending, approved and declined; simulated purchase failure; billing retry (`inBillingRetryPeriod`) and back to paid when resolved; grace period (`inGracePeriod`) keeps Pro; restore in a second `StoreModel` |
| Store | A non-consumable is bought and stays in the second `StoreModel`; the full pack unlocks the icons; restore; refund removes the item; consumables credit the Journey on each purchase |
| Plan change | `PlanChange` suite (Annual at level 1, Monthly at level 2), checking `planSwitch`, `ProSubscription.scheduledPlan`, `entitlement`, `ProRule.isPro` and `proMonths` |

Cases covered by `PlanChange`:

- [x] upgrade Monthly → Annual right away (`upgradeStartsAnnualRightAway`): new Annual transaction, the Monthly one marked `isUpgraded` and not renewing, `entitlement` paid throughout the switch (sampled while `switchPlan()` runs), `ProRule.isPro` true and the next switch offers Monthly;
- [x] downgrade Annual → Monthly only at renewal (`downgradeWaitsForTheRenewal`): no new transaction, Annual paid until the same date, `scheduledPlan == .proMonthly`, no `planSwitch` and "Switches to Monthly on …"; at forced renewal the paid Monthly arrives, which offers Annual;
- [x] going back to the original plan before renewal cancels the downgrade (`buyingTheCurrentPlanAgainCancelsTheDowngrade`): buying Annual again creates no transaction and charges nothing, clears `scheduledPlan` and the next renewal stays Annual;
- [x] switching plans does not give the free trial back (`switchingNeverGivesTheTrialBack`, in both directions, and `upgradingDuringTheTrialEndsItAndStartsPaying`);
- [x] Pro tenure keeps counting through the switch (`tenureKeepsCountingAcrossTheSwitch`, in both directions): a subscription bought 100 days ago with `PurchaseOption.purchaseDate(_:)` gives `proMonths == 3` before and after;
- [x] switch during the free trial (`upgradingDuringTheTrialEndsItAndStartsPaying` and `downgradingDuringTheTrialKeepsItAndSwitchesWhenItEnds`), with the answers in [subscription.md](subscription.md#storekit-testing-answers-2026-10-19).

### Workflow in Xcode Cloud

Set up in App Store Connect › Cashly › Xcode Cloud › Manage Workflows:

1. **New workflow** `StoreKit`, product Cashly, workspace `Cashly.xcworkspace`.
2. **Environment**: latest Xcode (27.x) and latest macOS. If all the tests fail with `SKInternalErrorDomain Code=3`, pin an Xcode and simulator version where StoreKit Testing works (see the limitations below).
3. **Start Conditions**:
   - Pull Request Changes to `development` and `main`, with **Files and Folders** restricted to `CashlyKit/Sources/FeatureStore/`, `CashlyKit/Sources/CashlyDomain/Store/`, `Cashly/Cashly/Cashly.storekit`, `Cashly/CashlyStoreTests/` and `Cashly/StoreKit.xctestplan`.
   - Branch Changes on `development` with the same filter.
   - Scheduled: weekly, on `development`, to catch Xcode and simulator changes.
4. **Action Test**: iOS platform, scheme `CashlyStoreTests`, test plan `StoreKit`, destination iOS Simulator › iPhone 17 (Recommended Simulators or pinned iOS 27), Required to pass.
5. No Archive or Post-Actions; email notification only on failure.

`ci_scripts/ci_pre_xcodebuild.sh` does not run lint or audit on the `CashlyStoreTests` scheme (the main workflow already does).

### Limitations

- Xcode Cloud only simulates local StoreKit: it does not touch the sandbox or App Store Connect. Prices, periods and offers come from `Cashly.storekit`; a difference between the file and App Store Connect only shows up in the sandbox ([subscription-sandbox.md](subscription-sandbox.md)).
- StoreKit Testing behaviors on Xcode 27.0 beta 6 with iOS 27.0, marked with an intermittent `withKnownIssue` (the test keeps passing when Apple fixes it):
  - `Product.price` loses the cents with the BRA/pt_BR storefront (14.90 becomes 14), although `displayPrice` comes out right. It only affects the price per month and the savings on the paywall in local StoreKit.
  - On a billing retry without grace period, the failed renewal stays in `Transaction.currentEntitlements`, so `StoreModel` keeps Pro. In production Apple removes the subscription from `currentEntitlements` in this state.
- `expireSubscription(productIdentifier:)` changes the `SKTestSession` transaction but does not reach `Transaction.currentEntitlements`; the expiring test turns renewal off and accelerates time (`timeRate = .oneRenewalEveryTwoSeconds`). The tests also do not depend on `Transaction.updates`: after each `SKTestSession` action they call `refresh()` until the state changes, for up to 10 s.
- Renewal with accelerated time (`oneRenewalEveryTenSeconds`, `oneRenewalEveryTwoSeconds`) arrives late or not at all: the new transaction appears 3.5 to 10 s after the expiration (with the purchase date moved back to the expiration), and sometimes the subscription stays expired with `willAutoRenew == false`. Changing `timeRate` after the purchase does not speed up the subscription. For that reason `PlanChange` uses `forceRenewalOfSubscription` and `purchaseDate(_:)`, never accelerated time. On the run after a session with accelerated time, the first test may hang for about 150 s with `SKServiceErrorDomain Code=2` (`Error finishing transaction`).
- `clearTransactions()` is slow to give free trial eligibility back; `StoreKitFixture` waits for both plans to become eligible (up to 5 s) before each test.
- There are reports of StoreKit Testing broken on other combinations (Xcode 26.5 with iOS 26.5: `SKInternalErrorDomain Code=3` on everything). If Xcode Cloud changes version and all the tests fail like this, pin Xcode and the simulator in the workflow.
- It is not possible to simulate Apple's sheet (cancel by the user), billing messages, Family Sharing or a real device change.

## Manual diagnostics

```sh
swift build -c release --package-path CashlyKit --product CashlyAudit
CashlyKit/.build/release/CashlyAudit create-legacy /tmp/cashly-legacy/legacy.store
CashlyKit/.build/release/CashlyAudit audit /tmp/cashly-legacy/legacy.store
CashlyKit/.build/release/CashlyAudit preview
CashlyKit/.build/release/CashlyAudit benchmark 10000
CashlyKit/.build/release/CashlyAudit profile <pasta do benchmark>/benchmark.store
```

- `audit` copies the SQLite and the WAL/SHM files to a temporary folder before opening them with the current schema; the original database is not touched. Close the app before copying a real database. The report of a real database may contain IDs and totals and must stay local.
- `benchmark` creates the data in its own temporary folder and prints the path in `BENCH_STORE`; `profile` accepts only that `benchmark.store`.
- The times come from one local run, without CPU isolation; they are not a latency promise on an iPhone. Earlier reference: 50 thousand transactions in the same month took 12.1 s in the period summary (see [backlog.md](backlog.md)).

## Before distributing

1. **CloudKit on two signed devices.** Offline and reconnection, references that arrive at different times, a budget conflict edited on both, deletions, user switching and two windows on the iPad.
2. **Backup.** Export on one device, erase everything, import and check counts and totals; import on a second device with iCloud and see the records reach the first.
3. **Interface.** Create, edit and delete in each editor; inspector on the iPad; iPhone in landscape; app on the Mac; VoiceOver and Dynamic Type in the charts and icon pickers.

In the simulator the app uses the local database with CloudKit off; on devices, the `iCloud.cashly` container needs the capabilities and the signing.
