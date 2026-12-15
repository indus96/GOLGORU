# Privacy policy

Golgoru (“the app”) does not store your asset data on our servers.
This page explains what the app handles, where it is kept, and what leaves the device.

> Last updated: 2026-12-15

## What the app handles

### Asset information

Account names, holdings, quantities, average costs, cash balances and target weights.

Depending on how you started, they are stored in one of these places.

| How you started | Where it is stored | Devices |
| --- | --- | --- |
| Sample | Not stored (example data) | All |
| Entered in the app | Your device's storage (on Apple devices also synced to your own iCloud; on Android, to your own Google Drive if you turn device sharing on) | All |
| Google Sheets link (up to 1.0) | Your own Google spreadsheet | iPhone · iPad · Mac |
| Portfolios you built (from 1.3.0) | Your device's storage (mirrored to your own iCloud on Apple devices) | All |

In every case, **nothing is stored on our servers.**

Device storage means the app-only area the platform provides — the app sandbox on Apple devices,
app-private storage on Android (other apps cannot read it, and it is excluded from device backups).

On Apple devices, a ledger entered with “enter my assets” also syncs to **your own iCloud** so your iPhone
and iPad can see it together. We cannot reach that area, and a device not signed in to iCloud does not sync.
On Android this happens **only if you turn device sharing on**, storing the ledger in your own Google Drive as
two files (`golgoru-ledger.json` — accounts and holdings; `golgoru-rebalancing.json` — rebalancing in progress).
It is off by default. The only permission the app asks for is `drive.file`, which lets it see **only the files it
created** — it cannot even tell whether other files in your Drive exist. We cannot reach those files.

### Portfolios you built (from 1.3.0)

A mix you have not bought (its name, holdings, weights and amount) is stored on the device **separately** from
your ledger. On Apple devices it is mirrored to your own iCloud so iPhone, iPad and Mac see the same list;
we cannot reach that area. On Android it stays on the device.

A **share link carries the portfolio after the `#`** in the address. URL fragments **are never sent to a server**,
so nothing is stored on our servers and nothing appears in access logs. It joins the other person's device only
when **they press save**.

### Budget (from 4.0)

Budget records (date, amount, category, memo) and your categories, budgets, repeating records and pockets are saved
**on your device**, one file per year. On Apple devices they also sync through **your own iCloud** (CloudKit private
database) so your iPhone, iPad and Mac show the same budget; the app provider cannot access it. Devices not signed in to
iCloud do not sync. On Android they sync only if you turn on Settings › Sync between devices (Google Drive) — as one file,
"골고루-가계부.json", in **your own Google Drive**, using the permission that sees only files this app created (`drive.file`).

- Budget records are **never sent to the app provider's servers, the AI briefing or the Community.**
- With **view sharing** (from 4.5, iPhone and Mac), your budget is visible only in **your own iCloud and to the people you invite**.
  It travels through Apple's CloudKit sharing, not the app provider's servers. Invited people can only view it (memos included),
  and you can remove someone or stop sharing at any time in Settings › Budget › View sharing. A budget shared with you is stored
  separately on your device and deleted when sharing ends.
- Importing a card-history screenshot sends no image — text is read on the device (Apple Vision on Apple devices, the on-device ML Kit model on Android),
  and the image is not stored.
- The budget shown in Sample mode is example data; edits made there live in a temporary folder and disappear when the app restarts.
- Settings › Budget › Export as CSV lets you take your records out as a file; you choose where it goes.

### Community

**Portfolios you post to the community are stored on our server (Cloudflare D1) and anyone can see them.** Only the
mix (holdings · weights), its name (up to 40 characters), the nickname the app gives you and the return curve go up —
never amounts or accounts.

- Up/down votes, reports and takes are stored with a random per-device value (hashed) so each device counts once.
  Who pressed what is never shown.
- For analysis we record **when a portfolio was viewed, posted, voted on, taken or reported** and the kind of client
  (app · mobile web · desktop web). These records carry no device value, so they cannot tell who did it.
- You can delete a post from the device that made it. Posts with enough reports are hidden from the list.

### Google account information

**Since 1.2.0 the public app has no Google sign-in.** The Google Sheets link was removed; what follows applies
to version 1.0.

Google sign-in was used only when you chose the Google Sheets link.
**The Android app has no sheet link** — it offers the sample and manual entry only, so the sheet material below
does not apply to Android.

