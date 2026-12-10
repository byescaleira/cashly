# Sandbox purchases (iPhone with TestFlight)

Second layer of purchase validation: what the StoreKit tests on Xcode Cloud (see [validation.md](validation.md#purchases-storekit)) do not reach, because it depends on Apple's sandbox server, the account and the device. Run the test script on every candidate build that touches `FeatureStore`, the catalog or the App Store Connect products.

## Before you start

1. TestFlight build installed on the iPhone. TestFlight builds always use the sandbox environment.
2. Sandbox account created in App Store Connect › Users and Access › Sandbox, territory Brazil.
3. On the iPhone: Settings › [name] › Media & Purchases › Sign Out (signs out only of the production purchase account). Then Settings › Developer › Sandbox Apple Account › sign in with the sandbox account. Without the sandbox account TestFlight renews once a day, up to 6 times, and you cannot simulate a billing failure.
4. In Settings › Developer › Sandbox Apple Account › Manage are the renewal rate, interrupted purchases and clearing the history. The same can be done through the API with `scripts/sandbox-tester.py` (below).
5. To start from zero: `scripts/sandbox-tester.py clear <email>`, delete the app, reinstall from TestFlight.

Available renewal rates (the month lasts the chosen time; the year lasts proportionally longer): 1 hour, 30, 15, 5 and 3 minutes. For the script, use 5 minutes (`renewal <email> 5m`). In the sandbox a subscription renews at most 12 times and then stops by itself.

## Test script

In each scenario, note the state in the paywall, in the Cashly Pro card in Settings and in the Journey.

| # | Scenario | How | Expected |
| --- | --- | --- | --- |
| 1 | Subscribe with a free trial | Paywall › Yearly › Subscribe | Apple's sheet shows 1 week free; then Settings shows "Free Trial" with the end date and the reminder 2 days before is scheduled |
| 2 | Free trial only once | With the history from scenario 1, open the paywall | Both plans without the free trial badge (same group) |
| 3 | Fast renewal | Rate 5 min; wait for the end of the trial and two renewals | "Active" with the new date at each renewal, with no user action; Pro time counts months in the Journey |
| 4 | Turn off renewal | Settings › Cashly Pro › Manage › Cancel | Pro continues until the date; then "Expired" and the paywall returns |
| 5 | Upgrade Monthly → Yearly | Subscribe to Monthly, wait for it to become paid, subscribe to Yearly through the paywall | Immediate switch to Yearly with prorated credit; entitlement stays active, with no double charge |
| 6 | Downgrade Yearly → Monthly | Subscribe to Yearly, then Monthly (through the paywall or Manage) | Yearly continues to the end of the period; Monthly starts only at renewal; Manage shows the scheduled change |
| 7 | Billing failure and retry | With the subscription paid, Settings › Developer › Sandbox Account › Manage › Account settings › turn off "Allow purchases and renewals" and wait for the renewal | With no grace period, the subscription goes into billing retry and Pro drops. With the grace period turned on only for the sandbox (App Store Connect › app › Subscriptions › Grace Period › Only Sandbox Environment), Pro continues during the grace. Turn the option back on: the charge goes through and Pro returns |
| 8 | Interrupted purchase | `interrupt <email> on`; subscribe or buy an item | The sheet asks for an extra action (terms); after finishing, the purchase arrives through `Transaction.updates` and unlocks without another tap. Go back with `interrupt <email> off` |
| 9 | Refund | There is no refund request in the app; the case is covered by the StoreKit tests and by Xcode's Transaction Manager | Record as not tested in the sandbox |
| 10 | Restore on another device | iPad with the same sandbox account, freshly installed app, Settings › Restore Purchases | Pro and non-consumable items come back; consumables do not (they were already credited) |
| 11 | Store purchases | Buy an icon pack, the complete pack and a consumable (streak protection) | The pack unlocks the icons; the complete one unlocks all; the consumable credits the Journey at each purchase and can be bought again |
| 12 | Ask to Buy | Sandbox child account in a family group (optional) | The purchase stays "pending" and unlocks when approved |

When finished: `scripts/sandbox-tester.py renewal <email> 1h`, `interrupt <email> off` and `clear <email>` to leave the account clean for the next round.

## `scripts/sandbox-tester.py`

Uses the App Store Connect API with an API key (Admin or App Manager role). The key never goes into the repository: environment variables only.

```sh
export ASC_KEY_ID=XXXXXXXXXX
export ASC_ISSUER_ID=00000000-0000-0000-0000-000000000000
export ASC_KEY_PATH=~/.appstoreconnect/AuthKey_XXXXXXXXXX.p8

scripts/sandbox-tester.py list
scripts/sandbox-tester.py clear tester@example.com
scripts/sandbox-tester.py renewal tester@example.com 5m
scripts/sandbox-tester.py interrupt tester@example.com on
scripts/sandbox-tester.py --dry-run clear tester@example.com
```

The tester can be the account's ID or email. `--dry-run` only prints the requests, with no key and no network. The JWT token (ES256, 15 minutes) is signed with the system's `openssl`; there are no dependencies.

| Command | Request |
| --- | --- |
| `list` | `GET /v2/sandboxTesters` (up to 200 per page, follows `links.next`) |
| `clear` | `POST /v2/sandboxTestersClearPurchaseHistoryRequest` with `relationships.sandboxTesters` |
| `renewal` | `PATCH /v2/sandboxTesters/{id}` with `subscriptionRenewalRate` (`MONTHLY_RENEWAL_EVERY_ONE_HOUR`, `_THIRTY_MINUTES`, `_FIFTEEN_MINUTES`, `_FIVE_MINUTES`, `_THREE_MINUTES`) |
| `interrupt` | `PATCH /v2/sandboxTesters/{id}` with `interruptPurchases` |
