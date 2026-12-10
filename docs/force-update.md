# Mandatory and recommended update (2026-10-18)

Cashly reads a per-platform version policy from public CloudKit and decides on its own whether it is up to date, whether to recommend updating or whether to block. The admin edits the policy (**Versions** tab, `docs/admin.md`); the app only reads.

## Rule

One `AppRelease` record per platform (`ios` covers iPhone and iPad, `macos`, `visionos`) with minimum version, minimum build, recommended version and recommended build. The app compares with its own `CFBundleShortVersionString` and `CFBundleVersion`:

| State | When | What happens |
| --- | --- | --- |
| `required` | installed version < minimum version **or** installed build < minimum build | lock screen in place of the whole app |
| `recommended` | not blocked, but version < recommended **or** build < recommended | dismissible notice, once per recommended version (`1.2.0 (80)`) |
| `current` | everything else, including no record for the platform | nothing |

- Versions are compared by number, part by part (`1.10.0` > `1.9.2`, `1.0` = `1.0.0`). The app accepts 1 to 3 parts; the admin requires `x.y.z`.
- No free text: title and message are fixed and translated in the catalog.
- The app never blocks if it cannot read its own version and build, and treats a recommended version below the minimum as equal to the minimum.
- Code: `CashlyDomain/Update` (`AppVersion`, `AppRelease`, `UpdateState`, `AppReleaseStore`), `CashlyData/Services/CloudKitAppReleaseSource.swift`, `FeatureCore/Update/AppUpdateModel.swift`, screens in `AppShell/Update`.

## Reading and cache

- The app fetches the record by `recordName` equal to the platform (`CKDatabase.record(for:)`), without a query; a missing record (`unknownItem`) means "no policy". A record with invalid fields counts as a read failure.
- The last policy read is kept in `app-release.json` in the app group `group.com.byescaleira` (folder `cashly`), so widgets and intents can see it. Without an app group, it falls back to Application Support.
- **Without a network, the cache applies.** A read failure never erases the stored policy, so airplane mode does not escape the lock.
- It reads on launch and when returning to the foreground, with a minimum interval of 15 minutes between reads (1 minute while blocked, to release soon after the admin lowers the minimum). If the last stored policy already blocks, launch waits for the read before deciding.
- In the simulator there is no CloudKit read (same as the flags); only the simulation applies.

## What stops on the lock

- **The interface:** the lock screen replaces the whole app (and the Settings window on Mac), enters and leaves with a fade (`.opacity`, `easeOut` of 0.2 s, like the app lock) and uses the `.launch` animation in a loop: it counts as a lock screen (`motion-and-lottie.md` §4.3), same as the Face ID one. The text mentions the versions and fits in 3 lines: "Version 1.0 is no longer supported. Update to 1.1.0 or later. You can still export your data." (with the build in parentheses only when the versions are equal and the build is below); with no policy in the cache the generic text stays, including in the simulation. The recommended notice says "Version 1.2.0 is available…". With the Face ID lock on, the `PrivacyShield` also covers this screen, so exporting requires authenticating. Buttons: **Update** (opens `https://apps.apple.com/app/id6821986667`, from the Info.plist `CashlyAppStoreID`) and **Export Data** (JSON or CSV, the same flow as Ajustes › Dados e Backup). The data is never trapped.
- **Siri, Shortcuts and App Intents:** `CashlyServices.workspace` reads the cache and throws `UpdateRequiredError` ("Update Cashly in the App Store to keep using it. Your data is safe."). It also applies to the notification actions (mark as paid, snooze, classify capture), which have no effect.
- **iCloud:** the library opens without sync and the CKSyncEngine mirrors of the shared profiles do not start.
- **MCP and Cashly on the Web:** they do not start.
- **Widgets:** they only read the last summary. The only interactive control (`NewExpenseIntent`) just opens the app, which shows the lock.
- Weekly automatic backup continues (it only writes a local copy or one on iCloud Drive).

## Lock with the app open

`UpdateHoldModel` (`FeatureCore/Update`) turns the connections on and off according to `isRequired`. The `CashlyBootstrap` hands over the list when opening the library (`attach`) and calls `apply()` on each state change; transitions run in a queue and, if the state flips again in the middle, the model ends in the current state.

| Connection | Lock arrives | Lock leaves |
| --- | --- | --- |
| MCP server | `suspend()` and the model is discarded | new `MCPModel` if the flag is on; the server only starts if it was on in Settings and with Pro |
| Cashly on the Web | `settings.web = nil` | new `WebSharingModel` (iOS, with the flag) with the stored sessions |
| Shared profiles | `SharingCoordinator.stop()`: cancels the operations and releases the two CKSyncEngine, keeping the state | `start()` recreates the engines from the stored state and reconciles |
| SwiftData sync | continues | continues as it opened |

- A blocked launch turns nothing on; if the lock leaves later, everything turns on as in a normal launch, including the shared profiles.
- `CashlyServices.startSharing` and `stopSharing` go into a queue, so a lock that arrives during the social start stops right after it.
- SwiftData does not turn off CloudKit of an open `ModelContainer`. Swapping the container for one without cloud would require releasing all references to the old one (window, models, intents, change feeds) before opening another over the same file, with no way to confirm that the Core Data mirroring has finished; two coordinators on the same store, one of them mirroring, risk the history and a full reimport. Since under the lock nothing writes to the main database (interface, intents and notification actions stop), the mirroring only receives what comes from other devices. So SwiftData sync continues until the app is closed when the lock arrives while open, and only comes back on reopening when the launch was blocked.

## Development

- A Debug build never blocks: it reads and shows the real policy, but the effective state is the simulated one.
- Ajustes › Developer › **App Updates**: simulate `Update recommended` or `Update required`, see the installed version, the remote state and policy, the last read and **Check Now**. The simulation stays in the same cache, so intents also see it. To capture with versions, write a `release` into the cache together with the `simulated`, for example `{"release":{"minimumVersion":"1.1.0","minimumBuild":1,"recommendedVersion":"1.2.0","recommendedBuild":1},"simulated":"required"}`. On the simulated lock screen **Stop Simulating** appears.

## How to test

1. Tests: `AppReleaseTests` (comparison, rule, cache), `AppReleaseRecordTests` (record reading), `AppUpdateModelTests` (fake sources: lock, offline cache, interval, notice once per version, simulation), `UpdateHoldModelTests` (fake sources: free and blocked launch, lock and release with the app open, airplane mode, simulation, a state that flips in the middle of the transition). Admin: `cd admin && npm test`.
2. Debug: simulate each state in Developer, check the screen, the export and a Siri shortcut answering the error. With MCP and Web on, simulate `Update required` and then `Stop Simulating`: the MCP server and the bridge go down and come back without reopening the app.
3. Real lock: it needs a Release configuration. Installed by Xcode (development signing) it reads the Development environment; TestFlight and the App Store read Production. In the admin, in the right environment, write a minimum above the installed build; open the app, see the lock, turn on airplane mode and reopen (it stays blocked); remove the policy and return to the foreground after 1 minute (it releases). Repeat with only the recommended one above to see the notice just once.
