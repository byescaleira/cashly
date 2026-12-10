# Cashly Admin (2026-10-18)

Web panel at `https://cashly.byescaleira.com/admin` to control the app without releasing a version: remote flags and the Cashly Web bridge. Asked for by Rafael, out of fear of millions of users hitting the VPS.

## Why this way

- **Flags live in public CloudKit,** not on the VPS. The app already reads the `FeatureFlag` type (`name` queryable String, `isOn` Int64 0/1, `rollout` Int64 0–100) through `CloudKitFlagSource`; the load of those reads is Apple's. The admin only **writes** those records.
- **The VPS only serves Cashly Web.** The bridge gets a global pause and limits that can be adjusted without a restart, plus statistics to see the load.

## Service

- Container `cashly-admin` (Node 22, no heavy framework), on `127.0.0.1:3120`, behind Caddy at `handle /admin*`.
- Folder `/opt/cashly-admin`, secrets in `/opt/cashly-admin/secrets` (chmod 600): CloudKit server-to-server key (P-256 PEM; the key ID lives in `.env`), password hash and passkey credentials. Sessions are kept in memory (restarting ends them).
- Talks to the bridge through internal port `3111`, open only on the Docker network `cashly-control` (alias `cashly-bridge`), never published on the host or in Caddy, protected by a shared token (`BRIDGE_ADMIN_TOKEN`). Runbook in `admin/README.md` and `bridge/README.md`.

## Access (password + passkey)

- **First access:** the service starts without a password and prints in the log (`docker compose logs cashly-admin`) a one-time **setup code**, valid for 30 minutes. On the `/admin/setup` page, Rafael types the code, creates the password (at least 14 characters, stored with scrypt) and registers a passkey (WebAuthn, RP ID `cashly.byescaleira.com`). After that the setup page no longer exists.
- **Signing in:** password **and** passkey, always. Five errors per IP in 15 minutes block for 15 minutes.
- **Session:** cookie `HttpOnly; Secure; SameSite=Strict; Path=/admin`, 12 hours, renewed on use. Every write checks `Origin`.
- No open sign-up; one account only. To change the password or if the passkey is lost: delete `secrets/auth.json` on the VPS and repeat the first access.

## Screens

1. **Overview:** bridge state (active/paused), sessions stored now, reads and writes per minute, `429` and `503` per minute, memory, uptime; last-hour chart.
2. **Flags:** the list of the app's `FeatureFlag` (`mcpServer`, `mcpLocalNetwork`, `spreadsheetImport`, `guides`, `analytics`, `journey`, `pro`, `intelligence`, `summary`, `web`, `social`) with the app default, the remote value in **Development** and in **Production** (tabs), a switch and a rollout from 0 to 100 %. Saving writes to the public CloudKit of the chosen environment. Shows when the last read was and warns that the app only picks up the new value on its next launch.
3. **Versions:** the update policy of the `AppRelease` type (`docs/force-update.md`), one block per platform (iPhone and iPad `ios`, Mac `macos`, Apple Vision Pro `visionos`) in **Development** and in **Production** (tabs): minimum version, minimum build, recommended version and recommended build. Validates the version in the `x.y.z` format, build as an integer ≥ 0 and recommended ≥ minimum (version and build). **Remove policy** deletes the record and the app stops asking for an update on that platform. Production asks for confirmation.
4. **Bridge:** pause/resume, limit of stored sessions, reads and writes per minute per IP, maximum package size and validity (up to 24 h). Changes apply immediately, without a restart.
5. **Log:** who changed what and when (admin actions only, no user data), including versions saved and removed with the previous value.

## CloudKit

- Requests signed with the server-to-server key (ECDSA P-256 over date, SHA-256 hash of the body and path), on the `records/query` and `records/modify` endpoints of the `public` database of the `iCloud.cashly` container.
- The server-to-server key **does not create the schema** (writing to a type that does not exist gives `NOT_FOUND`). The `FeatureFlag` type (`name` String, `isOn` and `rollout` Int64), the queryable index on `name` and the queryable `recordName` (the app's query uses `TRUEPREDICATE`) are created in the CloudKit Console in Development. Moving to Production is **Deploy Schema Changes**, which is irreversible and stays with Rafael.
- The server-to-server key is created in the CloudKit Console (API Access › Server-to-Server Keys) from the public key generated on the VPS; the private one never leaves the VPS.

## `AppRelease` schema (create by hand in the CloudKit Console)

Container `iCloud.cashly`, **Public** database. Create it first in **Development** (Schema › Record Types › new type `AppRelease`), check it with a write from the admin and only then publish to **Production** with **Deploy Schema Changes** (irreversible, stays with Rafael). While there is no record in the environment (or the type does not exist there yet), the lookup by ID returns "not found" and the app treats it as no policy: it never blocks.

| Field | Type | Indexes | Content |
| --- | --- | --- | --- |
| `recordName` (system) | — | **Queryable** | equal to the platform: `ios`, `macos` or `visionos` |
| `platform` | String | **Queryable** | equal to `recordName` |
| `minimumVersion` | String | none | `x.y.z`, for example `1.0.0` |
| `minimumBuild` | Int(64) | none | integer build, for example `66` |
| `recommendedVersion` | String | none | `x.y.z`, ≥ `minimumVersion` |
| `recommendedBuild` | Int(64) | none | integer build, ≥ `minimumBuild` |

- No field needs to be **Sortable** or **Searchable**. The app reads by record ID and the admin uses `records/lookup` by the three names, so none of the reads depends on an index; the two **Queryable** ones are for listing and filtering the records in the Console itself (and `recordName` is already marked because of `FeatureFlag`).
- **Permissions (Security Roles of the `AppRelease` type):** `World` only **Read**; `Authenticated` only **Read** (remove the Create that the Console ticks by default); `Creator` nothing beyond the default. Only the admin's server-to-server key writes (the same one as for `FeatureFlag`, one key ID per environment), and it acts as the container administrator and ignores these roles.
- Do the same in both environments: in Development by creating the type and the permissions; in Production through Deploy Schema Changes, then checking that the permissions came over the same.
- Records keep `recordName` = platform; the admin writes with `forceReplace` and removes with `forceDelete`.

## Capacity

- Average summary package: 20–80 KB. With the default limit of 5,000 sessions, the bridge's memory stays below ~400 MB in the worst realistic case; the admin shows the occupancy and lets you lower the limit.
- The page waits for the QR with a poll every 2 s (up to 10 min) and then every 30 s; the app only sends when the data changes. If the load tightens, the order is: lower the rollout of the `web` flag in CloudKit, then pause the bridge.

## State on 2026-10-18

- Server-to-server keys registered in Development and Production (same public key, named "Cashly admin (VPS)").
- `FeatureFlag` created in Development (fields `name`, `isOn`, `rollout`; `recordName` and `name` queryable) and published to Production by Rafael (Deploy Schema Changes).
- `web` flag written in Development (on, 100 %); Production still has no records, so the app uses the defaults.
