# Architecture

Cashly is a personal finance app for iOS, macOS and visionOS 27, in Swift 6.2, SwiftUI, SwiftData and Observation. The app (`Cashly/Cashly`) only opens the database and hands the window to the `CashlyKit` package, where all the code lives.

The decisions that led to this shape are in [decisions.md](decisions.md); what is left to do is in [backlog.md](backlog.md).

## Layers

```mermaid
flowchart TD
    App[Cashly app: abre o banco] --> Shell[AppShell: janela, abas, rotas]
    Shell --> Features[Feature*: uma por tela ou editor]
    Features --> Core[FeatureCore: sessão, finanças, navegação, componentes comuns]
    Core --> Domain[CashlyDomain: entidades, valores, regras, protocolos]
    Core --> DS[CashlyDesignSystem: estilos, modifiers, layout]
    Core --> Resource[CashlyResource: prévias dos ícones, avatares e animações]
    App --> Data[CashlyData: SwiftData, repositórios, inteligência local]
    Data --> Domain
```

| Target | Responsibility | Depends on |
| --- | --- | --- |
| `CashlyDomain` | Entities (`Transaction`, `Budget`, `Category`…), values (`Money` in cents, `YearMonth`), pure rules (`BudgetUsage`, `BudgetHealth`, `TransactionAllocation`…), backup format (`CashlyBackup`), repository protocols | nothing |
| `CashlyData` | `CashlyDatabase`, `CashlyStore` (`@ModelActor`), frozen schemas V1 to V5 and current V6 (currency paid and transaction exchange rate; see [currency.md](currency.md)), per-aggregate repositories, backup (`CashlyDatabase.backup`), `CashlyChangeHub`; `CashlyLibrary` (the app's `RepositoryProvider`, which joins the main database and the one for shared profiles) and `SharingCoordinator` with the two `CKSyncEngine`s (see [social.md](social.md)) | Domain |
| `CashlyAnalyticsML` | Models that use Apple frameworks on top of the engine: `EmbeddingSpace` and `EmbeddingClassifier` (NaturalLanguage sentence embeddings) and `CategoryModels`, which picks the category classifier by accuracy on the person's data | Domain, Analytics |
| `CashlyAnalyticsAI` | Foundation Models on top of the engine: `NarrationFact`, `NarrationPrompt`, `NarrationCheck` (validation without numbers) and `SystemNarrator` (`SystemLanguageModel`, guided generation) | Domain, Analytics |
| `CashlyDesignSystem` | `Styles/` (`ShapeStyle` extensions, retro palette in `Color+Retro`, `Color(hex:)`, `\.appTint`), `Modifiers/` (`View` extensions, such as `.amountLine()`), `Layout/` (`AdaptiveList`, `AdaptiveStack`, `AdaptiveRow`, `SurfaceContainer`) | nothing |
| `CashlyExchange` | `ExchangeRateService` (actor): rates by date from `fawazahmed0/exchange-api` (jsDelivr and Cloudflare Pages) with Frankfurter as a fallback, disk cache (past dates forever, today's for one hour) and a list of ISO currencies; implements the domain's `ExchangeRateProviding` | Domain |
| `CashlyResource` | App icon previews, illustrated avatars and embedded Lottie animations | nothing |
| `FeatureCore` | Shared state (`SessionModel`, `FinanceModel`, `IntelligenceModel`, `EditorStatus`, `TransactionFilter`), navigation (`Route`, `AppSection`, `CashlyNavigation`, `\.open`, `\.close`), components used by more than one feature (such as `RetroColorPicker` and `ColorSection`, with the 26 named colors of `RetroColor`, `AppIcon`/`AppIconImage`, used by Ajustes and by the shop, and the profile picture: `ProfileAvatar`, `ProfileSymbol` and `ProfileIllustration`, and access to shop items: `PackAccess`, `PackAccessButton`), display texts, `ProAccess` and `ShopAccess` (environment), `CashlyTips` (TipKit setup and shared events; each feature declares its own `Tip`s), `IntentActions` and `CaptureActions` (logic of the App Intents and of the capture inbox), `CaptureNotifier` (notification per capture, actions and icon badge count) | Domain, Analytics, AnalyticsML, DesignSystem, Resource |
| `Feature*` | One area of the app: model, screens and sections | Domain, DesignSystem, FeatureCore |
| `FeatureSettings` | App settings (`SettingsModel`, `DataModel`, `AppInfo`), one per process and not per window; the About page reads the Jornada numbers through `CashlyGame` | Domain, Game, FeatureCore |
| `AppShell` | `CashlyWindow`, `MainScreen`, `SectionStack`, `RouteScreen`, route inspector (`routeInspector`), `CashlyServices` (database and profile without a window), App Intents and entities (`Intents/`, including `CaptureTransactionIntent` for the Wallet automation), Spotlight indexing, `NotificationResponder` (notification actions, including capture ones) and `DeepLinks` (`cashly://`, with `captures/<id>`) | all features |
| `CashlyMock` | In-memory `SampleData` and `SampleDatabase` | Domain, Data |
| `CashlyPreview` | Previews per feature on top of the `SampleDatabase` | AppShell, features, Mock |
| `CashlyAudit` | Automated diagnosis and validation (migration, integrity, volume) | Domain, Data, Mock |
| `CashlyWidgetUI` | Widget views (`CashlyWidgetView`, `WidgetSize`, `CashlyWidget`), used by the extension and by the Ajustes › Widgets previews | Domain, DesignSystem |
| `CashlyWidgets` (app) | WidgetKit extension: reads the `WidgetSnapshot` from the `cashly/` folder in the App Group `group.com.byescaleira` (`AppGroup` and `manifest.json` in the domain) and draws with `CashlyWidgetUI`; product `CashlyWidgetKit` | Domain, DesignSystem, WidgetUI |

Dependency rules:

- A feature never imports another. When two need the same piece, it goes to `FeatureCore`. The only exception is `FeatureStore`, which is a service (StoreKit) imported by `FeatureJourney` (shop) and `FeatureSettings` (Cashly Pro).
- Features do not know `CashlyData`: they talk to domain repositories through `Repositories`.
- Only `AppShell` knows all the features and assembles the screens.

## Features

| Target | Content |
| --- | --- |
| `FeatureDashboard` | `HomeScreen` with `DashboardModel` (period summary, score, available, biggest expenses) and `ReportsModel` (planned × spent, spending by tag, forecast and charts) |
| `FeatureMCP` | `MCPModel` (local MCP server on the Mac, token, pending check) and `MCPSettingsSection` |
| `FeatureGuides` | `GuideScreen`: tutorials (`Guide`) and spreadsheet import (`SpreadsheetImportModel`) |
| `FeatureOnboarding` | `OnboardingModel` and `OnboardingScreen`: first launch, profile and suggested categories |
| `FeatureJourney` | `JourneyModel` and `JourneyScreen`: level, streak, missions, challenge, achievements and the shop (`ShopScreen`, `ShopItemScreen`), on top of the `CashlyGame` engine and the `StoreModel` |
| `FeatureStore` | `StoreModel` (StoreKit 2): products from the `ShopItem` catalog, purchase, restore, owned items, the Cashly Pro `Entitlement` and one-time credit of consumables as `GameEvent`; `PaywallScreen` with `SubscriptionStoreView` |
| `FeatureTransactions` | Paginated list with selection (`TransactionListModel`) and editor (`TransactionEditorModel`), including "Paga em" another currency with the rate of the date (Cashly Pro) |
| `FeatureConverter` | `ConverterModel` and `ConverterScreen`: quick converter with the most recent rate, opened from the Início toolbar (route `.converter`) |
| `FeatureCategories` | Category list, detail and editor |
| `FeatureBudgets` | Budget editor and conflict resolution |
| `FeatureTags` | Tag editor |
| `FeatureUsers` | User editor, including creating a shared profile |
| `FeatureSharing` | Shared profile screen (people, invite, iCloud, leave) and the invite, join and confirmation sheets, on top of `SharingModel` from `FeatureCore` |
| `FeatureSettings` | Appearance and icon, currency, notifications, iCloud (state and last sync), data (backup, CSV spreadsheet, automatic backup, import, erase all), help, about and what's new |

## State and data flow

- **App.** `CashlyApp` creates one `SettingsModel` for the whole process and injects it with `.cashlySettings(_:)`, which also applies the theme in every window. The iCloud preference is read before the database opens and only takes effect on the next launch. When the database opens, the app hands the `SettingsModel` a `DataModel` with the `BackupRepository`, which is not tied to a user: backup and "erase all" apply to the whole database.
- **Window.** `CashlyWindow` creates, per window, `SessionModel` (selected user, filter, the user's repositories), `FinanceModel` (period summary), `TransactionListModel`, `IntelligenceModel` and `CashlyNavigation`, and injects them into the environment. Two windows can have different users.
- **Scope.** `SessionModel.repositories` hands out repositories tied to the window's user; the store refuses reads and writes of another owner.
- **Reminders.** `NotificationsModel` (in `FeatureCore`, because `AppShell` schedules and Ajustes shows) talks to the system through `NotificationScheduling`. `MainScreen` reschedules the window user's due dates whenever the session reloads; `PaymentSchedule` (domain) picks the 50 nearest pending installments, at 9 a.m. of the day. At every data revision `MainScreen` also calls `reviewCaptures`, which registers again the capture notification categories with the profile's categories and updates the icon badge with the pending captures.
- **Shared profiles.** The app receives a `CashlyLibrary`, not a database: personal profiles go to the main database (SwiftData + private CloudKit) and shared ones to a second local database synced by `CKSyncEngine` (zones `profile.<id>` with `CKShare`). `User.isShared` marks the shared ones in the directory. Details in [social.md](social.md).
- **Changes.** `CashlyChangeHub` notifies the session when the database changes (including through CloudKit), and the session reloads whatever is on screen.
- **Editors.** Each edit route gets a new model through `ModelHost`, with `EditorStatus` to load, save and delete with protection against late responses. `.editorLifecycle` takes care of loading, closing on save and showing errors.
- **Money.** Values are `Money` in whole cents; `Double` only exists at the edge of the interface. The currency displayed and stored in new records comes from `CurrencySetting.shared`, observable and thread-safe; formatting (`.appCurrency`, `Money.formatted`) reads from it, so the screens update when it changes.
- **Currencies.** Each record keeps the currency it was stored in. When the app currency changes, `SettingsModel` keeps a `CurrencyCorrection` with the rates of that moment, and `CashlyStore` shows records in other currencies converted (`CurrencyEstimate`), without ever storing the converted value: `Transaction.stored` and `Budget.stored` return the original on write. The rate comes from the environment (`\.exchangeRates`), injected by `AppShell`. Details in [currency.md](currency.md).

## Navigation

- `TabView` in `sidebarAdaptable` with one `NavigationStack` per tab (`SectionStack`): Início, Transações, Planejamento, Ajustes and Jornada (prominent role, in a separate bubble at the end of the bar; it disappears when the person hides Jornada in Ajustes or the `journey` flag is off). The app opens on Início.
- Screens request navigation through `@Environment(\.open)` with a `Route`; `AppShell` decides how to present by the width of the whole window (`CashlyNavigation.fit(width:)`): if it fits the central column plus the inspector at the ideal width (`.readableColumn` + `.inspectorIdeal`, 960 pt), the route opens beside it in an `.inspector` (iPhone, iPad and Mac; `sheet` on visionOS); below that, by push on the tab's stack. An open inspector stays where it is when the window changes size; at compact width SwiftUI shows it as a sheet.
- `@Environment(\.close)` closes the route in the right context (inspector, inspector stack or tab stack).
- Ajustes is a tab on every platform; on the Mac it also opens in the system Settings window (`Settings` scene, ⌘,). The avatar menu only switches, edits and adds users.
- Alternate icons are `.icon` folders in `Cashly/Cashly` (`CashlyIcon` + the `case` name with a capital initial, such as `CashlyIconCandyCane`), included by `ASSETCATALOG_COMPILER_INCLUDE_ALL_APPICON_ASSETS`. There are 10 collections with exactly 4 icons each (Cores, Moda, Países, Esportes, Anos 80, Verão, Carnaval, Festa Junina, Halloween, Natal), a rule covered by `AppIconTests`. For a new one, create the folder, add the `case` to `AppIcon` (`FeatureCore/Icons`) and run `scripts/icons.sh` to export the preview.
- The help and about links come from the `CashlyAppStoreID`, `CashlySupportEmail`, `CashlyHelpURL`, `CashlyPrivacyURL`, `CashlyTermsURL` and `CashlyWebsiteURL` keys of `Info.plist`; the row disappears while the key is empty.

## Views

- Every model arrives through `@Environment(Tipo.self)`. To edit, `@Bindable var model = model` inside the `body`. Views do not receive a model through `init` nor keep a model in `@State`.
- Data, calculations and actions live in the model. The view only reads state and calls methods.
- The screen only assembles sections; each section is its own `struct` in the same target.
- Native look: the system `List`/`Form`, Liquid Glass only on controls, `Color.primary`/`Color.secondary` for text (in a list header, hierarchical `.primary` turns gray).
- **Large text.** Every screen must work from the default size to the accessibility sizes:
  - short pairs side by side (value and percentage, title and picker) use `AdaptiveStack`, a `ViewThatFits` that stacks when the line does not fit;
  - list rows with free text (transaction, category, participant) use `AdaptiveRow`, which stacks at accessibility sizes;
  - money values use `.amountLine()`: one line, shrinking the font instead of breaking the number;
  - pickers use the native `Picker`, which already adjusts; charts have their height in `@ScaledMetric`.
- Dashboard screens, the History and the Search use `AdaptiveList`: with width for one column it is the native `List` (with optional selection); with more, the same `Section`s are spread over columns of at least 320 pt. Forms use `readableWidth()`, a central column of up to 560 pt. No screen stretches.
- **Languages:** English is the development language. There are translations for Portuguese (Brazil), Spanish, German, French, Italian, Japanese, Korean, Simplified Chinese and Russian, in a single catalog (`Cashly/Cashly/Localizable.xcstrings`, plus `InfoPlist.xcstrings`). The features have no catalog of their own.
  - **Screens:** use English keys (`Text("Save")`), resolved by the environment's `\.locale`.
  - **Models and domain:** use `String(appLocalized:)`, which reads the language chosen in `LanguageSetting`.
  - **Formatting:** values formatted as `String` use `.locale(.app)`.
  - **Counts:** use a single key with plural variations in the catalog, never `count == 1 ? … : …`.
  - **Language switch:** Ajustes › Idioma changes right away (`MainScreen` recreates the tabs by `locale`) and writes `AppleLanguages` for the system texts on the next launch.
  - **Sync:** `scripts/strings.sh` syncs the catalog with the strings extracted from all modules.

## Recipe: adding a feature

Example: "Metas".

1. **Domain:** `Entities/Goal.swift`, `Repositories/GoalRepository.swift` and, if there is a calculation, `Rules/GoalProgress.swift` with a test.
2. **Data:** `@Model GoalEntity` in a new versioned schema, mapping in `CashlyStore`, `SwiftDataGoalRepository` and the repository in `Repositories`.
3. **Feature:** target `FeatureGoals` with `GoalDraft`, `GoalEditorModel` (`EditorStatus`, `canSave`, `canRemove`, `load`, `save`, `remove`), a short `GoalEditorScreen` (sections, `EditorActions`, `.editorLifecycle`); the new texts, in English, go into the single catalog with the translations.
4. **Routes:** a `case` in `Route` and the mapping in `AppShell/RouteScreen` with `ModelHost`; if it is a tab, a `case` in `AppSection`.
5. **Tests:** rule in `CashlyDomainTests`, repository in `CashlyDataTests` and model in the `FeatureGoalsTests` target, on `CashlyDatabase.open(inMemory: true)`. Add the target to the `CashlyKitTests` scheme.
6. **Preview:** one file in `CashlyPreview`.

## Code rules

- No comments in Swift, headers included; the only exception is `// swift-tools-version`. The lint blocks it.
- The simplest thing that works: no early abstraction and no protocol for a type with a single implementation outside a module boundary.
- One main type per file, named after the file; files up to 400 lines, type bodies up to 250, functions up to 7 parameters.
- No public extensions on standard library types.

## Tools

| Script | What it does |
| --- | --- |
| `scripts/format.sh` | Formats with Xcode's `swift-format` (`--check` only verifies) |
| `scripts/lint.sh` | Checks formatting and runs SwiftLint 0.65.1 in strict mode, installed in `.tools` with a checksum |
| `scripts/build.sh Debug\|Release` | Builds the app for iOS, macOS and visionOS |
| `scripts/test.sh` | Runs the shared `CashlyKitTests` scheme on the iPhone 17 simulator with iOS 27 |
| `scripts/audit.sh` | Builds `CashlyAudit` and runs `check`: migration of a V1 database, preview seed and a benchmark of 1,000 records with 27 checks |
| `scripts/strings.sh` | Syncs the single catalog with the strings extracted by the compiler in all modules |

Tests run only on the simulator: `FeatureCore` uses SwiftUI 27 APIs that the host's macOS may not have. `CashlyAudit` does not depend on SwiftUI and runs on the Mac.

SwiftLint uses only safety and size rules and the custom `no_comments` rule; formatting stays with `swift-format`. To update SwiftLint, change version and checksum together in `scripts/install-swiftlint.sh`.

## Continuous integration

CI is Xcode Cloud. The workflows (triggers, actions and destinations) live in App Store Connect; the repository keeps only:

- `ci_scripts/ci_pre_xcodebuild.sh`: in the `build-for-testing` step of a test action, runs `scripts/lint.sh` and `scripts/audit.sh` before the build.
- `Cashly.xcworkspace/xcshareddata/xcschemes/CashlyKitTests.xcscheme`: the scheme the test action uses.
- `Cashly/Cashly.xcodeproj/xcshareddata/xcschemes/CashlyUITests.xcscheme`: the interface tests of the `CashlyUITests` target (folder `Cashly/CashlyUITests`), which open the app, go through onboarding and the paywall, open a route, rotate the iPad and attach the full screen and the column measurements to the result.
- `Cashly/Cashly.xcodeproj/xcshareddata/xcschemes/CashlyStoreTests.xcscheme` and `Cashly/StoreKit.xctestplan`: the purchase tests of the `CashlyStoreTests` target (folder `Cashly/CashlyStoreTests`), hosted in the app and running on `SKTestSession` with `Cashly.storekit` (see [validation.md](validation.md#purchases-storekit)).

Recommended workflow: a **Test** action with the `CashlyKitTests` scheme on the iPhone 17 (iOS 27) and a **Build** action of the `Production` scheme for iOS, macOS and visionOS, triggered on pull requests and on the main branch. For the layout on large screens, a second **Test** action with the `CashlyUITests` scheme on the destinations the working Mac does not run: iPad Pro 11" and 13", the foldable iPhone, the Mac and the Apple Vision Pro. The captures are in the result attachments of each destination.
