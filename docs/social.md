# Social: shared profile (2026-10-18)

Cashly stops being only individual: a **shared profile** gathers the money of the household, the couple or the family, and each person uses their own device. Personal profiles stay private. Chosen by Rafael on 2026-10-18 among three designs (shared profile, friends and challenges, splitting expenses); the other two are left for later, on the same base.

## Decisions

- **Design A, shared profile.** It is the social use of highest value in a finance app and fits the concept of profile the app already has: every screen works the same in a shared profile.
- **Everything free.** Creating, inviting and joining do not depend on Cashly Pro. Pro features stay Pro in any profile.
- **No server of our own.** Everything goes through CloudKit sharing; the VPS takes no part and the load is Apple's.
- **"Data Not Collected" label kept.** The data stays in the creator's iCloud and shows up for those invited; the developer has no access to anything. The public database stays only for the flags.
- **Launch by flag:** `social` in the public CloudKit (admin › Flags), **off by default**. When off, the app hides the entry points, does not turn on shared sync, and the shared profiles that already exist stay as they are on the device.

## How the person uses it

1. **Create:** avatar menu › "New Shared Profile". The profile editor opens with a section that explains sharing and, if the current profile has categories, "Copy Categories from <profile>". Saving creates the profile and opens the invite sheet.
2. **Invite:** a sheet in the guide pattern ("Invite Who Shares It") with the "Invite People" button, which opens the system sharing sheet (Messages, Mail, AirDrop, copy link). Only the creator invites. The invitation is valid only for the chosen people, with read and write permission.
3. **Join:** the recipient taps the link; Cashly opens, accepts the invitation and shows the "You Joined <profile>" sheet with "Open Profile". The profile appears in the avatar menu, next to the personal profiles.
4. **Use:** transactions, categories, budgets, tags, Home, reports and Journey work as in a personal profile; what one person logs appears for the others.
5. **Manage:** profile editor › "People" opens the shared profile screen: who is in (owner, pending invitation, joined), "Invite People", sync status and the ways out.
6. **Leave or end:**
   - someone who was invited: "Leave Profile" (the profile disappears from this device; the data stays for the others);
   - the creator: "Remove" on a person, "Stop Sharing" (everyone leaves, the profile stays with the owner) or "Delete for Everyone" (deletes the profile and everyone's data).
   - Every exit is confirmed in a guide sheet.

## Rules

- **Split (participants):** in a shared profile, the participant picker is hidden; in a personal profile, it only offers personal profiles. Participants depend on profiles from the same database, and "who logged it" is left for phase 2.
- **Delete from the editor:** the delete button disappears in shared profiles; the exit is always through the shared profile screen.
- **Backup and "erase everything"** still apply only to personal profiles. The shared profile lives in the creator's iCloud.
- **With no iCloud account** (or in the simulator), creating and inviting explain why and show "Open Settings".
- **On signing out of iCloud or switching accounts,** the app deletes the shared profiles from this device (the data stays in iCloud).
- **Conflicts:** the last to edit wins, per record, by the local edit date (`editedAt`). A deletion coming from another person wins, unless this device has a not yet sent edit of that record (then it comes back). A record this device never confirmed (lost state or reinstall) adopts the server's. Duplicate budgets in the same category and month still fall into the conflict resolution that already exists.
- **Journey:** the Journey events (`GameEvent`) do not sync in this phase; XP comes from the transactions, which do sync, and credits from the store, guides and challenges stay on each device. The shared profile's Journey is phase 2.

## Architecture

SwiftData (including 27) only mirrors CloudKit's **private** database; it neither reads nor writes shared zones. Therefore:

```mermaid
flowchart LR
    Session[SessionModel] --> Library[CashlyLibrary: RepositoryProvider]
    Library -->|perfis pessoais| Main[CashlyDatabase principal: SwiftData + CloudKit privado]
    Library -->|perfis compartilhados| Shared[CashlyDatabase compartilhado: SwiftData local]
    Shared <--> Sync[SharedProfileSync x2: CKSyncEngine]
    Sync <-->|zonas próprias| Private[(Banco privado: zona profile.id + CKShare)]
    Sync <-->|zonas recebidas| SharedDB[(Banco compartilhado)]
```

- **Two databases.** The main one stays the same. Shared profiles live in a second `CashlyDatabase` (`Sharing.store`, same schema, no CloudKit), synced by `CKSyncEngine`.
- **`CashlyLibrary`** (CashlyData) is the app's `RepositoryProvider`: it returns the repositories of the right database by profile, merges the profiles of both databases in the directory (`User.isShared` marks the shared ones) and merges the change notices. Windows, App Intents, widgets, MCP and Web receive the library in place of the database.
- **One zone per profile** (`profile.<id>`) in the creator's private database, with a `CKShare` of the whole zone (`publicPermission = .none`, title = profile name). Whoever accepts sees the zone in the shared database.
- **Two engines:** one `CKSyncEngine` on the private database (own zones, excluding the Core Data zone) and another on the shared database (received zones), each with its state in `Application Support/Sharing/<escopo>.json`.
- **One record per row:** types `Profile`, `Category`, `Tag`, `Budget`, `Transaction` and `Participant`, named `<tipo>.<id>`. The content goes in a single encrypted field (`encryptedValues["payload"]`, canonical JSON of the row) plus `editedAt` (the local edit date, so the last to edit wins). Screenshots and the merchant memory are not uploaded.
- **Change detection by difference:** after each write to the shared database (with a 1 s wait), the engine compares the SHA-256 digest of each row with the last one the server confirmed and marks what to save and delete. Robust against cascading changes and self-correcting; what arrives from the server already enters with the right digest and does not go back.
- **Decisions in a pure type:** `SharedSyncPolicy` decides what arrives (apply or keep the local edit), remote deletions, conflict (`serverRecordChanged`), a record gone from the server (`unknownItem`) and the date sent (never invents "now" for what was not edited here). Tested without CloudKit.
- **No echo:** what arrives enters the database with a change marked as remote, which does not trigger the comparison; the confirmed digest is that of the row re-encoded on the device, so versions with different fields do not resend what they received. The comparison waits for the first fetch when the state is new.
- **Failure to apply:** the record is kept in the state (`parked`) and applied again on the next comparison; the state is written right after each fetch and send.
- **Extended sharing entitlement:** `com.apple.developer.icloud-extended-share-access` = `InProcessOneTimeLinks` ("iCloud Extended Share Access" capability on the App ID), needed for the app to change a share that already has one-time-use link invitations from the system sheet.
- **Accepting the invitation:** `CKSharingSupported` in `Info.plist`; on iOS and visionOS a `UIWindowSceneDelegate` receives `userDidAcceptCloudKitShareWith`; on the Mac, the `NSApplicationDelegate`.
- **Interface:** `ProfileSharing` (a protocol in FeatureCore, implemented by CashlyData's `SharingCoordinator`) and `SharingModel` (FeatureCore, one per process). The screens live in the `FeatureSharing` target.

## Infrastructure

- **CloudKit:** the record types are born in Development on the first write; before launch, Rafael does the **Deploy Schema Changes** to Production (irreversible, stays with him). No index: the app does not query these types.
- **Push:** the engines use `CKSyncEngine`'s own subscription and the silent push the app already receives (`remote-notification`).
- **Admin:** the `social` flag goes into the panel list (`admin/src/flags.mjs`), off by default.
- **Quota:** the data counts against the iCloud of whoever created the profile.

## Phases

1. **Foundation and shared profile (this delivery):** library and second database, engines, invitation, acceptance, people, leave, remove, stop sharing, delete for everyone, sync status, flag, guide sheets, 10 languages, tests.
2. **Together day to day:** "who logged it" on each transaction, the shared profile's Journey (the couple's challenges), a notice of news from another person.
3. **Turn a personal profile into a shared one** (copy the data to the zone and delete it from the main database).
4. **Later:** Pix billing from a split expense (design C1) and, if it makes sense, a progress card for friends (design B).

## Verification

- Tests: record encoding (round trip of each type), diff plan, library (routing, directory, notices), applying and removing records in the shared database, `SharingModel` with a fake service.
- On a physical iPhone, one side: create the profile, open the invitation and see the zone and the share in the CloudKit Console (Development). Acceptance by a second iCloud account stays with Rafael (decision of 2026-10-18).

## MCP for Claude Code (implemented)

**Where it runs:** inside the app itself, on any device (Mac, iPhone, iPad, Vision Pro), turned on in Settings › Claude Code. By default it serves only the device itself (127.0.0.1); with "Aceitar conexões da rede local", computers on the same network reach the device by the IP shown in the install command (and by Bonjour, `_cashly-mcp._tcp`). On the iPhone and iPad, the app must be open.

**Security in three layers:**
1. **Token** in the `Authorization` header, generated by the app and replaceable at any time (replacing it disconnects everyone).
2. **Connection approval in the app:** when a new client calls `initialize`, the app shows "Conectar o Claude Code?" with the client name and address. Without approval there is no session (`Mcp-Session-Id`), and any other call is refused. Approved connections are listed in Settings and can be removed.
3. **Approval of every write:** `import_transactions` opens the review in the guide pattern (totals, new categories and tags, problems) with Import or Decline. Claude receives imported, declined or pending.

**Tools:** `get_catalog`, `get_summary`, `list_transactions`, `list_budgets`, `run_analysis`, `import_transactions`.

**Plugin:** `plugins/cashly`, with the skills `cashly-import` and `cashly-insights` (see README).

**Sign in with Apple:** not adopted for now. With no server of our own, nobody would validate Apple's identity token; the approval on the device is what guarantees who connects. When the social part arrives, identity comes from the person's iCloud (`CKContainer.userRecordID`), with no login screen.

