# Backlog

What is left, by priority. Finished items leave this file; the reason for decisions stays in [decisions.md](decisions.md).

## Before distributing

- **[P1] Submission build through Xcode Cloud (done by the user),** with the final Xcode 27: the local Xcode is 27.0 beta 6, and the App Store rejects builds made with a beta. Xcode Cloud only sees what is on GitHub.
- **[P1] App Store Connect, what is left.** Done on 2026-10-17: version 1.0 texts (promotional, description, keywords, support and marketing URLs) in the 10 languages, name and subtitle per language, Finance and Productivity categories, 4+ rating, privacy URL, "Data Not Collected" answers saved, review notes and manual release. Missing: (1) **review contact** (name, e-mail and phone; without them "Sign-in required" does not uncheck); (2) **Publish** of the privacy answers, which requires the user's declaration; (3) screenshots, header image and App Preview (in production); (4) **texts of the 27 in-app purchases in the other 8 languages**, which today only have en-US and pt-BR: the catalog texts go over App Store Connect's 45-character limit and need short versions; without them Apple shows English; (5) review screenshot of each purchase and "Add for Review" together with the build; Molduras (`cashly.avatar.frames`) and Sons (`cashly.sounds`) do not ship; (6) the tvOS version appears created in the app and must not be submitted; (7) trader status under the DSA (EU), the user's decision.
- **Store names:** the name "Cashly" with ":" and a benefit was taken in several languages; the accepted ones are in `docs/app-store/metadata.json` (en "Cashly: Expenses & Budget", pt-BR "Cashly: Gastos do Mês"). App Store Connect error warnings arrive one save late; check by reloading the page.

- **[P1] Publish the schema to production CloudKit.** On 2026-10-17 production was empty (nothing published since V1) and development had no `CaptureEntity`, no `MerchantMemoryEntity` and none of the V6 fields. The development schema was completed by running the Debug build on the iPhone with `-CashlyInitializeCloudSchema` (`initializeCloudKitSchema()` on a temporary database). What is left is for the user to click Deploy Schema Changes in the CloudKit Console (14 types, creations only); publishing is irreversible and stayed with him. The `FeatureFlag` type was created and published on 2026-10-18; remote flags are now edited through the admin (`docs/admin.md`).
- **[P1] Test currencies on a physical iPhone** (stage e of [currency.md](currency.md)): installing migrates the device's database to V6, and branches that are still on V5 can no longer open that database. By the user's decision on 2026-10-15, the test is left for after the merge.

- **[P1] Validate CloudKit on two signed devices:** offline and reconnection, references that arrive at different times, concurrent conflicts, deletions and user switching. This can only be done with two devices (it stays with the user); the automatic side is covered: `scripts/audit.sh`, the `ScenarioTests` and, since 2026-10-12, conflict resolution uses a monotonic stamp (`max(agora, último visto + 1)`), so a choice made after seeing the previous one wins even with a clock running behind.

- **[P2] Mac and Apple Vision Pro in 1.x.** Real captures of the native app (macOS 27 and a visionOS simulator or device; `python3 docs/app-store/media/source/compose.py mac vision`), visual review of those platforms and submission of the macOS and visionOS versions that already exist in App Store Connect. At launch, relink nothing: the native versions replace the iPad one.

## Performance and data

- **[P3] Postponing a bill in another currency.** `IntentActions.postpone` changes the date and keeps the rate of the original date. Fetch the rate for the new date or warn.
- **[P3] Estimated budget without "≈" on the row.** Metas shows the estimate warning in the month footer, but budget rows do not mark which value was converted.

- **[P2] Aggregation proportional to volume.** List and detail are paginated and indexed, but the period summary and the engine snapshot read everything, on the same actor as the writes. Earlier measurement: 50 thousand transactions in the same month took 12.1 s in the summary. If that volume is a requirement, create rebuildable monthly projections and a persisted revision.
- **[P2] Accrual depends on the device time zone.** Separate instant, civil date, accrual, due date and payment; persist the chosen accrual.
- **[P2] Overlapping responsibilities.** `Participant` points to `User`, which is also a financial profile; there is no payer, due date or partial settlement. Proposal: `FinancialProfile`, `Counterparty`, `ExpenseAllocation`, `Obligation`, `Settlement`.
- **[P2] Source of truth per association.** Transaction and participant keep references in both directions, and values coexist in four fields. Separate canonical data, migration legacy and projections.
- **[P2] The Dados e Backup summary reads the whole database.** `DataModel.refreshInventory()` uses `backup.export()` to count records, period and size on every visit to the page. On 2026-10-15 this, together with the reload on every database change (iCloud sync), made the page flicker and freeze on the iPhone; the reload now happens only on open and on profile switch. Replace with counts in the repository and estimate the size.
- **[P3] Backup file date in UTC.** `BackupFolder.name(on:)` uses `.iso8601`, which formats in GMT; at night in Brazil the copy gets the next day in its name. The page's relative dates use the same GMT calendar so they do not diverge from the name.
- **[P2] Duplicate refresh after saving.** `.editorLifecycle` reloads the session and `CashlyChangeHub` also notifies; centralize the refresh.

