# Usage metrics and feature flags

> Decided on 2026-10-11: metrics only with Apple's tools (MetricKit and App Store Connect), without TelemetryDeck. The feature flags were implemented as described below.

A proposal to measure how the app is used and to turn features on or off without a new version, keeping the privacy promise: **no financial value, description or name leaves the device**. The "analysis engine" ([analytics.md](analytics.md)) is something else: it analyzes the person's finances inside the device; here the subject is how the product is used.

## Usage metrics

### Layers

| Layer | What it is for | Cost |
| --- | --- | --- |
| **MetricKit + Xcode Organizer** | Crashes, launch time, memory and battery use | Free, already part of the system |
| **App Store Connect (App Analytics)** | Installs, retention, subscription conversion, source | Free, only from people who agreed to share with developers |
| **Product events (recommended: TelemetryDeck)** | Funnels (onboarding → first transaction → subscription), feature use, imports | The free plan covers the start; Swift SDK, anonymous data by default, server in Europe |

TelemetryDeck fits better than Firebase or Mixpanel: it does not use an advertising identifier, it generates a hashed anonymous identifier and it does not need a consent banner. The App Store label stays as "Usage Data — Not Linked to You". An alternative with full control: self-hosted PostHog, but it needs a server.

### How it looks in code

- **`UsageTracking`** (a protocol in `FeatureCore`) with `track(_ event: UsageEvent)`.
- **`UsageEvent`:** a closed `enum` with categorical parameters only, such as source, quantity in ranges and step name. Because it is closed, there is no way to send a value or a description by mistake.
- **Implementations:**
  - `TelemetryDeckTracker` in a `CashlyTelemetry` target, the only one that imports the SDK;
  - `NoopTracker` for tests, previews and for anyone who turns it off.
- **Sending from the models**, through `@Environment(\.usage)`, never from the views.
- **Ajustes › Privacidade:** "Compartilhar uso anônimo" (on by default, explained in one sentence), and when it is turned off nothing is sent.

### Initial events

| Event | Parameters |
| --- | --- |
| `onboarding_step` / `onboarding_done` | step, categories chosen (count) |
| `transaction_created` | source: manual, spreadsheet, Claude, Siri; installments: yes/no |
| `import_finished` | source; quantity in a range (1–10, 11–100, 100+); rows with problems: yes/no |
| `guide_opened` | which guide |
| `budget_created`, `category_created` | — |
| `analysis_viewed` | which analysis |
| `paywall_viewed`, `trial_started`, `subscribed` | plan |
| `mcp_enabled`, `mcp_tool_called` | tool |

Funnels ready in the dashboard: open → onboarding completed → first transaction → active for 7 days → free trial → subscription.

## Feature flags

### How it looks in code

- **`FeatureFlag`** (an `enum` in `FeatureCore`) with each flag's default value in the code itself: `mcpServer`, `foundationModels`, `socialProgress`, `spreadsheetImport`, `paywallVariant`.
- **`FeatureFlags`** (`@Observable`) resolves each flag in this order:
  1. manual development override (a hidden menu in Settings, only in Debug and TestFlight);
  2. remote value;
  3. default in the code.
- **Use in views:** `@Environment(FeatureFlags.self)` and `flags.isOn(.mcpServer)`. Tests inject a `FeatureFlags` with fixed values.

### Where the remote value comes from, without a server

**Recommended: the CloudKit public database.**
- One `Config` record with the flags, read without sign-in.
- It is already part of the app's container, it is free and it is edited in the CloudKit Console.
- The app reads it on launch and keeps the last version; without a network, the last known value applies.

**Gradual rollout and A/B tests:**
- Each flag can have a `rollout` (0–100%).
- The app draws a group from the hash of an anonymous device identifier, so the same person always lands in the same group.
- The group goes along in the events (`paywallVariant: B`) to compare in TelemetryDeck.

**Emergency switch:** every new feature is born behind a flag. If something goes wrong, turn it off in the Console without waiting for App Store review.

## Suggested order

1. `FeatureFlags` with local defaults and a development menu. Small, and it already protects the MCP and the next features.
2. `UsageTracking` + `NoopTracker` + event catalog (no SDK yet).
3. Remote value through public CloudKit.
4. TelemetryDeck, together with the subscription, when the funnels start to matter.
