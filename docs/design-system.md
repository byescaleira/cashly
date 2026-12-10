# Design system

`CashlyDesignSystem` is the only place with visual values: spacing, radii, opacities, sizes, typography, colors and components with no business rules. Features use only the tokens. A loose number for spacing, radius, opacity or font size outside the design system is a lint error (`design_token_*` in `.swiftlint.yml`).

The package does not depend on any other module of the app. Components that need app data or formatting (currency, category) live in `FeatureCore` and assemble the design system ones. For example, `FigureHeader(title:amount:)` and `FigureBlock(caption:amount:)` are `FeatureCore` shortcuts that format the value as currency.

## Tokens

### Spacing (`CGFloat`)

| Token | Value | Typical use |
| --- | --- | --- |
| `.spaceHairline` | 2 | Text and caption stuck together |
| `.space2XS` | 4 | Lines of text in the same block, vertical chip padding |
| `.spaceXS` | 6 | Small icon and text |
| `.spaceS` | 8 | Items of the same group |
| `.spaceM` | 12 | Icon and content of a row, blocks of a card |
| `.spaceL` | 16 | Card padding, blocks of a page |
| `.spaceInset` | 20 | List margin and indent of grouped rows |
| `.spaceXL` | 24 | Between sections and between guide pages |
| `.space2XL` | 32 | Highlight breathing room |

### Radius (`CGFloat`)

| Token | Value | Use |
| --- | --- | --- |
| `.radiusS` | 8 | Chips and tags |
| `.radiusM` | 16 | Blocks and inner cards |
| `.radiusL` | 22 | Example and highlight cards |
| `.radiusGroup` | 26 | Groups of adaptive lists |

### Opacity (`Double`)

| Token | Value | Use |
| --- | --- | --- |
| `.opacityFill` | 0.12 | Neutral backgrounds and tinted blocks |
| `.opacityTint` | 0.2 | Chip and badge background in the content color |
| `.opacitySoft` | 0.35 | Secondary parts of bars and charts |
| `.opacityStrong` | 0.8 | Almost opaque elements over color |
| `.opacityHidden` | 0.02 | Invisible fields that still receive focus |

### Size (`CGFloat`)

| Token | Value | Use |
| --- | --- | --- |
| `.badgeS` | 28 | Symbol badge in small blocks |
| `.badgeM` | 36 | Badge in compact rows and examples |
| `.badgeL` | 44 | Badge in list rows (minimum touch target) |
| `.avatarHero` | 104 | Profile photo in the Settings header |
| `.medallion` | 112 | Animated medallion of the achievement sheet |
| `.barHeight` | 10 | Progress and segmented bars |
| `.rowHeight` | 44 | Minimum row height |
| `.readableColumn` | 560 | Central column of forms and pages (`readableWidth()`) |
| `.inspectorMin` | 320 | Minimum width of the route inspector |
| `.inspectorIdeal` | 400 | Width the inspector opens with; added to the central column, it is the window width from which routes open alongside (960 pt) |
| `.inspectorMax` | 480 | Maximum width of the inspector |

### Typography (`Font`)

The system text styles (`.headline`, `.subheadline`, `.footnote`…) are still used directly, with Dynamic Type. The tokens cover the repeated combinations:

| Token | Definition | Use |
| --- | --- | --- |
| `.amountHero` | `largeTitle` black | Main value of a section |
| `.amountTitle` | `title` bold | Highlight value inside a card |
| `.amountRow` | `title3` bold | Value in blocks and strong rows |
| `.amountInput` | 40 pt black | Value field of the editors |
| `.chipLabel` | `caption` bold | Chip text |
| `.rowTitle` | `body` semibold | Name in a list row |
| `.buttonLabel` | `body` semibold | Button and menu label |
| `.titleLarge` | `title` bold | Page title of the guides |
| `.titleMedium` | `title2` bold | Title of an empty state and of a block |

`sectionTitle()` defines the section title.

### Icons (`IconSize`)

Symbols with a fixed size use `.font(.icon(_:weight:))`, never `.system(size:)`:

| Case | Value | Use |
| --- | --- | --- |
| `.xs` | 10 | Indicator inside another symbol |
| `.s` | 18 | Row icon |
| `.m` | 20 | Choice icon (categories, avatar) |
| `.l` | 30 | Highlight icon in a row |
| `.xl` | 50 | Editor icon |
| `.hero` | 130 | Background icon of the tag editor |

