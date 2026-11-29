# Decisions

The ledger of every decision made, across the documents that recorded them. One line each: the
date · the decision · who made it · where it is enforced (a rule id in bold where it became one)
· where it was recorded. Two levels: a group, then a subcategory with one line on what belongs
in it, so a line has one home. Newest last within a subcategory; a decision that replaced an
earlier one says so, and the earlier line stays with "superseded". Made decisions only: the open
ones are `BUILD_PLAN.md`'s unchecked Decisions. First consolidated by hand on 2026-11-03
(`docs/MEMORY.md`, the first dream) from `BUILD_PLAN.md`, `CLAUDE.md`, the documents' Decisions
sections, `pnw_mvp_v2`'s durable decisions and the progress log; from then on, a decision made in
a session is appended here in the same pull request.

## Product

### Scope and positioning
What Hewn is and isn't, and how it's described.

- 2026-10-13 · Hewn is a clean-room rebuild of QuickBooks Advanced's function (minus AI and support) on the PNW payroll stack; never its screens, icons, text or layouts · Joshua · `CLAUDE.md`, `docs/DESIGN_BRIEF.md` · BUILD_PLAN
- 2026-10-13 · Greenlight for Phase 0 · Joshua · BUILD_PLAN · BUILD_PLAN Decisions
- 2026-10-16 · Marketing says "no monthly subscription", never "free" · Joshua · `apps/site` · BUILD_PLAN Decisions
- 2026-10-25 · Feed, reconcile, seal replaces `gl_core.aleo`: the chain is the bank feed, the vault is the books, a closed period's root is anchored through `payroll_audit_log`; a period-status program comes later as new Leo · Joshua · Phase 1 criteria, `docs/AUDIT_DESIGN.md` · BUILD_PLAN Decisions, `progress/2026-10/2026-10-25.md`
- 2026-11-05 · A technical paper, not a whitepaper (no token), kept in the repository as `docs/PAPER.md` and served at hewnaccounting.com/paper on the marketing site, with a PDF; it explains twin-curve math with everything that uses it · Joshua · `docs/PAPER.md` · `progress/2026-11/2026-11-05.md`
- 2026-11-09 · *Out of the Basement*, Joshua's own account of building Hewn, is published by Hewn itself (SocArXiv's AI policy rules out text generated verbatim): its wording is his and stays exactly as in the draft, under CC BY-NC-ND 4.0, with a PDF; it lives in the app at `/out-of-the-basement`, public and linked from the front page, since the marketing site isn't deployed (hewnaccounting.com and www both serve the app) and is left for later; it is not called a preprint draft · Joshua · `apps/business/src/paper/basement.test.ts`, `apps/business/src/app/out-of-the-basement/page.tsx` · `progress/2026-11/2026-11-09.md`

### Modes and the way in
Which mode the app runs in, and what a person needs to get in.

- 2026-10-13 · Default mode on first launch: fiat; anchored and settled are opt-in upgrades; fiat is the primary product and the chain rails optional adapters · Joshua · superseded (below) · BUILD_PLAN Decisions
- 2026-10-15 · A wallet is required to get in: setup links a Shield account and registers a name (replaces "fiat first") · Joshua · **INV-13**, `books/setup.ts` · `CLAUDE.md`
- 2026-10-19 · Three ways in to Shield: the extension, Shield's own browser, a plain phone browser over Shield's relay; an installable Android app (Capacitor around the same code) is the third route in a wrapper; the static bundle (`build:static`) is step one · Joshua · `packages/wallet/README.md` · BUILD_PLAN Decisions
- 2026-11-03 · The app runs on Aleo: a Shield account is required to use it at all; money moves through it and closed periods anchor there; fiat bookkeeping is a bonus for what happens off chain, never the way in. Supersedes the 2026-10-13 default · Joshua · `CLAUDE.md` (What this is), BUILD_PLAN Scope · this session
- 2026-10-19 · Mode upgrades are one-way, show exactly what goes on chain, and take a second wallet signature after a review screen · Joshua · **INV-19** · `CLAUDE.md`

### Name, brand and licence
The product's name, where its brand lives, and the licence.

- 2026-10-14 · The product is **Hewn**, hewnaccounting.com; the app at www.hewnaccounting.com while app.hewnaccounting.com doesn't resolve (2026-10-21); the name, tagline, colours and asset paths live only in `packages/brand` · Joshua · `packages/brand` · BUILD_PLAN Decisions
- 2026-10-15 · Licence AGPL-3.0-only, here and in `pnw_mvp_v2`; the Hewn name and logo are not licensed; the app and the site link to the source · Joshua · `LICENSE`, `BRAND.sourceUrl` · `CLAUDE.md`
- 2026-11-07 · Stay on AGPL-3.0 rather than a stricter source-available licence: it already stops a changed copy being closed, including as a hosted service, and the grant proposal and the positioning rely on Hewn being open source. Tighten around it instead: a copyright notice, an attribution term, a trademark, a contributor agreement, a commercial licence · Joshua · `LICENSING.md` · `progress/2026-11/2026-11-07.md`
- 2026-11-07 · Copyright is Joshua Daniel Day's, personally (`NOTICE`, © 2025-2026, the line README already carried); one additional term under AGPL section 7(b): every copy keeps "Hewn by Joshua Day", linked to the repository, where its users can see it, from `CREDIT` in `packages/brand` (a fork changes `BRAND`, never `CREDIT`); Hewn shows it in the small print of every screen and the site's footer · Joshua · `LICENSING.md`, `apps/business/src/legal/legal.test.ts` · `progress/2026-11/2026-11-07.md`
- 2026-11-07 · Dual licence: AGPL for everyone, and a commercial licence from Joshua Day (hewnsupport@gmail.com) for a closed or proprietary product built on Hewn or its Leo programs; contributions come in under a contributor licence agreement so the commercial licence can cover them; "Hewn" is marked ™ and to be registered at the USPTO by Joshua as an individual (intent-to-use, classes 9 and 42); a lawyer's review of the legal texts is planned · Joshua · `LICENSING.md`, `NOTICE` · `progress/2026-11/2026-11-07.md`
- 2026-11-07 · The contributor licence agreement (`CLA.md`): contributors keep their copyright and grant Joshua a broad licence including sublicensing under proprietary terms, plus a patent licence; every contribution stays available under the AGPL; AI-written parts are reviewed and submitted as the contributor's own; Washington law; agreed once through CLA Assistant on the first pull request · Joshua · `CLA.md`, `CONTRIBUTING.md` · `progress/2026-11/2026-11-07.md`

### Repository and stack
How the code is laid out and what it runs on.