## Intelligence and integrations

- **[P2] Services outside the window.** App Intents run without a screen; the bootstrap needs a shared composition root, with profile and account as explicit parameters.
- **[P3] StoreKit tests hosted by the app.** `SKTestSession` fails in the package tests (`xctest` is not an installed app; `storekitd` answers `SKServiceErrorDomain 2`). To really exercise `Cashly.storekit` (purchase, refund, expiry), create a test target in `Cashly.xcodeproj` with the app as host.
- **[P3] Streak during the Pro pause.** Without a subscription Jornada pauses, but the engine keeps counting days without records as lost; for a real "nothing is lost", the `GameSnapshot` must receive the periods without a subscription and treat them as covered.
- **[P3] Jornada in the backup.** Jornada events (`GameEventEntity`) sync through iCloud but are not in the backup file; erasing everything and restoring resets followed days and challenges. XP from transactions, budgets and months comes back, because it is recalculated from the data.
- **[P2] Turn on the intelligence.** The `intelligence` flag hides the budget value suggestion and the category suggestion in the editor. They are already calculated from the history, without training. Before turning it on by default: an explanation on the first suggestion and the measurement below; since I4, sentence embeddings compete with Naive Bayes on accuracy on the person's own data ([analytics.md](analytics.md)).
- **[P3] Month forecast with new installments.** `MonthPace` uses `max(agendado, típico)`: a new installment near the end of the month hides the variable spending still to come. Replace with `parcelas agendadas + max(avulsas agendadas, típico sem parcelas)`; the chance of going over the plan follows, because it revolves around it.
- **[P2] Check the Resumo do Cashly on screen.** In the final round of captures: whether the system model writes a text that passes validation with sample data (pt-BR and en), the section's entrance with and without Reduce Motion, on the iPhone and the iPad. An "Ocultar" on the Resumo stays as the user's decision.
- **[P3] Weekly summary by notification.** The Resumo do Cashly text is generated with the app open; a weekly notification would need to generate in the background (`BGAppRefreshTask` does not guarantee the time) or fall back to a ready-made template text. Decide with the user which of the two.
- **[P3] Boosted trees in the forecast.** `MLBoostedTreeRegressor` (Create ML) was left out of I4: with one person's history, the statistical models win the backtest. It enters the `Forecaster` as a candidate when there are enough months to measure.
- **[P3] Quality of suggestions.** Measure accuracy per user and category before showing confidence or automating choices.

## Product

