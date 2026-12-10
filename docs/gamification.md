# Journey and store

The Journey turns the habit of looking after money into visible progress: level, streak, achievements and challenges. The Store gathers the Cashly Pro plans and items bought with real money (icons, personalization, game aids and financial content). This document defines the rules, the catalog and the build. Decided on 2026-10-12.

## Principles

1. **Progress comes from data, not from taps.** Level, streak and achievements are calculated from the transactions, the budgets and a small event log. The calculation is a pure, tested function, the same on every device.
2. **Never encourage spending.** The streak counts days on which the person *followed* their finances, not days on which they spent: logging something or marking "hoje não gastei" keeps the streak. No XP depends on the amount spent.
3. **No paying to win.** What is bought is cosmetic, content or convenience. Level and achievements cannot be bought.
4. **Private.** Everything stays on the device and in the person's iCloud. No ranking, no Game Center, no third parties. The Journey can be turned off in Settings.
5. **Celebrate with restraint.** SF Symbols effects, `sensoryFeedback` and a short rain of coins and notes, respecting "Reduce Motion".

## Where it lives

A tab of its own, **Journey** (`trophy` icon), prominent at the end of the bar, in place of the old Search (removed on 2026-10-12):

- **Top:** the level title in a chip, "Nível n" as a big number and the total XP; inside the group, "x de y XP" in the accent color, the XP still missing and the level bar between the chips of the current and next level (it fills when opened); below, the next title with a 5-segment bar (the levels of the current title) and "faltam n níveis". No circular ring: the app uses linear bars.
- **Streak:** a full flame that pulses when the day is done (an outline when it is not yet), a count with an animated numeric transition and the status of the day right below; a strip of the last seven days (flame = followed, snowflake = covered by a freeze, empty circle = missed, dashed = today not yet) that enters in a cascade; record and freezes side by side; the next milestone (7, 30, 100 or 365 days, the consistency achievements) with a bar and the days still missing; and the "Hoje não gastei" button.
- **Weekly missions:** three short tasks, renewed every Monday; a "done/3" chip in the title, the "+25 XP" reward always visible (gray until completed, olive afterwards), a bar that fills when opened with "done/goal", a symbol swap and a vibration on completion, and "Missões novas em n dias" in the footer.
- **Challenges:** with no challenge, the section suggests three types (one easy, one medium and one hard, among the unlocked ones, changing every week) with a symbol in the theme color, a sentence, chips for duration, difficulty and XP, and the "Ver todos os desafios" button. The picker is a sheet with a navigation stack: at the top, how many challenges exist and the cost rule; then one section per theme (Spend less, Limits, Habits, Budgets) with a colored header and a sentence for the theme, and each type with a symbol, title, rule, chips and, when it cannot be started, the reason with a lock; at the end, the recent challenges (completed with "+XP", lost with "Perdido"). Tapping a type opens the setup: a hero with the animated symbol, title, rule and chips; a category card (chosen or, in "Cut the biggest expense", the largest of last month) with last month's spending and, on the cap, the amount field with the suggestion; a summary card in the theme color with the goal ("Até R$ 640 com Restaurantes neste mês"), the period ("De hoje até domingo, 18 de out."), the reward, the cost (free, swap or no swaps), the notice that it ends the current challenge and the lock; and the "Começar desafio" button (or "Obter trocas", which opens the store item in the sheet itself). The active challenge shows the symbol and XP in the theme color, the sentence with the goal, the bar, the days remaining and the caption for the type's measure (days without spending, days followed, tagged expenses, "R$ x de R$ y", note…); in the spending challenges the bar gains the period marker and the pace (of the month or of the week).
- **Achievements:** an overall bar of unlocked ones, the three closest (locked, not secret, by progress) with a bar, "x de y" and XP, and a grid per group (First steps, Consistency, In the black…) with the count of each group; locked ones as a silhouette, started ones tinted in the level color with a small bar, and secret ones as "?". The detail sheet follows the guide pattern (title and criterion, an animated medallion in SwiftUI, up to three lines with status, reward and hint, and "Concluído" with an action that leads to the right screen).
- **Celebration** (redone on 2026-10-15): a sheet in the guide pattern (`GuideSheet` + `GuidePage`), with a title and sentence at the top, the achievement's animated medal (`AchievementMedallion`) or the level's (`LevelMedallion`, number over the gradient), a "+XP" chip only when there is XP and "Continuar"; a success vibration and a short rain of coins and notes at the back of the sheet (`MoneyRainView`, `Canvas`, 60 pieces for 2.5 s: golden coins spinning on the vertical axis with the dollar sign only from the front, green notes swaying); no rain with "Reduce Motion".
- **Store:** the two plans at the top and the showcases (highlights of the month, icons, personalization, aids, content). A tap opens the item; "Ver loja" shows everything.