### Colors

- **Retro palette:** `.retroMustard`, `.retroOrange`, `.retroRust`, `.retroOlive`, `.retroTeal`, `.retroDenim`, `.retroPlum`, `.retroBrown`, each with a light and a dark version.
- **Semantic:** `.positive`, `.negative`, `.warning`, `.info`, `.disabled`, `.subtleFill`, `.rowFill`.
- **Color pair:** the accent color (`appTint`) and `.companion` (denim) alternate in icon lists and in two-series charts.
- **Surfaces:** `.groupedBackground`, `.groupedRow`, `.sheetBackground`, `.sheetCard`.
- **App accent:** `@Environment(\.appTint)` and `.appTint(_:)`.

## Components

| Component | What it is |
| --- | --- |
| `Chip(_:color:shape:font:)` | Text in the color with a `.opacityTint` background; `.tag` (radius 8) or `.capsule` |
| `SymbolBadge(_:color:size:style:)` | Symbol in a circle, `.tinted` or `.filled` |
| `Avatar(_:color:size:)` | Profile photo in a circle of any size (28 to 112 pt): white monogram or symbol over the color's gradient, or an image (illustrated avatar) cropped to the circle. Features use `ProfileAvatar` from `FeatureCore`, which picks the content from the `ProfilePhoto` and sets the accessibility label |
| `tintedCard(_:radius:)` | `.opacityFill` background in the color, for blocks |
| `IconRow(_:detail:symbol:color:value:titleColor:)` | Settings and actions row: unfilled symbol in a tinted square, title, detail and value |
| `FigureHeader(title:value:numeric:color:detail:)` | Section header with the big number outside the group |
| `FigureBlock(caption:value:numeric:color:detail:)` | Big number with a caption inside a card |
| `FigureValue(_:numeric:color:)` | Only the number, with an animated change |
| `SegmentedBar(count:value:color:)` | Bar in equal segments; `value` goes from 0 to `count` and fills the segments in order (Dashboard score, Journey titles) |
| `GuideExample` | Card of the filled examples (guides and empty states) |
| `ExampleRow`, `ExampleBar`, `ExampleHeadline` | Pieces of the empty-state examples |
| `surface(tint:in:interactive:)` | Regular glass (Liquid Glass) |
| `clearSurface(in:)` | Clear glass, for elements over content |
| `contentSurface(tint:in:)` | Neutral background without glass |
| `prominentButton()` | Compact glass button: toolbar and icons |
| `primaryButton()` | Main screen button: glass, `controlSize(.large)`, flexible width, rounded bold `headline`. It is the only style for the main action (guides, paywall, empty states, lock, celebrations) |
| `amountLine()` | Value on one line, shrinking down to half |
| `AdaptiveList`, `AdaptiveStack`, `AdaptiveRow` | Layout that becomes columns on iPad and on iPhone in landscape |
| `readableWidth(_:)` | Central column of up to `.readableColumn` (560 pt) for forms |
| `SelectionMark(isSelected:)` | Selection marker in the columns |
| `FlowLayout` | Items that wrap lines (chips, capsules) |
| `DisclosureLink`, `SurfaceContainer`, `FixedToolbarSpacer` | Navigation and bar |
| `CurrencyPickerScreen` (`FeatureCore`) | Currency list with search, a suggested section and a padlock on blocked currencies; closes on choosing. Used by "Paga em" and by the converter |
| `CurrencySymbolBadge(symbol:size:)` (`FeatureCore`) | Currency symbol in a square tinted by the `appTint` |
| `ExchangeNotice`, `EstimatesNotice` (`FeatureCore`) | Notice that conversions are estimates; the second only appears when the period has converted values (`FinanceModel.hasEstimates`) |

## Rules

- New visual values come in first as a token; the feature uses the token.
- A component used in more than one feature and with no business rule goes to the design system.
- Toolbar always with symbols without `.fill`.
- Empty states show filled examples of the feature. Guides show a Lottie animation with no background (`GuideAnimationView` in `FeatureCore`), tinted with the retro palette and the accent color.

- **`GuideAction(_:sharing:preview:)`** (2026-10-18): a variant of the `GuideSheet` main button that becomes a `ShareLink` of a `SharedProfileInvite` (CloudKit invitation), with the same `primaryButton()`. Used by the "Invite Who Shares It" sheet; if another sheet needs to share another type, generalize to `Transferable`.

