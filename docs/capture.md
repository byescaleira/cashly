# Expense capture (phase 9.2, revised on 2026-10-13)

Goal: make recording an expense almost automatic. The payment happens, Cashly finds out, proposes a category and description, and the person only confirms — in the notification, on the Lock Screen or all at once inside the app. The user's reference: the Kelo app, which offers a shortcut to complete the expense at each Apple Pay purchase.

## What iOS allows

| Source | How it reaches Cashly | Coverage |
| --- | --- | --- |
| Apple Pay (any card in Wallet: Nubank, Inter, C6, BTG, BB, Caixa, Sicredi…) | The "Transação" automation in the Shortcuts app, with "Executar imediatamente", calling a Cashly intent with amount, merchant, card and date | Every purchase made through Apple Pay (iPhone, Watch, online with Apple Pay). Apple Card also reports purchases with the physical card |
| Purchases with the physical card, Pix, boleto, account debit | **No app can read other apps' notifications** on iOS, and Shortcuts has no "notification received" trigger. The way is for the person to share with Cashly (text or a screenshot of the receipt/notification) through the share sheet | Depends on one tap from the person, but Cashly reads amount and merchant on its own |
| Bank statement | Spreadsheet/CSV import (already exists through Claude Code; comes into the app in phase 10) | Batch, after the fact |
| Open Finance | Contracted aggregator + backend (future phase, recurring cost) | Everything, automatic |

Conclusion: the Wallet automation covers most everyday purchases; the share sheet covers the rest without a server. Both feed the same **inbox**.

## Design

### Inbox (`Capture`)

Each payment becomes a **capture** before it becomes a transaction: amount, merchant, card, date, source (`wallet`, `share`, `manual`), suggestion (category, description, tags) and state (`pending`, `accepted`, `dismissed`). It lives in the app's database (SwiftData, schema V5), per profile, and syncs through iCloud like the rest.

- Capturing **does not require Cashly Pro** (the automation must not fail silently after the trial); **turning it into a transaction does**, like any write.
- An accepted capture becomes a settled transaction, without participants, and keeps the link so it does not duplicate if the same payment arrives twice (same amount, merchant and minute).

### Merchant memory (`MerchantMemory`)

For each normalized merchant (lowercase, no accents, no "*", numbers or card-machine suffixes), Cashly remembers the last category, description and tags used. The suggestion for a new capture comes from there; with no history, it falls back to the most used category of the month. Each accept reinforces the memory, so the second purchase at the same place already arrives ready.

### Intent `CaptureTransactionIntent`

Runs in the background, without opening the app: receives amount, merchant, card and date from Shortcuts (and, optionally, category, description and tags, which take precedence over the learned suggestion), stores the capture, computes the suggestion and schedules the notification. It is the intent the Wallet automation calls. The current intents (record expense, month summary, category balance, mark as paid) stay for Siri.

### Notification per capture

"R$ 32,90 em iFood" · "Sugestão: Delivery. Toque para classificar."

- Actions: the suggested category ("Delivery ✓"), two more frequent categories, "Outra…" (opens the app in the filled editor) and "Ignorar". The actions are registered again at every data change, with the profile's categories.
- With the device locked, notifications **stack** in Notification Center and each one resolves on its own; the actions that write require unlocking (`authenticationRequired`).
- The app icon shows the number of pending captures.

### Inside the app: "Para classificar"

- On the home screen, a card "3 gastos para classificar" above the summary; in Transações, a section at the top.
- `CaptureReviewScreen`: list with amount, merchant, card and date; each row shows the suggestion as a chip. Swiping right accepts the suggestion, left dismisses it; tapping opens the filled editor. An "Aceitar todas as sugestões" button when all have a suggestion, and a "one at a time" mode (carousel with the three buttons: accept, edit, dismiss) to go through the batch quickly.
- Dismissed captures disappear from the list, but stay for 30 days to undo.

### Share sheet (`CashlyShare`)

Extension that receives text and images from any app (bank receipt, screenshot of the notification, Pix). Reads amount, merchant and date on the device (text: expressions; image: Vision OCR), creates the capture and shows the same notification. No network, no server.

### Guide and Ajustes

- The "Registrar num toque" guide now teaches the automation with images, with the button that opens the Shortcuts app and the list of cards that count. It also explains sharing.
- Ajustes › Captura: notify on every capture (on), accept on its own when the suggestion comes from memory (off), and what to do with old captures.

## Stages

| Stage | Delivery |
| --- | --- |
| 9.2a | `Capture` + `MerchantMemory` domain, schema V5, repository and tests; `CaptureTransactionIntent`; notification per capture with actions; icon with counter — done on 2026-10-13 |
| 9.2b | "Para classificar": card on the home screen, section in Transações, `CaptureReviewScreen` with swiping, "accept all" and one-at-a-time mode; editor filled from the capture |
| 9.2c | "Registrar num toque" guide redone, Ajustes › Captura, new Siri phrases; `CashlyShare` (share sheet) with text reading and OCR |
| 9.2d | MCP tool to list/accept captures; "Para classificar" widget; Open Finance exploration (future phase) |

Out of scope because of platform limits: reading other apps' notifications, an automatic trigger for Pix/boleto/physical card without Apple Pay.