On the iPhone in landscape and on the iPad, the tab uses `AdaptiveList` like the others.

## Mechanics

### XP and levels

| Action | XP | Limit |
| --- | --- | --- |
| Log a transaction | 10 | 10 per day |
| First follow-up of the day (a log or "hoje não gastei") | 5 | 1 per day |
| Create a category's budget for the month | 30 | 1 per category and month |
| Close the month with a health score ≥ 895 (healthy level, within budget) | 200 | 1 per month |
| Close the month with a score of 1,000 | +100 | 1 per month |
| Complete a guide | 20 | 1 per guide |
| Complete a weekly mission | 25 | 3 per week |
| Complete a challenge | 75 to 300 | depends on the challenge |
| Unlock an achievement | 50 to 500 | depends on the achievement's tier |

- Deleting a transaction takes its XP away, because XP is recalculated from the data. This avoids creating and deleting to level up.
- **Levels:** going from level *n* to *n + 1* takes `50 × n × (n + 1)` accumulated XP (level 2 at 100, level 3 at 300). There are 50 levels, with titles every 5: Beginner, Organized, Planner, Strategist, Investor, Master, Legend (and variations up to 50).
- Leveling up shows a short celebration sheet and may unlock an item (for example, an avatar frame).

### Streak

- Counts consecutive days with follow-up: at least one transaction logged that day or a tap on "Hoje não gastei".
- **Freeze:** covers one day without follow-up and is used automatically. The person earns 1 per month by keeping the streak for 14 days and can buy more in the store.
- **Restore streak:** up to 48 h after losing it, by a purchase in the store. The engine keeps the last lost streak (`Streak.restorable`) and the section only offers the button while it is valid.
- **Challenge swaps:** the first challenge started in the month is free; each extra start in the same month spends one swap (`GameProgress.rerolls`). With no swap, the button shows a lock and opens the item in the store.
- Milestones of 7, 30, 100 and 365 days become achievements.

### Achievements

About 40, in groups and with bronze, silver and gold tiers:

- **First steps:** first transaction, category, budget, tag, split and backup (the import one was removed on 2026-10-15, when importing became Pro).
- **Consistency:** a streak of 7, 30, 100 and 365 days.
- **In the black:** a month at the healthy level (≥ 895); 3, 6 and 12 months in a row; a score of 1,000.
- **Volume:** 100, 500, 1,000 and 5,000 transactions.
- **Organization:** 5 tags in use; a budget for every category in the month; all guides completed.
- **Together:** 10 and 50 split expenses.
- **Cashly Pro** (2026-10-15): 1 month (bronze), 6 months (silver), 1 year and 2 years (gold) of accumulated Pro, free trial included and with gaps in between. Medal only, no XP (level cannot be bought), and outside the "next achievements". It is the only difference in the Journey between free and Pro.
- **Secret:** logging exactly 42.00 or 1,234.56; logging on 10-31 or on 01-01; logging at 4:44. They link to the roadmap's easter eggs.

Achievements do not give gift items: the idea of the "Gold" icon for a 365-day streak was dropped on 2026-10-15, when the Gold collection became exclusive to Cashly Pro.