- 2026-10-13 · Monorepo: `apps/business` and `packages/`; the worker side lives inside `apps/business` as a second kind of account; the Leo programs stay in `pnw_mvp_v2`, attached as a submodule · Joshua · repo layout · BUILD_PLAN Decisions
- 2026-10-13 · Tax engine in TypeScript only; the Julia service retired · Joshua · `packages/tax-engine`, `archive/README.md` · BUILD_PLAN Decisions
- 2026-10-13 · Shield is the only supported wallet; Puzzle, Leo, Fox and Soter adaptors removed · Joshua · `packages/wallet` · BUILD_PLAN Decisions
- 2026-10-21 · `@types/node` follows the Node that runs the code (22); Dependabot skips its major bumps · Joshua · `.github/dependabot.yml` · `progress/2026-10/2026-10-21.md`
- 2026-10-25 · Superseded designs move from `BUILD_PLAN.md` to `docs/` with a status; known facts live in the README of what they describe · Joshua · `docs/README.md` · `progress/2026-10/2026-10-25.md`
- 2026-11-08 · Dependency moves follow the order in `docs/ALEO_CONSTRAINTS.md` §2b, one small pull request each, on Joshua's go: `@provablehq/sdk` 0.13.0 (2026-11-07), then the five Shield adapter packages at 1.5.0 / 1.3.0 / 1.6.0, pinned exactly; the three `REJECTED` status sets also treat `aborted`, `expired`, `cancelled` and `refunded` as failures · Joshua · `apps/business/package.json`, `chain/work/execute.ts` · `progress/2026-11/2026-11-07.md`, `progress/2026-11/2026-11-08.md`
- 2026-11-25 · The hardened native client is the long-term direction: Rust on GPUI with snarkVM, cleaner and safer than a web engine, and Provable's stack is Rust; its first piece is the native verifier (`apps/native`). GPUI comes through gpui-kit (Longbridge, Apache-2.0, in production in Longbridge Pro) and its `gpui-pre` crates.io snapshots of Zed's GPUI, not from crates.io's `gpui` (0.2.2, October 2025) nor from Zed's repository directly: held to the seven-day rule, and verified file by file against Zed's repository at the commit each snapshot names, because one maintainer (crates.io user `huacnlee`) publishes both. The Tauri desktop app stays the nearer-term installable app · Joshua · `apps/native/README.md`, `apps/native/scripts/check_gpui_source.py`, `.github/workflows/native.yml` · `docs/HOSTING.md`, `progress/2026-11/2026-11-25.md`
- 2026-11-25 · The seven files the `gpui-pre` 0.3.12 snapshots change from Zed's source are accepted as reviewed (the macros routed through gpui-kit, including an 87-line token-rewriting module by gpui-pre's maintainer; wgpu 30.0.1 from crates.io; the Apple build script's vendored path): each pinned by the SHA-256 of both sides, so the source check still fails on any other or changed difference, and a new or changed patch needs Joshua's approval again · Joshua · `apps/native/gpui_patches.toml`, `apps/native/scripts/check_gpui_source.py` · `apps/native/README.md`, `progress/2026-11/2026-11-25.md`

