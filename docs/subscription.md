# Cashly Pro freemium (2026-10-15)

Replaces the "free trial and then read mode" model (decisions of 2026-10-09 and 2026-10-12). Cashly becomes **freemium**: logging and editing are free forever and Pro sells analysis, intelligence, data safety, Claude Code and exclusive items.

## What is free and what is Pro

| Free forever | Cashly Pro |
| --- | --- |
| Log, edit and delete transactions, categories, budgets, tags and profiles | **Engine analyses** on the Home tab: Month Projection, History and Unusual, Future, Variation, Tags and Score (and the MCP's `run_analysis`) |
| Resolve a budget conflict, convert captures, Siri, Shortcuts, widgets and controls | **Intelligence**: suggestions (lightning buttons), the Intelligence screen and whatever comes next (on-device LLM) |
| Complete Journey: streak, challenges, XP, achievements and store | **Automatic backup**, folder in iCloud Drive, restore backup and import spreadsheet |
| Basic Home tab: Available, Biggest expenses and Month summary | **Claude Code (MCP)**: turn on the server and all the tools |
| Export JSON and CSV, erase everything, sync through iCloud | **Exclusives** (phase 4): the Gold icon collection and the Gold avatar section |
| Items bought in the store | Pro-time achievements (the others are the same for everyone) |

- **Data is never locked in.** Exporting stays free (Apple guideline and a project rule).
- **Same plans:** `cashly.pro.monthly` R$ 14.90 and `cashly.pro.yearly` R$ 99.90, both with 7 days free.
- **Journey the same for everyone.** The "Jornada pausada" state goes away; Pro only adds the subscription-time achievements.

## Gate

- `ProPitch` (`FeatureCore`): one case per locked component (projection, other months, unusual, next months, planned × spent, tags, score, intelligence, backup, import, Claude Code), with a section, title, incentive sentence, symbol and color.
- `ProAccess` (`\.pro`): `isPro` (trial, active subscription or the `pro` flag turned off), `present()` and `perform(_:)` only for actions of Pro features. Out go `canWrite`, `Route.requiresPro`, the route gate in `MainScreen`, the one for deep links, notifications and App Intents, and the `PausedSection`.
- Outside the window, `CashlyServices.isPro()` replaces `canWrite()` and applies to the automatic backup on opening and to the MCP.
- **On losing Pro:** the automatic backup stops (the files stay, exporting stays free), the MCP server turns off, the exclusive icon and photo in use go back to the default (Colors icon; initials in the suggested color), and what was bought in the store stays.

## Cashly Pro card per screen (`ProShowcaseSection`)

Since 2026-10-15 (the user's request), the invitation is **per screen, not per section**. Without Pro, the Pro sections disappear (`ProOnly { … }`), with no blurred preview, and each screen that had Pro features gets **one** "Cashly Pro" card (`ProShowcaseSection(.home | .data | .intelligence | .claudeCode)`, in `FeatureCore`):

- hero: a crown (filled `SymbolBadge`, mustard, `.badgeXL`, `bounce` on appearing), the screen title in `.titleMedium` and a descriptive sentence that starts with what stays free ("Registrar continua grátis…", "Exportar continua grátis…");
- one row per feature of the screen (`ProPitch`): a mustard badge, the title and a sentence about what it delivers;
- the main button "Conhecer o Cashly Pro", which opens the paywall.

| Screen | Where the card goes | Features listed |
| --- | --- | --- |
| Home | right after "Disponível" | month grade, projection, comparison with other months, unusual, next months, planned × spent, tags |
| Settings › Data and Backup | after Export | automatic backups (device and iCloud Drive), import backup and spreadsheet |
| Settings › Intelligence | the whole screen | smart budget, automatic categorization, forecast by tag, learns only on the device |
| Settings › Claude Code | the whole screen | questions about the money, analyses, import statements in a conversation, approval of each connection |

With Pro, the card disappears and the sections come back.

## Paywall

- The Free × Pro table now shows the new model: log and edit ✓/✓, Journey ✓/✓, Widgets, Siri and export ✓/✓, Analyses and forecasts —/✓, Intelligence —/✓, Automatic backups and import "Só exportar"/✓, Claude Code —/✓. The "Exclusive icons and avatars" row only comes in with phase 4, when they exist.
- The hero says what Pro adds: "Análises, inteligência e backups além de tudo o que é grátis".
- **Automatic offer:** after onboarding and, without Pro, at most once every 7 days on opening. The rest comes from context (per-screen cards, locks, store, Settings).

## Pro-time achievements

- A new **Cashly Pro** group with four achievements: 1 month (bronze), 6 months (silver), 1 year (gold) and 2 years (gold). The time is accumulated (trial and subscription count; the intervals are merged, so a switched plan does not count twice).
- Source: `StoreClient.history()` reads `Transaction.all` of the plans; `StoreModel` calculates the covered months and writes one `GameEvent` `.proMonth` per full month on the current profile, with the unique key `pro-month-<n>`. The achievement counts these events, like the store credits.
- No XP (level cannot be bought) and outside the "next achievements"; the "Conhecer o Cashly Pro" action in the sheet only appears for those who are not Pro.

## Exclusives

- **Gold icons:** a new `gold` collection in `AppIcon` (4 `CashlyIconGold*` icons), no `ShopItem`; access through `PackAccess.pro`, which shows the "Pro" chip and opens the paywall.
- **Gold avatars:** a new `gold` section in `ProfileIllustration`, 20 golden animals from ipaslogo.com chosen by appearance (lion cub, fox, golden retriever, hamster, tiger, shiba, giraffe, squirrel, chick, Pomeranian, amber golem, corgi, duckling, bee, sun bear, fennec, camel, yellow fish, honey bear and Labrador), fixed list in `design/avatars/select_gold.py`, same access `PackAccess.pro`.
- Do they appear in the store? Not as an item: the Pro card in the store mentions the exclusives.

## Achievement sheet

`CelebrationScreen` moves to the guide pattern (like `AchievementDetailScreen`): the animated medal of the achievement or the level, title, sentence, XP chip and "Continuar". The sheet's background gets a short rain of **coins and notes** (`MoneyRainView`, `Canvas` + `TimelineView`, 2.5 s): golden coins spinning on the Y axis and green notes swaying as they fall. With Reduce Motion there is no rain.

## Phases

1. **Freemium gate:** `ProAccess.isPro`, removal of the write locks and of the paused Journey, free intents, notifications and deep links, backups, import, intelligence and MCP in Pro, new paywall and weekly offer. Tests.
2. **Curtain:** `ProCurtain` and its application on the components. Design review.
3. **Pro-time achievements:** StoreKit history, `GameEvent.proMonth`, new group, texts and tests.
4. **Exclusives:** Gold icons, Gold avatars, `PackAccess.pro` and a return to the default on losing Pro.
5. **Achievement sheet** with the rain of coins and notes.
6. **Docs and verification:** `decisions.md`, `gamification.md`, `roadmap.md`, `capture.md`, the apple-sdd `monetization.md` reference, 10 languages, build on the 3 platforms, tests and a check on the iPhone.

## Plan change and losing Cashly Pro (2026-10-18)

### Group levels

The "Cashly Pro" group has two levels: **Yearly at level 1** (top) and **Monthly at level 2**. It is like this in `Cashly.storekit`; in App Store Connect the order still needs to be checked by the main session with the user's ok. `ShopItem.planLevel` repeats the order in the domain.

- **Monthly → Yearly** is an upgrade: it applies immediately and Apple refunds the unused part of the monthly, prorated.
- **Yearly → Monthly** is a downgrade: Yearly continues until renewal and Monthly starts then (the change stays scheduled in `autoRenewPreference`).
- The app only buys the other plan of the group; StoreKit decides and makes the switch.

### Subscription state

- `StoreClient.subscriptionStatuses()` reads `Product.SubscriptionInfo.status(for:)` of the group (the group ID comes from the `subscriptionGroupID` of the last transaction of each plan). The transaction and `renewalInfo` go through `VerificationResult`: without a verified transaction the status is discarded; without verified `renewalInfo`, the renewal data stays empty.
- The domain type is `ProSubscription` (`CashlyDomain`; `SubscriptionStatus` collides with a StoreKit type): state (`subscribed`, `expired`, `inGracePeriod`, `inBillingRetry`, `revoked`), current plan, whether it renews, plan of the next renewal, renewal or expiration date, end of the grace period, expiration reason and whether it is a free trial.
- `StoreClient.statusUpdates` listens to `Product.SubscriptionInfo.Status.updates` (e.g. renewal turned off in the system Settings) and `StoreModel` rebuilds the state on every notice.
- `StoreTransaction.isUpgraded`: transactions replaced by an upgrade do not count as the current plan (they stay in the Pro time, because the intervals are merged).

### The single "is Pro" rule

`StoreState.load` (in `FeatureStore`) joins `currentEntitlements` and the statuses, and is used by `StoreModel.refresh()` and by `ProRule.isPro(isEnforced:)`, which is now the body of `CashlyServices.isPro()` (automatic backup on opening). Order:

1. `pro` flag turned off → Pro;
2. developer simulation (`StoreOverride`) → whatever it says;
3. with a group status → `ProSubscription.grantsPro(at:)`: subscribed until expiration (with 1 day of slack if renewal is on, so a late renewal does not drop Pro and reset the icon and photo), grace until the end of the grace period; billing retry without a grace period, expired and revoked are not Pro;
4. without a status (offline or never subscribed) → the subscription transaction in `currentEntitlements`, without checking the date, because StoreKit already only returns subscribed or in grace.

This fixes the bug in which the window showed Pro in the grace period (entitlement present) but `CashlyServices.isPro()` required `expirationDate > now` and turned off backup and MCP.

### Expiration with the app open, foreground and refund

- After each `refresh()`, `StoreModel` schedules another one for the end of access (`nextCheck`, end of grace or expiration, plus 1 s).
- `MainScreen` calls `store.refresh()` on returning to the foreground.
- Refund and revocation arrive through `Transaction.updates` (`handle` finishes the transaction and rebuilds the state).
- In all these cases the `entitlement` stops being active, `ProAccess.isPro` drops and the "on losing Pro" path runs as before: `MainScreen` resets the exclusive icon and photos (`dropProIcon`, `dropProPhotos`), `MCPModel.isPro` turns off the server, the automatic backup does not run on the next opening and the store purchases stay (`owned` does not depend on the subscription).
- The end-of-trial reminder is deleted when the trial stops renewing (renewal turned off or plan switched).

### Settings › Cashly Pro

| Situation | Plan row | Extra |
| --- | --- | --- |
| Subscribed, renews | "Active" · "Renews on …" | "Switch to Annual" (on Monthly) or "Switch to Monthly" (on Yearly) |
| Renewal off | "Active" · "Pro until … (renewal off)" | "Turn On Renewal" · "Keep Cashly Pro after …." (opens Manage subscription); no plan switch, because there is no next renewal |
| Downgrade scheduled | "Active" · "Switches to Monthly on …" | no switch (already scheduled); buying Yearly again would cancel the downgrade without charging, see the answers below |
| Free trial | "Free Trial" · "Trial ends on …" | no switch (stays in Manage subscription); the upgrade would end the trial and charge at once, the downgrade would only change the billing at the end of the trial |
| Grace period | "Active" · "Pro until … while Apple retries the payment" | "Update Payment Method" notice, which opens Manage subscription |
| Billing retry | "On Hold" · "Pro returns once the payment goes through" | the same notice; no "Subscribe" or free trial |
| Expired or revoked | "Expired" · "Expired on …" | "Subscribe" |

- The switch opens the `PlanSwitchScreen` sheet, in the style of `ShopItemScreen` (measured height): title, what changes and when (upgrade: starts today, with a prorated refund of the Monthly; downgrade: Yearly continues until the date and Monthly starts then), the price of the target plan, the main button "Switch for …/year" or "Switch on …" (`pro.switch.confirm`) and "Not Now". It is not a `confirmationDialog`, which is kept for destructive actions. "Turn On Renewal" uses `appTint` (action); mustard is kept for status.
- On macOS the notice and Manage subscription open `apps.apple.com/account/subscriptions`.
- Identifiers for the screenshots: `pro.switch`, `pro.payment` and `pro.renewal`.
- **Billing retry outside the Pro screen:** the person is still a subscriber. The Settings root swaps "Come Back to Cashly Pro" for the "Update Payment Method" row (`pro.payment`), "Plan and Purchases" shows "On Hold" and so does the profile chip (warning tone). `ProAccess` gets `isOnHold`: the per-screen "Cashly Pro" cards say "Update Payment Method" and `present()` opens Manage subscription (`CashlyNavigation.isManagingSubscription`) instead of the paywall; the weekly offer on opening does not appear; the Pro card in the store shows "On Hold".
- **Free trial only for those who never subscribed:** `trialDays(for:)` returns nothing when there is any subscription status, including on the paywall cards.
- **Approved Ask to Buy** through `Transaction.updates` clears the item's `pending`.
- **No "Expired" in the future:** `lapsed()` uses the revocation date when there is one and ignores future dates; with no past date, the state is `.none`.
- Text and logic stay in `StoreModel+Subscription` (`planTitle`, `planDetail`, `paymentNotice`, `canSubscribe`, `planSwitch`, `switchPlan()`); `ProSection` only draws.

### Developer simulation

Settings › Developer › Store gets four states for the screenshots: **Renewal Off** (Yearly not renewing), **Downgrade Scheduled** (Yearly with Monthly at renewal), **Grace Period** (Yearly in grace for 13 days) and **Billing Retry** (Yearly in billing retry, without Pro). The simulated "Pro" is now Monthly, to show the "Switch to Annual". The simulation builds a `ProSubscription` and the `Entitlement` comes out of the same rule.

### Tests

- `CashlyDomainTests/ProSubscriptionTests`: Pro by state, renewal slack, grace, billing retry, revoked and expired, free trial, scheduled switch, choice among several statuses and levels.
- `FeatureStoreTests/ProPlanChangeTests` (with `FakeStoreClient`): grace is Pro in the window and in `ProRule` (the bug), billing retry without grace is not, revoked and expired are not, flag and simulation come before StoreKit, expiration with the app open drops Pro on the date, renewal turned off and refund arrive while `start()` listens, an upgrade transaction is ignored, upgrade and downgrade with texts and purchase, trial with no switch and no reminder when renewal is turned off, and the simulated states.
- They also cover: billing retry without a free trial, renewal turned off with no switch and with "Turn On Renewal", approved Ask to Buy clearing `pending`, `lapsed()` with no future date, the "On Hold" chip (`GeneralSettingsTests`) and `presentPro(isOnHold:)` (`ProAccessTests`).
- `CashlyStoreTests/PlanChangeTests` (with `SKTestSession`, real `StoreKitClient` and `StoreModel`): immediate upgrade, downgrade at renewal, canceling the downgrade by buying the current plan, a switch during the free trial in both directions, a free trial that does not come back and Pro time that keeps counting. The cases are in [validation.md](validation.md#purchases-storekit).

### StoreKit Testing answers (2026-10-19)

Measured in `SKTestSession` (Xcode 27.0 beta 6, iOS 27.0, iPhone 17 Pro) and checked against Apple's documentation.

**a. Buying the other plan during the free trial**

- **Monthly in trial → Yearly (upgrade):** the purchase applies at once. A new Yearly transaction arrives, **with no offer** (paid, expires in 1 year), the Monthly trial stops renewing and the `entitlement` goes from `.trial` to `.active`. The person loses the free days that were left and is charged on the spot. Trial eligibility stays empty.
- **Yearly in trial → Monthly (downgrade):** the purchase returns success, but no transaction is created. The Yearly trial continues to the end, only `autoRenewPreference` becomes Monthly: at the end of the trial the charge is the Monthly one. `scheduledPlan == .proMonthly` and `planDetail` says "Switches to Monthly on …".
- Apple: "Existing subscribers are not eligible for an introductory offer for any product within the same subscription group. For example, customers are not eligible if they are upgrading, downgrading, or crossgrading" (Implementing introductory offers in your app). Upgrades apply at once and downgrades at the next renewal (Handling Subscriptions Billing; WWDC20 10661).
- Conclusion: hiding the switch on Monthly in trial is right, because "Switch to Annual" would end the trial and charge the year on the spot. On Yearly in trial, the downgrade takes nothing away: the trial continues and Monthly only starts at the end of it.

**b. Does buying the current plan again cancel a scheduled downgrade?**

- **Yes.** Paid Yearly with Monthly scheduled → `buy(.proYearly)` returns success with no new transaction and no charge, `autoRenewPreference` goes back to Yearly, `scheduledPlan` becomes `nil`, `planSwitch` offers Monthly again and the next renewal is Yearly. The same holds during the free trial.
- Apple, in `DID_CHANGE_RENEWAL_PREF`: "If the subtype is empty, the customer changed their renewal preference back to the current subscription, effectively canceling a downgrade" (App Store Server Notifications, `notificationType`).

**c. Is there a gap with empty `currentEntitlements` on automatic renewal?**

- **In StoreKit Testing, yes, but the 1-day slack does not cover it.** With `oneRenewalEveryTenSeconds`, each renewal arrived 3.5 to 10 s after the expiration (the new transaction comes with the purchase backdated to the previous expiration). In that gap `currentEntitlements` is empty **and the status already says `expired` with `willAutoRenew == false`** and `expirationReason == nil`. Since the slack only applies to `subscribed` with renewal on, `StoreModel` and `ProRule` drop Pro until the renewal arrives. In some runs the accelerated renewal did not even arrive.
- Apple: "During the 24-hour period before the subscription expires, the App Store starts trying to renew it automatically" and "The App Store renews the subscription slightly before it expires, to prevent any lapse in the subscription. However, lapses are still possible", for example on a billing problem, which becomes a billing retry or grace period (Handling Subscriptions Billing). In production, then, the renewal arrives before the expiration and there should be no gap.
- Conclusion: the measured gap is an artifact of the accelerated time and does not justify the slack. The slack stays useful for another case, which `SKTestSession` does not reproduce: status still `subscribed` with the date passed because the device did not sync (offline at renewal time), and `nextCheck` landing on the exact date. It stays as it is; check in the sandbox (monthly renewal every 5 min) whether the status goes through `expired` before the new transaction.
- No clear defect in the code: the tests passed without changing `StoreModel` or `ProSubscription`.

**Interface recommendations (not implemented)**

1. **"Keep Annual" with the downgrade scheduled:** today there is no way to undo it from the app. By item b, `buy(.proYearly)` is enough, with no charge. It is worth showing the option on the "Switches to Monthly on …" row.
2. **Downgrade on Yearly in a free trial:** it is possible to offer "Switch to Monthly" with the trial end date. The trial continues and only the next charge changes.
3. **Upgrade on Monthly in a free trial:** keep it hidden. If it ever appears, the text must say the trial ends and the year is charged on the spot.
