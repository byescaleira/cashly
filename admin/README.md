# Cashly Admin

Panel at `https://cashly.byescaleira.com/admin` for remote flags (public CloudKit) and for the Cashly Web bridge. Spec: `docs/admin.md`.

- Code: `src/` (Node 22, only `@simplewebauthn/server` as a dependency, version pinned with `package-lock.json`). Tests: `npm test` (needs `../bridge/server.mjs` next to it, used as the real bridge in the tests).
- Screens: Overview (bridge state and last-hour chart), Flags (Development and Production), Versions (`AppRelease` per platform, Development and Production; schema in `docs/admin.md`), Bridge (pause and limits), Log.
- Look: uses the site's `/style.css` and only adds `public/admin.css`.

## How it runs on the VPS

- Folder `/opt/cashly-admin` with `Dockerfile`, `compose.yaml`, `package.json`, `package-lock.json`, `src/`, `public/`.
- Container `cashly-admin` on `127.0.0.1:3120`, `read_only`, user `node` (uid 1000), no capabilities. Only `secrets/` and `data/` are writable (host folders, owner 1000, `chmod 700`).
- `.env` (chmod 600): `BRIDGE_ADMIN_TOKEN` (the same one as in `/opt/cashly-bridge/.env`), `CLOUDKIT_KEY_ID_DEVELOPMENT` and `CLOUDKIT_KEY_ID_PRODUCTION` (CloudKit creates one server-to-server key per environment; both use the same public key). `CLOUDKIT_KEY_ID` applies to both if the specific ones are empty.
- `secrets/cloudkit.pem`: the CloudKit P-256 private key (chmod 600, never leaves the VPS). `secrets/auth.json`: the scrypt password hash and the passkey.
- `data/audit.log`: log of the admin's actions, one JSON line per action.
- Talks to the bridge over the Docker network `cashly-control` at `http://cashly-bridge:3111` (the bridge's internal port, never published on the host or in Caddy). The bridge must start first, because it creates the network.
- Caddy, in the `cashly.byescaleira.com` block, before `file_server`:

```
handle /admin* {
	reverse_proxy 127.0.0.1:3120
}
```

## Runbook

Update (after copying the files):

```bash
cd /opt/cashly-admin && docker compose up -d --build
docker compose logs --tail=50 cashly-admin
```

First access:

1. `cd /opt/cashly-admin && docker compose logs cashly-admin | grep "setup code"` shows the one-time code (valid for 30 minutes and shown only once per service start). If it expires: `docker compose restart cashly-admin` and read it again.
2. Open `https://cashly.byescaleira.com/admin/setup`, type the code, create the password (at least 14 characters) and register the passkey.
3. After that `/admin/setup` answers 404 and login asks for the password **and** the passkey.

Change the password or lose the passkey: `rm /opt/cashly-admin/secrets/auth.json && docker compose restart cashly-admin` and repeat the first access.

CloudKit key:

1. Generated on the VPS: `openssl ecparam -name prime256v1 -genkey -noout -out secrets/cloudkit.pem`, `chmod 600`, owner 1000.
2. Public key for the CloudKit Console: `openssl ec -in secrets/cloudkit.pem -pubout`.
3. In the CloudKit Console, container `iCloud.cashly` › API Access › Server-to-Server Keys › new key with that public key. Copy the Key ID to `CLOUDKIT_KEY_ID` in `.env` and run `docker compose up -d`.
4. The server key does not create the schema: in the Console (Development), create the `FeatureFlag` type with `name` (String), `isOn` and `rollout` (Int64) and the queryable indexes on `name` and `recordName`. Production only after **Deploy Schema Changes** (irreversible).

Security:

- Five errors per IP in 15 minutes block the IP for 15 minutes (setup code, password or passkey).
- In-memory session: cookie `cashly_admin` `HttpOnly; Secure; SameSite=Strict; Path=/admin`, 12 hours, renewed on every use. Restarting the service ends the sessions.
- Every request that writes needs `Origin: https://cashly.byescaleira.com`. CSP without inline scripts.

Under load: lower the rollout of the `web` flag in Production; if that is not enough, pause the bridge on the Bridge screen.