- **[P3] Pro showcase on Início with 13 arguments.** Each Início analysis has one argument; for someone who does not subscribe, the list got long. Decide with the user whether to keep one argument per question (how is the month, where it goes, where to save, what is coming).
- **[P3] Recurring charge price increase.** Above 15% the charge opens a new band and only reappears after three months at the new price; detect the continuation by description and warn about the increase. Tolerate one extra purchase in the same band (accepting the band when removing a single purchase makes the intervals regular).
- **At each version,** add a `Release` to `Release.all` (the Novidades screen highlights the installed version and lists the previous ones) and update `docs/app-store/metadata.json` (what's new in the 10 languages).
- **Integrations, subscription and new features.** Planned by phase in [roadmap.md](roadmap.md). Before App Intents and widgets, solve "Services outside the window" above. An MCP server for Claude Code remains a future idea.
- **[P3] Accessibility and restoration.** Dynamic Type checked on the iPhone up to accessibility size AX3; VoiceOver is missing, mainly charts and icon pickers. Small routes allow deep links and restoration.
- **[P3] Month picker beyond the budget.** The new `MonthPicker` is only used in the budget editor; evaluate the period filter (`FilterMenu`) and the month choice on the Metas screens with the same component.
- **[P2] Large screens and multiplatform.** Routes open in an `.inspector` when the window fits column and inspector (see decisions.md, 2026-10-15); the look was approved and the rule is already in apple-sdd (adaptive-layout.md §7.2). Checked on the 13" iPad simulator (portrait, landscape and rotating with the inspector open, through `CashlyUITests`) and on the 11" in portrait. What is left is running `CashlyUITests` on Xcode Cloud on the destinations the working Mac does not run (11" iPad in landscape, foldable iPhone, Mac and Apple Vision Pro: the Mac app needs macOS 27 and there is no visionOS runtime here) and checking Split View and Stage Manager, which the test does not cover.
- **Retry actions** in the editors when the initial load fails (today you have to close and reopen).

## Widgets

- **[P2] Publish the widget without the rest.** Changing the choice restarts the whole `.task(id: extrasKey)` of `MainScreen` (notifications, Spotlight, captures and models); separate the snapshot publishing.
- **[P3] One budget per copy.** Today the choice is global. With `AppIntentConfiguration` and options read from the snapshot, each copy could follow a category, with "the app's choice" as the default.
- **[P3] Discreet mode in the widgets.** The widgets show values even with discreet mode on.
- **[P3] Two windows, one snapshot.** With different profiles in two windows (iPad, Mac), the last publish wins.

## Visual verification pending

- General Ajustes (root, Idioma, Moeda, Notificações, Privacidade and Jornada): only builds checked; still to see on the iPhone, on the iPad in columns, on the Mac (no search, `Form`) and on visionOS. Switching the language recreates the tabs (`.id(locale)` in `MainScreen`), which should return to the Ajustes root: check on the device and, if it returns, keep the Idioma page open on the switch. The Mac Ajustes window does not receive session, finances or shop: the header shows only "Cashly" and the sync.
- Ajustes › Widgets on the Mac (grouped `Form`, no Lock Screen or Controls) and on visionOS: only builds checked.
- Ajustes › Aparência on the Mac (grouped `Form`, no icons) and on visionOS: only builds checked; the theme thumbnails have not been seen outside the iPhone and the iPad. An icon switch that fails shows the alert through the Aparência page, even with the gallery open on top.
- iPhone in landscape and app on the Mac: only builds checked.
- A very large value field (13 digits) cuts off the "R$" at the edge.
- 11" iPad in portrait: the tab bar has a width limited by the system; with Ajustes, Buscar stays behind the scroll arrow.
- Side sheet in landscape: checked with the forced position; a real iPad still has to be rotated.
- Ajustes › Sobre: hero, numbers and share only checked in build; still to see on the iPhone (including accessibility sizes, with the boxes in one column), on the iPad in columns and on the Mac.
- History: the top total has no type filter (expense or income); if the filter gains a type, the section already switches to "Recebido" when there are only incomes.

- Ajustes › iCloud, Dados e Backup (with the import guide and the erase-all one), Novidades and Desenvolvedor: only builds checked; still to see on the iPhone, on the iPad, on the Mac (grouped `Form`) and on visionOS, including the red of the "Apagar todos os dados" button in the second step and the file picker opened from inside the erase sheet.

## Code quality

- `SettingsModel.cloudFooter` and `lastSyncText` ended up used only by the tests after the iCloud page moved to `SettingsModel+Cloud`; remove them together with the tests when nobody else is touching `SettingsModel.swift`.

- Large functions in the data and domain layers (`CashlyStore+Normalization`, `TransactionAllocation`): evaluate SwiftLint's `function_body_length` and `cyclomatic_complexity` rules when those areas are touched, with tests covering them first.

## Social (shared profile)

Phase 1 delivered on 2026-10-18 (see [social.md](social.md)). Next phases and known limits:

- **[P1] Phase 2, together day to day:** "who posted" on each transaction, the shared profile's Jornada (sync `GameEvent` with deduplication of one-time credits and without carrying Pro months from one person to another), a notice when another person records something.
- **[P1] Validation with two iCloud accounts, what is left:** accept, owner's data to the guest, guest edit up to the server and leaving were verified on 2026-10-19. Still missing: offline and reconnection, simultaneous edit conflict, removing a person, stopping sharing and deleting for everyone, preferably on two physical devices (with push).
- **[P1] Fetch without push:** without push `CKSyncEngine` does not ask the database which zones changed. Plan B: on open and on pull to refresh, read the known zones directly (`recordZoneChanges` with the token kept per zone) and hand them to the engine.
- **[P2] Phase 3:** turn a personal profile into a shared one (copy to the zone and delete from the main database record by record).
- **[P2] New fields in records:** a device with an old version does not resend what it receives, but if it edits the row, it sends without the fields it does not know. Preserve the unknown keys of the server payload before phase 2 changes the format.
- **[P2] Comparison performance:** each local write re-encodes and computes the SHA-256 of all rows of the shared profiles, and the state (with each record's system fields) is rewritten whole. Limit to the changed profile (`CashlyChangeHub` drops the `userID`) and keep the state per zone.
- **[P2] Participants of the split between people:** hidden today in a shared profile; they come back in phase 2 with "who posted".
- **[P3] Backup and "erase all"** of the shared profiles.
- **[P3] Design C1 (charging with Pix)** and, if it makes sense, design B (progress card for friends).