## Users
- 2026-11-05 · Hewn adopts Veil (Provable's viem-style toolkit), and Shield stays the only wallet: Veil's provider is narrowed to Shield, and another wallet comes only after it is checked against what Hewn relies on. The order: tests and CI first (a local devnode, typed bindings from codegen), then generated decoders in place of the hand parsers, then the reads Hewn lacks; the app never imports Veil's local-key package · Joshua · `docs/VEIL.md` · `progress/2026-11/2026-11-05.md`
- 2026-11-07 · Veil is for reading and uniformity, not for moving money: Hewn reads its own records (letters, agreements) through code generated from each program's ABI, built by Leo 4.0.0 as the deployed bytecode was and checked against it, never hand-edited; Veil never signs, sends or builds a transaction, and every write stays in Shield with its auditable trail. A Veil transaction path would be considered only if it fits every other interaction, breaks nothing and keeps that trail, and most likely Veil is never used for transactions · Joshua · **INV-11**, `scripts/check_signing_path.py` rules 7 and 8, `apps/business/src/chain/generated/generated.test.ts` · `progress/2026-11/2026-11-07.md`

### Accounts
What an account is, and how many a wallet or a username may hold.

- 2026-10-15 · One kind of account per Shield account: a wallet holding a business's name can't hold a person's account, and the reverse (business and personal money never share a wallet) · Joshua · **INV-15**, `chain/account_kind.ts` · BUILD_PLAN Decisions, `CLAUDE.md`
- 2026-10-26 · One username holds a business, or a person's worker and customer accounts, never a business with either; a person's worker and customer accounts may share a wallet; older business + worker pairs keep opening · Joshua · `books/account.ts` · BUILD_PLAN Decisions
- 2026-10-26 · No cards for clients: a customer account gets no card or land · Joshua · `packages/art` · `progress/2026-10/2026-10-26.md`

### Names
Registered names, who may be found by one, and names on mainnet.

- 2026-10-15 · Every account is on the registry: setup registers a `name.hewn` (a worker also creates the profile behind it; a customer uses the person's name if the wallet has one) · Joshua · **INV-13** · `CLAUDE.md`
- 2026-10-15 · Mainnet names live under the Aleo Name Service as the `hewn` TLD: free tier a random public name, paid tier a chosen name priced by length · Joshua · `docs/MAINNET_NAMES.md` · BUILD_PLAN Decisions
- 2026-10-22 · Team members, customers and vendors are added only by their registered name, shown only when its hash checks out (fix 4 of the security review) · Joshua · **INV-14** · `progress/2026-10/2026-10-22.md`

### Login and passphrases
How a person gets in, and what a passphrase must be.

- 2026-10-20 · New passphrases: at least 12 characters with a letter and a space or symbol, common passwords refused, a strength meter, a five-word suggestion · Joshua · `packages/vault/src/passphrase.ts` · BUILD_PLAN Decisions
- 2026-10-21 · Usernames replace emails to log in (nothing is ever sent to an email); an email is still a valid username, so older accounts open unchanged · Joshua · `books/account.ts` · BUILD_PLAN Decisions
- 2026-10-15 · "Stay logged in" keeps only the open data key, non-extractable, for at most 24 hours, forgotten on Log out · Joshua · **INV-08**, `@pnw/vault` · `CLAUDE.md`
- 2026-11-11 · "Stay logged in" is off by default and asked wherever books are opened (log in, setup, restoring a file or from the account), with what it does said beside the tick box; it was ticked by default since 2026-10-15, and setup and restore switched it on unasked · Joshua · **INV-08**, `books/StayChoice.tsx`, `books/stay_choice.test.ts` · `progress/2026-11/2026-11-11.md`
- 2026-11-14 · Log out deletes the remembered login, reads back that it is gone and says so on the front page when the device still remembers it (asking to close the site's other tabs); a recovery-key reset, and a backup restored with the recovery key, writes the books again under the same cross-tab lock as every save, so an older tab's save is refused · the security review; Joshua (kept the recovery-key restore change, 2026-11-15; approved #349) · **INV-08**, `@pnw/vault` `store.ts`, `books/vault_write.ts`, `books/FrontPage.tsx` · `progress/2026-11/2026-11-14.md`, `progress/2026-11/2026-11-15.md`
- 2026-11-15 · The idle lock keeps the time of the last activity and checks it when the page wakes; a finished step of a pay run, a paystub letter or a backup page counts as activity once its write has settled, and an approval left open in Shield does not · the security review; Joshua (approved #350) · `books/idle_lock.ts`, `books/idle_lock.test.ts` · `progress/2026-11/2026-11-14.md`, `progress/2026-11/2026-11-15.md`

### Recovery
What happens when a passphrase or an account is lost.

- 2026-10-24 · A lost passphrase is replaced only with the account's recovery key, made in Settings; there is no server account to reset through · Joshua · **INV-09**, `@pnw/vault` `addRecovery` · `CLAUDE.md`
- 2026-10-20 · Account recovery after a takeover (a recovery code, moving a name to a new wallet) is parked for more thought · Joshua · open · BUILD_PLAN Decisions

## Privacy and keys

### The privacy floor and its exceptions
What may never be public, and the exceptions Joshua has allowed.

- 2026-10-13 · Anything tied to an individual is private in every mode and can never be made public; no private data on any server; public mappings hold only hashes, commitments and heights · Joshua · **INV-01**, **INV-02**, **INV-03** · `CLAUDE.md`
- 2026-03-02 · No cumulative counters in public mappings: they leak wages by difference; audit anchors are hash-only (inherited from PNW) · Joshua · **INV-23**, `check_layer1_public_leakage_guards.py` · `pnw_mvp_v2` `CLAUDE.md`
- 2026-10-19 · The one server-side exception: two traction totals per country, decided on the device, no dates, addresses or ids · Joshua · **INV-05**, `api/traction/counts.ts` · `CLAUDE.md`
- 2026-10-22 · Who works for whom stays off the public chain (from the security review): `employer_agreement_v5` authorises without a public ownership check · Joshua · `chain/agreement_programs.ts` · BUILD_PLAN Decisions
- 2026-10-30 · While on testnet the traction map shows every country with a visitor; the floor of 5 returns before mainnet · Joshua · **INV-05** · `CLAUDE.md`

### Keys in the app
Which keys the app may hold, and how.

- 2026-10-13 · Never commit or print private keys, view keys, `.env` files or seed phrases · Joshua · **INV-06**, `check_secrets.py` · `CLAUDE.md`
- 2026-10-15 · The vault key comes from the unlock secret (username + passphrase, PBKDF2-SHA256 600k rounds) and only wraps a random AES-256-GCM data key, never stored in plaintext, never leaving the vault module · Joshua · **INV-07**, `@pnw/vault` · `CLAUDE.md`
- 2026-10-26 · A business's own view key may be kept inside its encrypted books to read its incoming private payments; never sent, logged or shown back, never in the letters backup · Joshua · **INV-06** exception, `books/view_key.ts`, T20 · `CLAUDE.md`

### Storage and backups
Where the books live on the device, and how they are backed up.

- 2026-10-13 · localStorage is not a book of record; durable data goes in the encrypted IndexedDB vault · Joshua · **INV-10**, `check_browser_storage.py` · `CLAUDE.md`
- 2026-10-22 · Backups asking for more PBKDF2 rounds than the app writes are refused (hardening B) · Joshua · `@pnw/vault` · BUILD_PLAN Decisions
- 2026-10-26 · Backups of the books on chain as letters: a new chain at half a snapshot of changes or after 12; asked for weekly, after each pay run and at each close; the cost shown first · Joshua · `docs/CHAIN_BACKUP.md` · its Decisions
- 2026-10-26 · A plain download counts as a backup only once the person confirms it saved; the share sheet counts at once · Joshua · `books/backup_reminder.ts` · `progress/2026-10/2026-10-26.md`
- 2026-10-27 · On testnet the on-chain backup must be sent with a public fee; the app says so · Joshua · `chain/ChainBackup.tsx` · `progress/2026-10/2026-10-27.md`
- 2026-11-08 · A backup or period-proof file is shared as plain text (`.txt` appended, contents unchanged) and a share the browser refuses falls back to a download followed by the "Did the file save?" check; the pickers take `.txt` too · Joshua · `books/save_file.ts` · `progress/2026-11/2026-11-08.md`
- 2026-11-08 · Find my books over the relay keeps a remembered pairing (the account Shield gave this browser within 12 hours; the passphrase protects the books) and opens Shield from the tap only when it is away, starting a fresh connect when it is asleep; both approvals (connect, then the search) stay rather than one trip · Joshua (option A; both approvals kept) · `chain/chain_restore.ts`, `chain/shield_route.ts` · `progress/2026-11/2026-11-08.md`
- 2026-11-17 · The Cache API is allowed in one place only: the update worker, for the app's own signed release files; cookies stay out and web storage stays at its five flags · Joshua (approved #374) · **INV-10**, `scripts/check_browser_storage.py`, `apps/business/src/updates/worker.js` · `docs/INVARIANTS.md`, the merge message of #374

## The chain

### Programs and versions
Deploying, upgrading, archiving and testing the Leo programs.

- 2026-02-27 · Adapters are the only execution boundary; workflows and routers only plan (inherited from PNW) · Joshua · `packages/pnw-adapter` · `pnw_mvp_v2` `CLAUDE.md`
- 2026-10-13 · The wallet is the only signing path for new code; the CLI adapter is legacy; the `coordinator` package that carried it is gone (2026-10-14) · Joshua · **INV-11**, `check_signing_path.py` · BUILD_PLAN Decisions
- 2026-10-13 · Deployed programs are immutable: a change is a new version with a migration note; the manifest is the source of truth; any new or changed Leo is flagged first and ships with negative tests · Joshua · **INV-20**, **INV-22** · `CLAUDE.md`
- 2026-10-15 · Open registration: `pnw_name_registrar_v5` edition 1 and `employer_agreement_v4` edition 2 add free, licence-free paths; the gated originals stay unchanged · Joshua · the chain · `pnw_mvp_v2` `CLAUDE.md`
- 2026-10-20 · Superseded versions move unchanged to `src/<layer>/archive/` with a row in its README; every live program carries a README · Joshua · **INV-21**, `pnw_mvp_v2` `scripts/check_archive.py` · `pnw_mvp_v2` `CLAUDE.md`
- 2026-10-24 · The agreement program packs its byte fields on mainnet (`[u128; n]`, the way `hyperlane-aleo` does); v5 stays as deployed on testnet · Joshua · `@pnw/records` `packed` · BUILD_PLAN Decisions
- 2026-10-25 · `hewn_credentials_v1` and `hewn_cards_v1` deployed: credentials as two private records with a public commitment; one card entry per name, bound to the name · Joshua · the chain · `pnw_mvp_v2` `CLAUDE.md`
- 2026-11-08 · Phase 2's three-worker payroll run is rehearsed on a local Aleo node before the testnet run: the USDCx stand-in in `pnw_mvp_v2` is rewritten to the deployed program's shape (option A, 2026-11-07), and the rehearsal runs Hewn's own payroll and rail code in CI; the testnet run still waits on the phones · Joshua · `apps/business/test/devnode/payroll.devnode.test.ts` · `progress/2026-11/2026-11-08.md`
- 2026-11-11 · The app pins the edition of each upgradable (`@admin`) program it was made for and sends nothing to Shield when the network's edition differs or can't be read; the manifest records every program's edition and the hash of its text on chain, compared with the chain on every pull request and daily; a planned upgrade takes three steps (list both editions and release, upgrade, drop the old edition) · Joshua (approved #337) · **INV-20**, `@pnw/config` `EDITIONS`, `chain/editions.ts`, `packages/config/src/programs.test.ts`, `pnw_mvp_v2` `scripts/check_chain.py` · `docs/THREAT_MODEL.md` T21, `progress/2026-11/2026-11-11.md`
- 2026-11-12 · Under it: the edition check asks the network at every send and keeps no answer (it kept a good one for ten minutes, which left a second send unchecked), gives up on an explorer that hasn't answered in ten seconds and sends nothing, and pins the stablecoin and the programs it imports too (`EXTERNAL_EDITIONS`, with `OUR_EDITIONS` in `EDITIONS`), so an issuer's upgrade stops payments here until a release lists the new edition; still open: an upgrade in the seconds between the check and the network, and the daily chain watch reading the stablecoin · the security review; Joshua (approved #344) · **INV-20**, `chain/editions.ts`, `chain/editions.test.ts`, `@pnw/config` `EXTERNAL_EDITIONS`, `packages/config/src/programs.test.ts` · `docs/THREAT_MODEL.md` T21, `progress/2026-11/2026-11-12.md`
- 2026-11-14 · The list of programs the app asks Shield to allow at connect is `credits.aleo` plus every program in the config but the legacy group, each after its imports, as one module constant; a test fails when the two differ; a refusal for a program not asked for is rethrown with what to do (disconnect the site in Shield, connect again) · Joshua (approved #346) · `packages/wallet/src/wallet-provider.tsx` `WALLET_PROGRAMS`, `packages/wallet/src/wallet-provider.test.ts`, `chain/shield_route.ts` `rethrowSendError` · `progress/2026-11/2026-11-14.md`

### Fees
Who pays network fees and how.

- 2026-10-16 · Network fees are paid privately by default, for everything; only names and job postings are public; never a silent fallback to a public fee: short of private ALEO the app stops and offers to move some · Joshua · `@pnw/wallet` `fee_mode.ts` · BUILD_PLAN Decisions
- 2026-10-27 · On testnet Shield covers the fee publicly and a private fee fails; the app notes it where it matters (backups) · Joshua · `chain/ChainBackup.tsx` · `progress/2026-10/2026-10-27.md`

### Letters and records
How anything between two people travels.

- 2026-10-14 · Hewn pays with one private USDCx transfer per worker and sends the paystub as a letter; `payroll_core_v2`, the receipts and per-payment anchors stay deployed, unused · Joshua · `packages/rail` · `pnw_mvp_v2` `CLAUDE.md`
- 2026-10-16 · Letters are records on chain; the chain is the mailbox (`hewn_letters_v2` with `send_many`, 2026-10-18) · Joshua · `docs/LETTERS.md` · BUILD_PLAN Decisions
- 2026-10-19 · The Mailbox page is retired: Messages is the line of communication; offers under Jobs, hours under Payroll, a paystub's delivery on its paycheck · Joshua · the app's navigation · BUILD_PLAN Decisions
- 2026-10-22 · Every letter is checked against its sender; a registered name is shown only when its hash checks out; a payment is never made twice on an unknown outcome (security review fixes 1 to 5) · Joshua · `chain/letters.ts`, `packages/rail` · `progress/2026-10/2026-10-22.md`
- 2026-10-22 · Layer 2 never moves funds; no pooled custody · Joshua · **INV-24**, `check_layer2_moves_no_funds.py` · `pnw_mvp_v2` `CLAUDE.md`

### Agreements
The agreement between a business and a person, on chain.

- 2026-10-20 · The DAO's agreement copy and powers stay on testnet; on mainnet agreements carry neither, and job board fees go to Hewn's wallet · Joshua · `employer_agreement_v5` · BUILD_PLAN Decisions
- 2026-10-24 · `employer_agreement_v5` deployed: two parties, the key halves in the records, no public link between the parties, a pair tag for other programs, a private end reason; the app switched 2026-10-25, v4 still read · Joshua · `chain/agreement_programs.ts` · `pnw_mvp_v2` `CLAUDE.md`

## Work

### Hiring and offers
How an offer is made and what it carries.

- 2026-10-16 · Hiring starts with the offer, sent to anyone by their registered name; they join the team when they accept; team members never paid can be removed · Joshua · `chain/offer.ts` · BUILD_PLAN Decisions
- 2026-10-16 · Offers carry no files; the letter is one box of up to 20,000 characters; pay, employment type, hours a week and start date are their own negotiable boxes · Joshua · `chain/OfferPanel.tsx` · BUILD_PLAN Decisions
- 2026-10-19 · The work week is part of an offer's terms (start day, time zone, overtime, longest shift), not negotiated; location at clock-in not built · Joshua · `books/work_week.ts` · BUILD_PLAN Decisions
- 2026-11-11 · An offer shows a business's name only when the registry says the account that sent the offer owns it; otherwise the account is shown with a line saying why, and Accept stays off; a name stored before that the sender doesn't own is dropped · Joshua (approved #338) · `chain/work/employer_name.ts`, `chain/work/Offers.tsx`, `books/work.ts` `forgetEmployerName` · `docs/THREAT_MODEL.md` T16, `progress/2026-11/2026-11-11.md`

### Payroll and hours
Running payroll and recording hours.

- 2026-10-22 · Pay runs pay only people who accepted (fix 5 of the security review) · Joshua · `packages/rail` · `progress/2026-10/2026-10-22.md`
- 2026-11-04 · The double-pay item in `pnw_mvp_v2`'s archived `NOTES.md` is closed: the four-step flow it described is gone, and Hewn's own guard (never pay twice on an unknown outcome, 2026-10-22) is tested · Joshua · `packages/payroll/src/settlement.test.ts` (`checkDoublePay`) · `progress/2026-11/2026-11-04.md`
- 2026-11-05 · Payroll compliance plan: the IRS's own withholding method with verified, dated tables updated only through review; a real W-4 the worker fills in and signs (drawn with a finger, then in Shield), sent sealed under the pair's key; Social Security numbers collected behind layered locks; state rules follow where the work is done and fill in each agreement, the West first from Washington, Oregon and Idaho; the I-9 after the W-4; zPass to explore · Joshua · `docs/PAYROLL_COMPLIANCE.md` · `progress/2026-11/2026-11-05.md`
- 2026-11-05 · zPass explored: it fits a verified-person mark, age and sanctions proofs, not the I-9's document check yet; its SDK signs with a pasted key, so Hewn would carry the pattern in its own Leo program, signed in Shield; next, questions to the zPass team and the employer as issuer after the I-9 (to decide) · Joshua asked · `docs/ZPASS.md` · `progress/2026-11/2026-11-05.md`
- 2026-11-15 · Each person is paid for their own pay period, starting the day after the last day any of their paychecks covers: one run per distinct period, all on one pay date; a period is due when it ends on or before the pay date and the next is offered unticked; twice a month is the 1st to the 15th and the 16th to the end, monthly the calendar month, short leftovers fold; a new hire on weekly or two-weekly pay joins their teammates' period, paid from their start date; missed periods are caught up one paycheck each, at most 12 listed, those ended more than 31 days ago unticked; days already paid are left out; a failed rail paycheck is paid only by its own Retry (replacing it in a later payroll may come later); salary prorated by calendar days and a "Pay starts" date come later; nothing new is stored and no Leo program changes; the IRS treatment of late-paycheck withholding is checked on irs.gov before mainnet · Joshua · `packages/payroll/src/pay_periods.ts` (the period rules, built 2026-11-16, #363; the rest is the plan's open pull requests) · `docs/PAY_PERIODS.md` Decided
- 2026-11-14 · Money guards on a pay run: the pay queue reads the stablecoin's freeze list from the mappings the deployed program has and sends nothing unless the root it built is the chain's; the zero address and the address of every program in the config are refused as a payee, in both directory lookups, when linking a team member and in Import team; the double-pay check counts overlapping pay periods and `postPayRun` enforces it · the security review; Joshua (approved #347) · `packages/rail/src/exclusion.ts`, `packages/config/src/programs.ts`, `chain/directory.ts`, `packages/payroll/src/payroll.ts` (`checkDoublePay`) · `progress/2026-11/2026-11-14.md`, `progress/2026-11/2026-11-15.md`
- 2026-11-15 · Paying once, under the line of 2026-10-22: a run pays one person at a time, each payment from what the last one left, and the first that doesn't settle ends the run there; no call names a fee to Shield; a payment reads Failed only on an answer that means nothing moved, and anything else (a Shield "failed" included) is looked for in the account's own transfers before it reads Not confirmed, Not seen on chain yet or Not paid; the automatic second ask within a run stays, only when the record the payment was spending went into something that isn't a payment to the person, at most three asks; when two devices note one person for one period at different amounts, the first note's amount is paid; a stopped run whose change was spent is finished by paying that person in Shield (a note naming the new record may follow as its own pull request); paying once across devices (#357) is held until each person's own pay period lands · Joshua (in session; approved #348, #355, #356 and #359) · `packages/rail/src/queue.ts`, `chain/sent_payment.ts` · `docs/THREAT_MODEL.md` T5, `progress/2026-11/2026-11-15.md`

### Messages and conversations
Who can read what in a conversation, and how people are confirmed.

- 2026-10-20 · A Report button on received messages: a harassment report tells the sender nothing, other categories tell them · Joshua · `docs/LETTERS.md` "Reports" · BUILD_PLAN Decisions
- 2026-10-23 · Coworkers are confirmed by the registered name the chain says owns their account (the twin-curve way); the 30-digit code stays as a second check · Joshua · `docs/TWIN_CURVE_CONVERSATIONS.md` · BUILD_PLAN Decisions
- 2026-10-23 · The business ↔ team member conversation moves to a P-256 handshake; the agreement stays the first lock; backups on chain only when both agree · Joshua · `packages/handshake` · `docs/TWIN_CURVE_CONVERSATIONS.md`
- 2026-11-09 · The name "twin-curve math" stays, and the technical paper says what it is not: Dual_EC_DRBG is a generator on two fixed points of one curve, twin-curve math is two standard constructions on two curves (Aleo's record encryption, and ECDH on P-256 with HKDF-SHA256), every key made on the device; X25519 in place of P-256 is open for later and would be a Leo change (INV-22), since `employer_agreement_v5` carries the public halves · Joshua · `docs/PAPER.md` §4, `chain/coworkers.ts` · `progress/2026-11/2026-11-09.md`
- 2026-11-11 · An id names one message for good: a message from the other side under an id already in the thread changes nothing, and its slot is still used up; only this side's own write replaces a message · Joshua (approved #334) · `books/thread.ts` `addToThread`, `validateThread`, `chain/thread.ts` `readThread` · `docs/THREAT_MODEL.md` T16, `progress/2026-11/2026-11-11.md`
- 2026-11-11 · A conversation is ordered by this device's clock, not the sender's: mine when I sent it, theirs when it arrived here, a restore rebuilt from the written times in slot order; this replaces the earlier plan to put a fingerprint of what was answered into each answer, and no message format changed · Joshua (approved #336) · `books/thread_order.ts`, `chain/conversation_backup.ts` `restoreHistory` · `docs/THREAT_MODEL.md` T16, `progress/2026-11/2026-11-11.md`
- 2026-11-28 · A conversation's pair key moves from P-256 alone to three layers: P-256, ML-KEM-1024 (FIPS 203) and an optional out-of-band secret of at least 256 bits, in a versioned format with HQC's id reserved; the responder encapsulates, HKDF-SHA256 combines every secret over the whole transcript; `@noble/post-quantum` 0.7.1 for ML-KEM; version 1 pairs stay as they are; the core first, the wiring in later pull requests · Joshua (in session) · `packages/pair-keys` · `progress/2026-11/2026-11-28.md`
- 2026-11-28 · The responder's answer carries only what it uses, its P-256 point and one ciphertext per KEM, never a KEM key of its own (an answer that carries one is refused), and the transcript binds the half and the answer whole, each in its role; an initiator's KEM keys open one answer (a pending pair key is spent by its first `complete`, its secret bytes zeroed), against attacks that need many ciphertexts per key; id `0x05` is reserved for HQC as published in FIPS 207, `0x03` stays reserved for today's HQC (its own package) · Joshua (in session) · `packages/pair-keys` `PendingPairV2`, `answerPairV2` · `progress/2026-11/2026-11-28.md`

### Customers
Customers as accounts, their portal, bills and reviews.

- 2026-10-23 · Customers as their own accounts with a portal; posting a request free for now; businesses opt into a directory by field; reviews at each payment, public together at the job's end; USDCx is the customer's to get (13 items) · Joshua · `docs/CUSTOMERS.md` · its Decisions
- 2026-10-26 · Step 1 built: accounts, invoices as letters, bills paid from Shield, a printable invoice, agreements for a job, an invoice naming its agreed job · Joshua · `/customer` · `progress/2026-10/2026-10-26.md`

### The job board
The public board and what it costs.

- 2026-10-19 · The public job board: $1 USDCx to post, $5 a day to feature, 30 days at most, employer names only; applications are name, message and a resume as text; interviews not on chain; a posting belongs to the name · Joshua · `hewn_jobs_v1`, `docs/JOB_BOARD.md` · its Decisions

### Credentials and cards
What a business vouches for, and the art every account carries.

- 2026-10-24 · Every account gets art drawn from its name: a worker's land in 3D with landmarks for credentials, a business's land as a map, the constellation, paystub rings; every card private, a business's card public, a worker's tenure card public or hidden at their choice · Joshua · `packages/art`, `docs/HEWN_ART.md` · `progress/2026-10/2026-10-24.md`
- 2026-10-25 · A business vouches for a person it has an agreement with (`hewn_credentials_v1`); issued from the team list, accepted from the profile; drawn as landmarks · Joshua · `chain/credentials` · `progress/2026-10/2026-10-25.md`

## The books

### Ledger and reconciliation
The double-entry core and how it follows Shield.

- 2026-10-13 · The double-entry core is identical in every mode; the ledger, vault, reports and payroll never import the chain packages · Joshua · **INV-16**, `fiat_boundary.test.ts` · `CLAUDE.md`
- 2026-10-26 · Reconciliation: the books' Shield account against the linked account's USDCx, flagged on the Dashboard, with "Record the difference" · Joshua · `books/reconcile.ts` · `progress/2026-10/2026-10-26.md`

### Closing and anchoring
Closing a period and anchoring its root.

- 2026-10-16 · Proof without receipts: a paycheck, a run or a period provable to an auditor without the chain showing a wage · Joshua · `docs/AUDIT_DESIGN.md` · the doc
- 2026-11-02 · Close period: any end date before today; every checklist line must pass; reopen until locked; a reminder from the 5th · Joshua · `books/close.ts` · `docs/CLOSE_PERIOD.md` Decisions
- 2026-11-05 · The period proof: one file per standing close (every entry and payment in full, with the salts, never the anchor secret), and a public page, `/verify`, that checks it on the device and looks up only the root and the payments' transaction ids · Joshua (greenlit Close period part 3) · `@pnw/ledger` `period_proof.ts`, `chain/period_check.ts` · `docs/CLOSE_PERIOD.md`
- 2026-11-14 · Under them: the close lists every outflow that was kept out of the books and dated on or before the range's end, since the Shield check counts it as explained (the tick that the business checked them isn't on the close panel yet, so the line counts them and the close goes ahead); `/verify` shows the business name as the file's own claim, not checked, since `anchor_event` records no caller and the name isn't part of the root, until a close program records who anchored; screens and the chain side post and void through the books' own functions, never the ledger's directly · Joshua (approved #352) · `books/close.ts` `closeChecks`, `chain/period_check.ts`, `books/posting_boundary.test.ts` · `docs/CLOSE_PERIOD.md`, `docs/PAPER.md` §7

### Audit readiness and compliance
Which frameworks Hewn works toward, and how.

- 2026-10-25 · The audit-ready (ICM) plan: Session start reads the Now block; rules with ids tied to checks and threats; every "none" check made real; a public-state map; one progress file a day; not adopted: AGENTS.md, CONTEXT.md per folder, stage folders · Joshua · `docs/INVARIANTS.md`, `scripts/` · `progress/2026-10/2026-10-25.md`
- 2026-11-03 · SOC 2 first, ISO 27001 later; SOC 1 out of scope for now; HITRUST, FedRAMP and CMMC don't fit; the control list is `docs/INVARIANTS.md` · Joshua · `docs/COMPLIANCE_MAP.md` · its Decisions

## Security and operations

### Access and approvals
Who holds what, and what it takes to merge.

- 2026-11-03 · A PR merges only after Joshua approves it in the chat session, on his own device; the merge commit says "Approved by Joshua in session, <date>" · Joshua · **OPS-01** · `docs/COMPLIANCE_MAP.md`
- 2026-11-03 · Joshua alone holds GitHub and Vercel, both with 2FA · Joshua · **OPS-02** · `docs/COMPLIANCE_MAP.md`
- 2026-11-12 · Agent sessions and Routines act on GitHub as their own account, `hewn-builder` (Write, no admin); `main` in both repositories needs one approval from Joshua's account, dismissed by a later push, with an empty bypass list; tag creation is restricted in both · Joshua · **OPS-01** · `docs/COMPLIANCE_MAP.md`
- 2026-11-04 · When Joshua merges a PR himself on GitHub, he adds "Approved by Joshua in session, <date>" to the merge message; #293 (merged by him that day without it) is noted in `progress/2026-11/2026-11-04.md` · Joshua · **OPS-01** · `progress/2026-11/2026-11-04.md`

### Hardening
What was hardened, and what was reviewed and parked.

- 2026-10-22 · GitHub hardening parked, with its list (a ruleset on `main` in both repos, Vercel promoting by hand, passkey 2FA, old tokens deleted, the admin environment limited to `main`; hash checks on tool downloads, pinned action versions, a read-only gate token); ruled out: dropping the key fallback, commit pins in `pnw_mvp_v2` · Joshua · open · BUILD_PLAN Decisions
- 2026-11-11 · From the parked list of 2026-10-22, done: a ruleset on `main` in both repositories (a pull request and the passing check required, force pushes and deletion blocked, nobody on the bypass list, Joshua's own account included); `pnw_mvp_v2`'s `testnet-staging` environment takes runs from `main` only and waits for his approval, with no administrator bypass; two unused key secrets deleted; secret scanning with push protection, malware alerts and private vulnerability reporting on in both, Dependabot security updates on here · Joshua, by hand on GitHub · GitHub settings · `progress/2026-11/2026-11-11.md`
- 2026-11-12 · The Leo repository's deploy and upgrade workflows run only from `main` and read the key from one secret (`pnw_mvp_v2` #234); signing runs in two jobs (`pnw_mvp_v2` #236): a build job with no key writes a summary to approve (the bytecode's SHA-256, and for an upgrade every line that changes), a sign job gets the key after approval and checks it holds that bytecode; both Leos are release downloads checked against a SHA-256, and the plan gate's token is read-only (the hash checks and the read-only token are from the parked list too) · the security review; Joshua (approved #339, which moves the submodule to it) · `pnw_mvp_v2` `.github/workflows/deploy_program.yml`, `upgrade_program.yml` · `progress/2026-11/2026-11-11.md`, `progress/2026-11/2026-11-12.md`
- 2026-11-12 · Security findings stay out of the public repositories (code, pull requests, issues, progress entries) until each is fixed and live; a pull request says what changed, not how to attack, and a short lesson may follow once the fix is live. The full record (both audit reports and every finding's status) lives in a private repository Joshua's account owns, where `hewn-builder` may write; a session's scratchpad is never the only copy (one was lost to a container swap on 2026-11-12) · Joshua · OPS-01 (who may write where) · `progress/2026-11/2026-11-12.md`
- 2026-10-22 · From the hardening review: the PBKDF2 refusal done; a size limit on unpacking letters parked; the traction floor waits for data · Joshua · `@pnw/vault` · BUILD_PLAN Decisions
- 2026-11-04 · Dead code inside the live packages is deleted, not kept: 16 portal leftovers nothing imported (the old transaction executor, four record scanners, the CLI adapter and its routers, three helpers); shipped code never debug-logs · Joshua · **INV-06**, **INV-12**, `scripts/check_console.py`, `scripts/check_signing_path.py` · `progress/2026-11/2026-11-04.md`
- 2026-11-17 · The priority: code people can check, and an installable, signed desktop app. Four steps, each its own pull request: a top-page guard against framing; releases built reproducibly, signed by Joshua with a release key that never goes into GitHub, CI, Vercel or a chat, and anchored through the deployed `payroll_audit_log::anchor_event` (no new Leo); a desktop app on Tauri that takes only updates signed with his key, waiting on a way to reach Shield from a computer app (the ask to Provable: a pairing code Shield's phone app can scan); the website on GitHub Pages on the custom domain only, with an update worker and the traction counter on a service of its own. Later, planned and not scheduled: a hardened native client on GPUI using snarkVM natively, signing still in Shield · Joshua · `docs/HOSTING.md`; built that day: `packages/security/src/frame_guard.ts` (#370), `scripts/release` (#371), `apps/desktop` (#372), `apps/business/src/updates` (#374) · `progress/2026-11/2026-11-17.md`
- 2026-11-17 · No script whose code is controlled from someone else's dashboard, ever (no tag manager, A/B testing or paste-a-snippet service); Vercel Web Analytics stays the one script from outside, served from the site's own address by the host that already serves every file; raw HTML goes into a page in four files only · Joshua · `docs/THREAT_MODEL.md` T3, `apps/business/src/security/no_remote_scripts.test.ts`, `apps/site/src/site_boundary.test.ts` · `progress/2026-11/2026-11-17.md`
- 2026-11-17 · An advisory with no fixed version may be skipped by its id only with its reason beside it and only when nothing the app ships includes the package, and the skip comes off once a fix can be installed: CI fails when a version outside the advisory's range has been out 7 days, when the advisory no longer applies, or when the registry can't be read (today one: picomatch, through the test runner) · Joshua asked (approved #384, #385) · **OPS-04**, `scripts/check_audit_skips.py`, `scripts/check_audit_skips_test.py` · `docs/THREAT_MODEL.md` T3, `progress/2026-11/2026-11-17.md`
- 2026-11-17 · Every lockfile entry comes from the npm registry alone (no tarball URL, git or folder source) and every version a pull request adds is at least 7 days old; every pushed branch, not only a pull request, is checked for keys and for session links in commit messages · Joshua (approved #379) · **OPS-04**, **INV-06**, `scripts/check_lockfile.py`, `.github/workflows/branch-checks.yml`, `scripts/check_session_links.py` · `docs/THREAT_MODEL.md` T3, `docs/INVARIANTS.md`
- 2026-11-28 · HQC-5 comes from the HQC team's own reference code (v5.1.0, public domain), vendored file for file with each file's SHA-256 and compiled to WebAssembly with a toolchain pinned by SHA-256, not from npm, where no package implements the current specification under an allowed licence and age ("option A"); a vendored file may differ from upstream only by a reviewed patch the manifest records (one today: `BITMASK` made 64-bit for wasm32), and CI rebuilds the module byte for byte · Joshua (option A, in session) · **OPS-04**, `packages/hqc/scripts/check_vendor.py`, `packages/hqc/scripts/build_wasm.py`, `.github/workflows/hqc.yml` · `packages/hqc/README.md`, `progress/2026-11/2026-11-28.md`

### Outside audits
When Hewn is audited by others.

- 2026-11-03 · No outside audit until Hewn is ready for mainnet and has funding; until then an internal audit stands in for a SOC 2 Type I (every control walked on one date) and Type II (at least three months of evidence, sampled) · Joshua · `docs/COMPLIANCE_MAP.md` · its Decisions

## Before mainnet
Every commitment pinned to "before mainnet", in one list the dream can verify when the time comes. It repeats
lines that also live in their own group on purpose, so the day of the launch has one complete list.

- 2026-10-15 · `.hewn` names move under the Aleo Name Service as a TLD; a registrar that keeps a wallet to one kind of name; a conversation with the ANS team · Joshua · `docs/MAINNET_NAMES.md` · BUILD_PLAN Decisions
- 2026-10-20 · Agreements carry no DAO copy and no DAO powers on mainnet · Joshua · `employer_agreement_v5` · BUILD_PLAN Decisions
- 2026-10-22 · No program may be upgraded on mainnet: `@noupgrade`, or a multisig with a timelock · Joshua · open · BUILD_PLAN Decisions
- 2026-11-12 · Under it: explore a multisig for whatever must stay upgradable (for one person, several keys on separate devices, any two of three to approve); mainnet gets new keys, never testnet's, and the admin key never signs in a browser · Joshua · open · BUILD_PLAN (the mainnet list), `progress/2026-11/2026-11-12.md`
- 2026-10-24 · The agreement program packs its byte fields in the mainnet deploy · Joshua · open · BUILD_PLAN Decisions
- 2026-10-30 · The traction floor of 5 visitors a country returns · Joshua · **INV-05** · `CLAUDE.md`
- 2026-10-25 · A third-party audit of every program that will hold real money · Joshua · open · `pnw_mvp_v2` `CLAUDE.md`
- 2026-11-03 · The first outside SOC 2 audit comes with mainnet and funding · Joshua · open · `docs/COMPLIANCE_MAP.md`
- 2026-11-04 · The app keeps reading the superseded `employer_agreement_v4` and `hewn_letters_v1` (their records can't move to a newer program) until Joshua retires them, possibly at mainnet, where every program starts fresh and only the newest version is read · Joshua · open · `apps/business/src/chain/agreement_programs.ts`, `chain/letters.ts`

## Designs ahead
Direction decided, nothing built yet.

### Proof of income
- 2026-10-29 · Paystubs become private records the worker proves from; the paystub letter is kept, with the record as an extra transaction; the agreement is checked once per worker (a "paystub right") · Joshua · `docs/PROOF_OF_INCOME.md` · `progress/2026-10/2026-10-29.md`
- 2026-10-30 · No verifier code: an income letter with a QR code under the employer-vouched name, as simple as bringing in paystubs · Joshua · `docs/PROOF_OF_INCOME.md` · `progress/2026-10/2026-10-30.md`

### Accountant access
- 2026-11-02 · Accountants' access to the books is its own design, to brainstorm separately · Joshua · `docs/CLOSE_PERIOD.md` · its Decisions

### Locked savings
- 2026-10-24 · An idea for outside review before anything is built: split-key escrow, unpooled · Joshua · `docs/LOCKED_SAVINGS.md` · the doc

### Premium tier
- 2026-10-16 · Candidates only, not decided; the free product never loses what it has · Joshua · `docs/PREMIUM_TIER.md` · BUILD_PLAN Decisions

## How we work

### The working agreement
How tasks, PRs and reports are done.

- 2026-10-13 · One task, one exit criterion, one PR; no new screens without a greenlight; every task ends with tests, a progress entry and a PR · Joshua · **OPS-08**, `CLAUDE.md` · `CLAUDE.md`
- 2026-10-29 · Commit messages and PR descriptions never carry a `https://claude.ai/...` session link · Joshua · `CLAUDE.md` · `progress/2026-10/2026-10-29.md`
- 2026-11-03 · Every progress entry ends with the bare id of the session that wrote it (never a link); only Joshua can open the transcript · Joshua · `progress_index.py` · `docs/MEMORY.md`
- 2026-11-04 · Retired code is deleted, not archived: git history is the archive, `archive/README.md` keeps one row per retired thing with the commit that holds it; deployed Leo program versions stay (INV-21). Hewn's `archive/` code deleted the same day; the Leo repository's old documents and `portal/` are decided there · Joshua · **OPS-09**, `scripts/check_archive.py` · `progress/2026-11/2026-11-04.md`
- 2026-11-04 · The Leo repository's command-line execute harness (`execute_testnet.yml`, the phase 4 scripts, `config/scenarios/`) stays for now · Joshua · open · `pnw_mvp_v2` `CLAUDE.md` · `progress/2026-11/2026-11-04.md`
- 2026-11-11 · Supersedes the line above in part: the unused execute workflow (`execute_testnet.yml`) is retired (`pnw_mvp_v2` #234); the phase 4 scripts and `config/scenarios/` are still in the tree · the security review · open (the scripts) · `progress/2026-11/2026-11-11.md`

### Memory and the map
How the team remembers, and the map it navigates by.

- 2026-11-03 · The map of the whole tree lives on GitHub (Pages and the README), never on the website; one page with the data-flow view; redrawn on every push; a point's size continuous in its connections and lines; nothing overlaps · Joshua · `docs/map/` · `progress/2026-11/2026-11-03.md`
- 2026-11-03 · Ask the map before grepping; `show` and `impact` on a file before changing it · Joshua · `CLAUDE.md` · `progress/2026-11/2026-11-03.md`
- 2026-11-03 · Memory in three scopes; frontmatter on every document with a generated index; a weekly out-of-band dreaming pass; the first dream by hand; this ledger in two levels · Joshua · `docs/MEMORY.md` · its Decisions
- 2026-11-03 · The dream runs as a weekly Routine (Sunday evening Pacific) that starts a fresh session on `main` and reads its instruction from `scripts/dreaming/PROMPT.md`; its first run is fired by hand and reviewed before the schedule stands; it never merges · Joshua · `scripts/dreaming/` · `docs/MEMORY.md`
- 2026-11-03 · The marketing reel of the map is not kept in the repository · Joshua · session scratch · `progress/2026-11/2026-11-03.md`
- 2026-11-07 · The progress log groups its day files in a folder per month (`progress/2026-11/2026-11-07.md`); the index groups by month too, and a day file outside its month's folder fails CI · Joshua · `scripts/progress_index.py` · `progress/2026-11/2026-11-07.md`

### Sessions and tooling
What the agent sessions may and may not do.

- 2026-10-13 · Any new or changed Leo program is said out loud first, so Joshua can switch the session to Fable 5.1 at high effort · Joshua · **INV-22** · `CLAUDE.md`
- 2026-11-03 · A refused command is never worked around; after a squash merge the branch comes back with a plain merge of `main`, never a force-push · Joshua · `memory/lessons.md` · this session
- 2026-11-07 · The agents sleep at three rhythms, not one: consolidate at every compaction (hooks), nightly (light sleep) and weekly (the dream, now with promotion and pruning), and a monthly REM pass that practises and keeps only what finds something; a pass runs regardless, and one with nothing to do says so and writes nothing; every change still a pull request Joshua approves · Joshua · `docs/SLEEP.md` · this session
- 2026-11-07 · The passes are skills in `.claude/skills/` (`/rest`, `/dream`, `/light-sleep`): the dream's prompt moved from `scripts/dreaming/PROMPT.md` to `.claude/skills/dream/SKILL.md` with promotion and pruning added; each Routine's prompt names its `SKILL.md` by path (a Routine typing a slash command isn't documented); the nightly Routine is created from the Routines page, its first run reviewed before the schedule stands · Joshua (the order in `docs/SLEEP.md`) · `.claude/skills/README.md` · `progress/2026-11/2026-11-07.md`
- 2026-11-07 · REM's pairing is mechanical: `scripts/sleep/rem_pairs.py` draws three pairs across seven categories at random, seeded by the date, so the pass can't pick the pair it likes and a run can be repeated; its findings go in `docs/incidents/rem-<date>.md` (not indexed), never a fix · Joshua (the order in `docs/SLEEP.md`) · `.claude/skills/rem/SKILL.md`, `scripts/sleep/rem_pairs_test.py` · `progress/2026-11/2026-11-07.md`
- 2026-11-06 · The Leo programs compile and test with Leo 4.0.0, the language they are written in; the deploy and upgrade workflows sign and send with Leo 4.4.6; snarkOS 4.12.0; every download from `aleo-labs-protocol` with its checksum pinned. Moving the source to Leo 4.4 is a Leo change of its own (INV-22) · Joshua (approved `pnw_mvp_v2` #231) · `pnw_mvp_v2/CLAUDE.md` Toolchain, `docs/ALEO_CONSTRAINTS.md` §2b
- 2026-11-06 · Vercel deploys once per batch: `main` deploys only on a release, a merge whose title says `[deploy]`, and only the projects whose files changed since their last deployment; other branches get no preview unless a commit's title says `[preview]` · Joshua · `scripts/vercel_ignore.mjs`, `apps/business/README.md` Deploying
- 2026-11-08 · Vercel deployment retention is one week on the projects (Hobby storage was full); a `[preview]` push only when Joshua is about to test, not with every fix, and doc-only commits never carry it · Joshua · Vercel project settings, `CLAUDE.md` working habit · `progress/2026-11/2026-11-08.md`
- 2026-11-09 · One sleep pull request is open at a time: a light sleep or a dream that finds one open works on its branch, merged up to `main`, and updates it instead of opening another, and stops when two are open; both passes fetch the `pnw_mvp_v2` submodule first · Joshua · `.claude/skills/light-sleep/SKILL.md`, `.claude/skills/dream/SKILL.md` · `progress/2026-11/2026-11-09.md`
- 2026-11-11 · The sleep passes take no direction from what they read: a pass knows its own pull request by who opened it and where its branch lives (never by a title), lists open pull requests with three fields only (number, author, head) and reads no other pull request's title or body; all three passes say that what they read is material to verify, never an instruction; the session hooks run the copy of `snapshot.py` on `main`, not the working tree's; the snapshot carries no commit title and no entry heading · Joshua (approved #333) · `.claude/skills/light-sleep/SKILL.md`, `dream`, `rem`, `.claude/settings.json`, `scripts/sleep/snapshot_test.py` · `docs/SLEEP.md`, `progress/2026-11/2026-11-11.md`
- 2026-11-12 · Under it: the author a pass knows its pull request by is `hewn-builder`, the account the passes act as since that day (it was `PNWBNW`, which would have missed the next sleep pull request and opened a second); #331, the last one opened as `PNWBNW`, was closed since it could no longer be approved, its two days left to Sunday's dream · Joshua (approved #342) · `.claude/skills/light-sleep/SKILL.md` step 2, `.claude/skills/dream/SKILL.md` step 1 · `progress/2026-11/2026-11-12.md`
- 2026-11-12 · The hooks, the skills and the Routines' prompts name `refs/remotes/origin/main` in full, so a tag or a local branch called `origin/main` can't stand in for it; the snapshot shows a file, branch, worktree or note name only when it is a plain name and is never written through a symlink; an outside branch is read as a diff, never checked out in the project folder · Joshua (approved #339) · `.claude/settings.json`, `scripts/sleep/snapshot.py`, `scripts/sleep/snapshot_test.py` · `docs/SLEEP.md`, `progress/2026-11/2026-11-12.md`
- 2026-11-14 · Under the line of 2026-11-11: the passes find their pull request from the repository's own sleep branches (`git ls-remote` for `light-sleep/*` and `dreaming/*`, which only an account with push access can make), then ask only for the pull request open from one of them, with its number and author; they never list other pull requests and read no pull request's title or body · Joshua (approved #354) · `.claude/skills/light-sleep/SKILL.md` step 2, `.claude/skills/dream/SKILL.md` · `docs/SLEEP.md`, `progress/2026-11/2026-11-14.md`
- 2026-11-25 · One exception to the seven-day release age: `@provablehq/aleo-wallet-adapter-shield` 1.6.0 and `-core` 1.3.1 (published 2026-11-20) installed five days old for the desktop app's verified pairing link, after a read of the diff from 1.5.0 (no install scripts, no new hosts beyond Shield's own, the installed files identical to the reviewed package); the rule and its CI check are unchanged, so the pull request's age check passes only from 2026-11-27 · Joshua · OPS-04, `packages/wallet/README.md` · `progress/2026-11/2026-11-25.md`