The one place Android asks for a Google sign-in is **turning device sharing on**, and the permission requested
there is `https://www.googleapis.com/auth/drive.file` alone — it reads, creates and edits **only files the app
created**. It does not touch other files in your Drive and cannot list them. Leave sharing off and no sign-in happens.

- Permission requested: `https://www.googleapis.com/auth/spreadsheets.readonly`
  — it **only reads** the spreadsheet you point it at. It never edits or deletes.
- Purpose: reading your assets from your `App_Data_*` sheets to show them in the app.
- The access token is kept only in the device keychain and is never transmitted.
- The app does not list your Google Drive files. You enter the spreadsheet address yourself,
  so no file-search permission is needed.

Golgoru's use and transfer of information received from Google APIs adheres to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

### Broker API keys (3.0.0 only)

**This feature is gone from 3.0.1.** The Korea Investment & Securities balance connection in 3.0.0 was removed,
and 3.0.1 deletes any saved keys and account links on this device the first time it opens. Below is how 3.0.0
handled the keys.

- The app key, app secret and first 8 digits of the account number are stored **only on this device** —
  the keychain on Apple devices (Face ID or the device passcode to read it), encrypted with the Android Keystore
  on Android. They are not synced to iCloud or Google Drive.
- Balances are read **straight from the device to the broker's servers.** Nothing passes through our servers,
  and we never receive your keys, account number or balance.
- Broker APIs are used **for reading balances only.** The app never places orders.
- Updating to 3.0.1 deletes the keys from the device.

Holdings can also be entered by you or filled **from a screenshot of your brokerage app** — the text recognition
runs on the device, and the image never leaves it.

### Anonymous usage statistics (from 3.0)

To learn which screens get used and where people get stuck, the app sends an **anonymous usage log** to our
server (Cloudflare Workers · D1). No outside analytics SDK is used.

| What is sent | What is not |
| --- | --- |
| A random install ID made on first launch (stored on the server only as a hash), platform, app version | Name, email, advertising ID, device identifiers |
| The name and result of screens opened and features used (e.g. `tab.view` · `briefing.digest` · success/failure), counts | Amounts, holdings, quantities, account names or numbers, anything you typed |

- **Turn off “Send usage statistics” in Settings** and nothing more is sent; records not yet sent are discarded.
- The server rejects values that don't fit the expected shape (long text, amounts and so on).
- Records are kept for **one year**, then deleted automatically.
- The install ID disappears when you delete the app; a reinstall makes a new one that is not linked to the old records.

## AI assistant link (only if you turn it on)

If you turn on Settings › AI assistant link, the app creates a "Golgoru" folder and one "Golgoru AI summary" document in
**your own Google Drive** and rewrites that document whenever you open the app. If you have connected an AI assistant such as
Duet or Muse to your Drive, that assistant can read the document.

- Permission requested: `https://www.googleapis.com/auth/drive.file` — the app creates, edits and deletes **only files it made**. It cannot see your other Drive files.
  On Apple devices already signed in for Sheets, only this permission is added; otherwise this is the first sign-in.
- What the document holds: only the scope you pick.
  **Summary only** (default) — total assets, allocation by asset class, gap to target, month-end values, and budget totals by month and category.
  **Everything** — the summary plus value by account (by the names you gave them), holdings, and budget entries from the last 12 months (with memos).
- What it never holds: account numbers, broker keys, sign-in details. Runs of six or more digits in names or memos (account- or phone-number shapes) are masked down to their last four digits.
- The document goes straight from the app to your Google Drive. **It does not pass through Golgoru's servers**, and we cannot see it.
  Which assistant reads it depends on the Drive connection you set up in that assistant — its handling follows that service's own policy.
- Turning it off makes the app delete the document and the folder. The feature is not shown in Sample mode.

## What leaves the device

The app uses its own serverless functions (Cloudflare Workers) for prices and news.
What is sent is limited to this.

| Feature | What is sent | What is not |
| --- | --- | --- |
| Prices · charts | The holding symbol | Quantities, amounts, accounts |
| Market indicators | The indicator code only | Any asset information |
| News · reports · filings | Holding names and stock codes, search keywords | Quantities, amounts, accounts |
| ETF search · comparison (1.3.0) | The search term, the symbol | Amounts, weights, what you hold |
| Morning briefing (3.0) | Title · address · short excerpt of the articles or filings to summarize, names of your top holdings, the install ID | Quantities, amounts, accounts |
| Usage statistics (3.0) | The items in the “Anonymous usage statistics” table above | Amounts, holdings, accounts, anything you typed |