### Challenges

The person chooses one active challenge at a time. There are 16 types in four themes, lasting a weekend, a week (seven days from today) or a month, with three difficulty levels and XP from 75 to 300. Everything comes from data the app already has and is recalculated on every read; nothing is stored besides the challenge code.

| Theme | Type (code) | Rule | Duration | Diff. | XP |
| --- | --- | --- | --- | --- | --- |
| Spend less | Spend-free weekend (`noSpendWeekend`) | No spending on Saturday and Sunday; started mid-week, it counts for the next weekend; on Sunday, only Sunday | Weekend | Easy | 75 |
| Spend less | Three quiet days (`quietDays`) | Three days followed with no spending at all; completes as soon as it reaches three | Week | Easy | 100 |
| Spend less | Week without… (`noSpendWeek`) | No spending in one category | Week | Medium | 100 |
| Spend less | Lighter weekend (`weekendLighter`) | Daily average on Saturday and Sunday lower than on weekdays (no spending on the weekend also counts) | Week | Medium | 150 |
| Limits | Below your average (`belowAverage`) | Spend up to the weekly average of the previous 28 days | Week | Medium | 150 |
| Limits | Cap (`cap`) | Up to an amount in one category in the month | Month | Medium | 150 |
| Limits | Less than last month (`lessThanLastMonth`) | Category below the previous month | Month | Medium | 150 |
| Limits | Cut the biggest expense (`cutBiggest`) | Last month's largest category with 20% less | Month | Hard | 250 |
| Habits | Seven days of logging (`trackWeek`) | Follow up every day | Week | Easy | 75 |
| Habits | Tagged week (`tagWeek`) | Every expense with a tag, at least three | Week | Easy | 100 |
| Habits | Same-day logging (`sameDay`) | Every day followed and no expense of the week logged after the day it happened | Week | Medium | 150 |
| Habits | Every day (`everyDay`) | Follow up every day until the end of the month | Month | Hard | 300 |
| Budgets | Plan every category (`planEveryCategory`) | At the end of the week, every category with spending in the month has a budget | Week | Easy | 75 |
| Budgets | Week within budget (`weeklyBudget`) | Spend up to 7/days-of-the-month of the total budgeted | Week | Medium | 125 |
| Budgets | Month in the black (`blueMonth`) | Finish at the healthy level (≥ 895) | Month | Hard | 200 |
| Budgets | All budgets in the black (`allBudgetsBlue`) | No budgeted category goes over its amount | Month | Hard | 250 |

- **Code.** The `challengeStarted` event stores `tipo|categoria|limite`. The five old types keep the same code and the same XP; unknown codes are ignored.
- **Evaluation.** `ChallengeRun` calculates the period (`Challenge.Kind.period`), the status (active with progress, completed, lost, abandoned) and the measure (`ChallengeMeasure`: value, target and unit). Limit challenges are lost as soon as they pass the target; count challenges (quiet days) complete on reaching the target; the rest are decided at the end of the period. It counts spending dated within the period up to the end of today (an expense entered for later today already counts), in the device's time zone; the midnight after the period is left out.
- **Locks.** `ChallengeHints` (in `GameProgress`) says what is missing for each type: category, weeks of history, spending last month, a budget in the month, a tag or "every category already has a budget". It also carries the monthly average per category (the basis for the cap suggestion, 90% rounded down), last month's spending per category, the weekly average and the weekly part of the budget.
- **Recent.** `GameProgress.recentChallenges` lists the last five completed or lost, from newest to oldest.

Extra themed challenges (Christmas in the black, Planned holidays, Back to school) come in store packs.

### Weekly missions

Three per week, drawn deterministically from the week and the profile (the same result on every device). Examples: log 5 transactions, review the budgets, use a tag, check the month's forecast, make a backup.

### Per profile

Cashly has several profiles per device. The Journey (XP, streak, achievements, challenges) belongs to each profile. Purchases belong to the Apple ID and apply to every profile on the device.

