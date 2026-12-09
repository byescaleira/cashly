# Documents

The documents of Cashly. They are written in Portuguese; the [README](../README.md) is the English entry point.

## The app

| Document | What it holds |
| --- | --- |
| [Architecture](architecture.md) | The app target, the `CashlyKit` package, its layers and the recipe for a new feature |
| [Design system](design-system.md) | Tokens, components, motion and adaptive layout |
| [Decisions](decisions.md) | Every product and engineering decision since 2026-10-04, in order, and why |
| [Analytics engine](analytics.md) | The on-device math, statistics and machine learning behind the forecast and the insights |
| [Money in and out](financial-flows.md) | Income, expenses and planning by period |
| [Currencies](currency.md) | Several currencies and exchange rates, always shown as estimates |
| [Expense capture](capture.md) | The Wallet automation, the share sheet and the inbox of payments to confirm |
| [Journey and shop](gamification.md) | Levels, streaks, challenges, achievements and the shop catalog |
| [Shared profiles](social.md) | A profile shared through iCloud by the people of one household |
| [Cashly on the Web](web.md) | The read-only month in a browser: QR pairing, encryption and the bridge |

## Cashly Pro and purchases

| Document | What it holds |
| --- | --- |
| [Cashly Pro](subscription.md) | What is free, what is Pro, the plans and the paywall |
| [Purchases in the sandbox](subscription-sandbox.md) | The manual purchase run on a device with a sandbox account |

## Operations

| Document | What it holds |
| --- | --- |
| [Admin](admin.md) | The web panel for remote flags, minimum versions and the bridge |
| [Forced update](force-update.md) | How the app reads the version policy and asks for an update |
| [Metrics and feature flags](telemetry.md) | Usage metrics with Apple's tools only, and the remote flags |
| [Validation](validation.md) | The automatic checks, Xcode Cloud and the manual run before a release |

## Plans

| Document | What it holds |
| --- | --- |
| [Roadmap](roadmap.md) | The phases planned after the restructure, with Cashly Pro at the center. Its first part predates the free plan of [Cashly Pro](subscription.md) and the widgets and App Intents the app has now |
| [Backlog](backlog.md) | What is left, by priority |

## App Store

| Document | What it holds |
| --- | --- |
| [Store media](app-store/media/README.md) | Screenshots, header images and how they are made |
| [Store texts](app-store/metadata.json) | Names, subtitles and texts for each language |

## Outside `docs/`

| Document | What it holds |
| --- | --- |
| [Admin service](../admin/README.md) | How to run and deploy the admin |
| [Bridge service](../bridge/README.md) | How to run and deploy the encrypted relay |
| [Avatars](../design/avatars/README.md) | Where the profile illustrations come from and how they are imported |
| [Claude Code plugin](../plugins/cashly) | The import and insights skills |
