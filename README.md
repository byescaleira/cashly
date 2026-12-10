<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/header-dark.svg">
  <img src="docs/readme/header-light.svg" alt="Cashly. Know where your money goes before the month ends" width="100%">
</picture>

<p align="center">
<img alt="Status" src="https://img.shields.io/badge/status-under%20construction-0A8F6A?labelColor=232227">
<img alt="Platforms" src="https://img.shields.io/badge/platforms-iOS%20%7C%20iPadOS-0A8F6A?labelColor=232227">
<img alt="Swift" src="https://img.shields.io/badge/swift-6-F05138?labelColor=232227&logo=swift&logoColor=white">
<img alt="Languages" src="https://img.shields.io/badge/languages-10-0A8F6A?labelColor=232227">
<img alt="License" src="https://img.shields.io/badge/license-MIT-62626a?labelColor=232227">
</p>

<p align="center">
Cashly is a private budget app for iPhone and iPad. Know where your money goes before the month ends.<br>
No account and no bank login: your data stays on your devices and in your own iCloud.
</p>

<p align="center">
<a href="#-status">Status</a> · <a href="#-screenshots">Screenshots</a> · <a href="#-features">Features</a> · <a href="#-getting-started">Getting started</a> · <a href="#-documentation">Documentation</a> · <a href="#-license">License</a>
</p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> Status

Under construction. Not on the App Store yet.

| | |
| --- | --- |
| Version | 1.0, for iPhone and iPad |
| Platforms | iOS 27 and iPadOS 27. The same code also builds for macOS 27 and visionOS 27 |
| Built with | Swift 6, SwiftUI, SwiftData, CloudKit, StoreKit 2, App Intents, WidgetKit |
| Languages | English, Portuguese (Brazil), Spanish, German, French, Italian, Japanese, Korean, Simplified Chinese, Russian |
| Price | Free to download. Cashly Pro is monthly or yearly, with a one-week free trial |
| Website | [cashly.byescaleira.com](https://cashly.byescaleira.com) |

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> Screenshots

<p align="center">
  <img src="docs/app-store/media/iphone/01-pace.png" width="24%" alt="Budgets with the pace bar">
  <img src="docs/app-store/media/iphone/02-record.png" width="24%" alt="Recording an expense">
  <img src="docs/app-store/media/iphone/03-forecast.png" width="24%" alt="The month forecast">
  <img src="docs/app-store/media/iphone/04-journey.png" width="24%" alt="The Journey">
</p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> Features

- **Budgets with a pace bar.** Each budget shows what you spent, what is left and a line for how much of the month has passed.
- **Record from anywhere.** Add an expense in the app, with Siri and Shortcuts, from the widgets or from the New Expense control. A Shortcuts automation can save each Apple Pay payment for you to confirm later.
- **Split a cost.** Share an expense equally, by percentage or by fixed amounts.
- **See where the month lands.** With Cashly Pro, the app forecasts the month, flags unusual spending and small purchases that add up, and gives the month a score. All of it runs on the device.
- **The Journey.** Levels, streaks, challenges, missions and achievements, with a shop of app icons, accent colors and avatars.
- **Your month on a computer, and in Claude Code.** With Cashly Pro, scan a QR code and a read-only summary of the month opens in a browser, encrypted end to end. A local MCP server lets Claude Code read your data and send imports. The app asks you to approve every connection and to confirm every import.

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> Getting started

1. Open `Cashly.xcworkspace` in Xcode 27.
2. Run the `Production` scheme for the app, or `CashlyKitTests` for the package tests.
3. Before a commit, run the checks:

```sh
scripts/build.sh Debug ios      # also macos and visionos
scripts/test.sh                 # all package tests
scripts/test.sh --affected      # only the targets your changes touch
scripts/lint.sh                 # swift-format and SwiftLint
node scripts/site-server.mjs    # site, web app and bridge on port 4173
```

To connect Claude Code, turn on the server in the app (Settings, Claude Code) and install the plugin:

```sh
claude plugin marketplace add byescaleira/cashly
claude plugin install cashly@cashly
```

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> Documentation

| Document | What it holds |
| --- | --- |
| [All documents](docs/README.md) | The index of `docs/` |
| [Architecture](docs/architecture.md) | The app target, the `CashlyKit` package and how the features talk |
| [Design system](docs/design-system.md) | Tokens, components and motion |
| [Decisions](docs/decisions.md) | Every product and engineering decision, in order, and why |
| [Analytics engine](docs/analytics.md) | The math behind the forecast and the insights |
| [Cashly Pro](docs/subscription.md) | What is free, what is Pro, and the paywall |
| [Cashly on the Web](docs/web.md) | The QR pairing, the encryption and the bridge |
| [Validation](docs/validation.md) | The automatic checks and the manual run before a release |
| [Backlog](docs/backlog.md) | What is left, by priority |

The documents in `docs/` are in English. The App Store copy in `docs/app-store/` keeps the language of each store.

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> License

MIT. See [LICENSE](LICENSE).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/footer-dark.svg">
  <img src="docs/readme/footer-light.svg" alt="byescaleira" width="100%">
</picture>

<p align="center"><sub>Part of <a href="https://byescaleira.com">byescaleira</a></sub></p>