**Money figures are never sent to our servers.** As the table shows, what goes out is a symbol, a holding name, a search term or article details —
never your total, your position values or an account balance. Amounts, currency conversion and weights are all
calculated on the device.

**The exception is your own storage.** A ledger entered with “enter my assets” syncs to **your own iCloud** on
Apple devices, and to **your own Google Drive on Android if you turned device sharing on**, so your devices can
see it together. Both belong to your account and **we cannot reach them.** Without an iCloud sign-in, or with
device sharing off on Android, no sync happens.

**Asset information is never sent to an outside AI (LLM).** Diagnosis, goal suggestions and rebalancing maths are
all rule-based logic inside the app.

The app fetches news straight from Google News. **Only the morning briefing (3.0) uses AI** — to boil news,
filings and reports on your holdings down to three lines, it sends each article's title, address and a short excerpt to our
server, which summarizes it with Cloudflare Workers AI. The overall summary also carries the **names** of your top
holdings (never quantities or amounts).

- The holding names and article addresses in a request are **not stored** once the summary is made.
- The resulting **article summaries** are kept for **30 days**, keyed by a hash of the article address, so the same
  article isn't summarized again for someone else — who asked is not recorded.
- To count the free allowance, **a hash of the install ID, the date and a request count** are kept for **7 days**.

**App integrity check (from 3.1.1)** — so the briefing allowance is used only by the genuine Golgoru app, the app
proves it is the real app on a normal device with the operating system's check (Apple App Attest · Google Play
Integrity). Apple and Google check the device and app; our server receives only the result.

- What our server keeps: **a hash of the install ID, the platform, the check method, the first and last check
  time**, and on Apple devices the check's **public key** (it does not identify the device). Deleted after a year
  without a check.
- No asset information, holdings or amounts are used in the check.
- Requests without a passed check may have their allowance counted by **a hash of the IP address** (kept 7 days,
  like the allowance above).

**Importing holdings from a screenshot does not transmit the image either.** Reading the text from what you
pasted is done by the operating system on the device (Apple Vision). The image is discarded as soon as it is
read and never stored.

### Website (golgoru.app) visits

The website and blog count only **how many times each page was opened** and **which site (domain) the visit came from**, as daily totals.
No cookies, advertising IDs or device IDs are used, and IP addresses and browser details are not stored (they are only checked to filter out bots).
This has nothing to do with the asset data inside the app.

## Keeping and deleting

- Data on the device sits in the app-only area, where other apps cannot read it.
  Apple devices apply file protection, so it is unreadable while the device is locked;
  Android keeps it in app-private storage and excludes it from device backups.
- Settings can delete the local cache and the ledger you entered.
- The only things kept on our server are the anonymous usage log (one year), allowance counts (7 days), article
  summaries (30 days) and app integrity check records (a year after the last check), deleted automatically every day once their time is up. The install ID is stored only as a
  hash and cannot identify you.
- Deleting the app deletes everything it stored on the device.
- Disconnecting the Google Sheets link (Apple devices only) removes the stored token from the keychain.
  The sheet itself is yours, so the app does not delete it.
- Turning off AI assistant link deletes the "Golgoru AI summary" document and folder the app made.
- You can revoke the app's access at any time on the
  [Google account permissions page](https://myaccount.google.com/permissions).

## Sharing with third parties

We do not sell or pass your asset information or Google account information to third parties.
The app collects no advertising identifier and carries no analytics SDK. The anonymous usage statistics and
briefing summaries in 3.0 are handled only on servers we run (Cloudflare) — Cloudflare sees your IP address while
handling a request, but we do not store the address itself (only the hash from the app integrity check, for 7 days).
The app integrity check itself is handled by Apple's and Google's operating-system services.

## Children's privacy

The app is not directed at children under 14 and does not knowingly collect their personal information.

## Investment notice

The analysis and suggestions the app provides are for reference only — they are not investment advice or a
recommendation. Every investment decision, and its outcome, is yours.

## Contact

indus96@gmail.com

## Changes

If this policy changes, the last-updated date on this page is updated, and important changes are announced
inside the app.