## Store

### Rules

- Items are in-app purchases with real money: **non-consumables** for what is permanent and **consumables** for game aids.
- What was bought belongs to the person forever and works with or without a subscription. Since 2026-10-15 the Journey is the same with or without Pro (see [subscription.md](subscription.md)), and purchased icons, colors and content remain usable.
- Family Sharing turned on for the non-consumables.
- A "Restaurar compras" button in the store and in Settings › Cashly Pro.
- **Where the store appears** (since 2026-10-15): the end of the Journey ("Ver a loja") and the bag in the Journey and Home bar; the "Loja" row at the top of Settings, also found by search (icons, colors, avatars); "Ver a loja" at the end of Appearance, App Icon and profile photos; the secondary "Ver a loja" button in the achievement sheet, opened only after it closes; and the "Da loja" card on Home with the item of the month (`ShopCatalog.spotlight`: the month's seasonal pack or, in other months, a permanent pack the person does not yet have), dismissible until the next month. Locked items keep opening the item's own sheet.
- Items with no content ready (frames and sounds) stay with `isAvailable = false` and out of the showcases until they exist; the products are already in App Store Connect and in `Cashly.storekit`.
- The prices below are in reais, already revised upward on 2026-10-12 (more than double the first proposal). The final values come from the App Store Connect price tiers.

### Catalog

**Plans**

| Item | Type | Product | Price |
| --- | --- | --- | --- |
| Cashly Pro Monthly | subscription | `cashly.pro.monthly` | R$ 14.90/month, 7 days free |
| Cashly Pro Yearly | subscription | `cashly.pro.yearly` | R$ 99.90/year, 7 days free |

**App icons.** Classic and Colors stay free.

| Item | Product | Price |
| --- | --- | --- |
| Fashion, Countries, Sports, 80s, Summer, Carnival, Festa Junina, Halloween, Christmas (one pack each) | `cashly.icons.<coleção>` | R$ 11.90 |
| All icons, including the ones that come later | `cashly.icons.all` | R$ 44.90 |

**Illustrated avatars** (ipaslogo.com; Cats, Dogs and Forest are free)

| Item | Product | Price |
| --- | --- | --- |
| Farm, Ocean, Birds, Jungle, Critters, Fantasy (one section of 20 to 24 each) | `cashly.avatars.<seção>` | R$ 9.90 |
| All avatars, including the sections that come later | `cashly.avatars.all` | R$ 34.90 |

**Personalization**

| Item | Product | Price |
| --- | --- | --- |
| Metallic accent colors (Gold, Silver, Bronze, Copper) | `cashly.accent.metallic` | R$ 11.90 |
| Neon accent colors | `cashly.accent.neon` | R$ 11.90 |
| Avatar frames (6) | `cashly.avatar.frames` | R$ 11.90 |
| Sounds and vibrations (cash register on save, coin on completion) | `cashly.sounds` | R$ 7.90 |

**Game aids** (consumables)

| Item | Product | Price |
| --- | --- | --- |
| 3 streak freezes | `cashly.freeze.3` | R$ 6.90 |
| 10 streak freezes | `cashly.freeze.10` | R$ 16.90 |
| Restore a lost streak (up to 48 h) | `cashly.streak.restore` | R$ 9.90 |
| 3 challenge swaps | `cashly.challenge.reroll` | R$ 4.90 |

**Financial content.** Enters the store as phase 12's content becomes ready; the first version of the store ships with icons, personalization and aids.

| Item | Product | Price |
| --- | --- | --- |
| Tracks: Emergency fund, Getting out of debt, 50/30/20, First investment | `cashly.trail.<tema>` | R$ 22.90 each |
| All tracks | `cashly.trails.all` | R$ 59.90 |
| Advanced calculators (retirement, SAC and Price financing, CET) | `cashly.calculators` | R$ 19.90 |
| Budget templates (student, family, couple, freelancer/MEI, travel): create ready-made categories and budgets | `cashly.templates` | R$ 11.90 |
| Themed challenge packs | `cashly.challenges.<tema>` | R$ 9.90 |

**Other ideas**

- **Tip for the developer:** "Pague um café", in three consumable amounts (`cashly.tip.small`, `.medium`, `.large`: R$ 9.90, R$ 19.90 and R$ 49.90). Simple, common on the App Store and with no effect in the app besides a thank-you.
- **Cofrinho, the mascot:** a piggy bank that evolves with the streak and level and wears accessories bought in the store. Bigger effort; left for after the first version.
- **Year in review ("Cashly Wrapped"):** a shareable yearly summary. Suggestion: include it in Pro, because it helps the yearly renewal.
- **Widget skins:** showcases for phase 9's widgets.
- **Double XP for a week:** left out on purpose, because it sells progress, which goes against principle 3.

## Build

### Layers

| Piece | Where | What it does |
| --- | --- | --- |
| `CashlyGame` | new target, depends on `CashlyDomain` and `CashlyAnalytics` | Pure engine: `GameSnapshot` (transactions, budgets, health per month, events), `GameEngine.progress(_:) -> GameProgress` with XP, level, streak, achievements, missions and challenges. Tested like `CashlyAnalytics`. |
| Domain | `CashlyDomain` | `GameEvent` (marked "não gastei", completed a guide, chose a challenge, used a freeze, purchase credited), `ShopItem`, `ShopCatalog`, `Entitlement` (trial, active, expired), `EntitlementProviding` and `PurchaseProviding`. |
| Data | `CashlyData` | Schema V4 with `GameEventEntity` synced by CloudKit, plus the repository and the source of the `GameSnapshot`. Resolves the "Durable business events" backlog item. |
| Store | `FeatureStore` target | `StoreModel` (`@Observable`): products, purchase, `Transaction.updates`, `currentEntitlements` (items and Pro), one-time credit of consumables by `transaction.id` and restore. Paywall with `SubscriptionStoreView` (`PaywallScreen`). |
| Journey | `FeatureJourney` target | `JourneyModel` and the screens: top, missions, challenges, achievements and store. |
| Locks | `FeatureCore` | `ProAccess` in the environment (`\.pro`): `canWrite` and `perform { }` in the write actions open the paywall without a subscription; editor routes are blocked in `MainScreen`. `ShopAccess` in the environment (`\.shop`) says what already belongs to the person and opens the item's sheet (`CashlyNavigation.shopItem`). Icons and metallic/neon colors (`PremiumColor`) show a lock and open the item in the store. |

### Tests

- **Engine:** XP, levels, streak with freeze, daily limits, achievements and challenges against fixed snapshots.
- **Store:** `StoreModel` with a fake `StoreClient` for purchase, restore, refund and one-time credit of consumables; `Cashly.storekit` has all the products for the simulator. `SKTestSession` only works in tests hosted by the app (see backlog).
- **Entitlement:** trial, active, expired and refunded with a fake provider.

### What stays with you (App Store Connect)

- Paid apps agreement, banking and tax details.
- Subscription group with the two plans and the 7-day trial.
- The products in the table above, with names and descriptions in the 10 languages, screenshots for review and Family Sharing on the non-consumables.

## Delivery order

| Step | Delivery |
| --- | --- |
| 8.1 | `CashlyGame` engine, durable events (schema V4) and tests — done |
| 8.2 | Journey tab: level, streak, "hoje não gastei", missions, challenges, achievements and celebrations — done |
| 8.3 | StoreKit: `StoreModel`, catalog, `Cashly.storekit`, purchases, restore and consumable credit — done |
| 8.4 | Store in the Journey and locked items in Settings (icons and colors) — done |
| 8.5 | Cashly Pro: `Entitlement`, paywall, free trial, read-only mode, Settings › Cashly Pro, offer at the end of onboarding — done |
| 8.6 | TipKit and documentation — done |
