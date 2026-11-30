# src/chain — everything that touches Aleo

The one folder allowed to import the wallet and Aleo packages. Pages reach it with a dynamic
`import("@/chain/…")`, so a person who never connects Shield never downloads it, and the ledger,
vault, reports and payroll never depend on it. `../fiat_boundary.test.ts` enforces both.

Every write goes through the wallet: the user sees in Shield what they are signing. Program and
transition names come from `@pnw/pnw-adapter` and `@pnw/config`, never typed here.

| Area | Files |
|---|---|
| Shield | `shield.ts`, `shield_route.ts`, `ShieldStatus.tsx`, `ShieldProvider.tsx`, `ShieldPairing.tsx`, `phone_approval.ts`, `FeeChoice.tsx`, `balances.ts`, `AccountBalances.tsx` — the four ways in (extension, Shield's browser, the relay from a phone, and a computer without the extension paired with the phone by a QR code, `@pnw/wallet` `DESKTOP_PAIRING.md`), fee mode, balances. Every panel mounts `ShieldProvider`, which adds the pairing screen to the wallet provider and, once per visit on a computer, forgets a pairing an earlier visit left unfinished; inside the desktop app there is no way in yet, and `ShieldMissing` says so wherever Shield is needed (`ShieldMissing.test.ts`, `apps/desktop/README.md`) |
| Letters | `letters.ts` (records read through `generated/`, step 2 of `docs/VEIL.md`), `letter_reader.ts`, `letter_check.ts`, `compress.ts`, `decrypt.ts`, `parties_key.ts`, `thread.ts`, `thread_letters.test.ts` — sealing, sending and reading letters; the key two people share; posting to a conversation |
| Channels and people | `channels.ts`, `Channel.tsx`, `directory.ts`, `SendDirectory.tsx`, `groups.ts`, `coworkers.ts` — announcements, the coworker directory, group chats |
| Offers and agreements | `agreement_programs.ts` (v5 for new offers since 2026-10-25, v4 still read; the packed inputs and the halves), `agreement_records.ts` (their records, read through `generated/`), `offer.ts`, `offer_files.ts`, `agreement_draft.ts`, `terms.ts`, `terms_contract.test.ts`, `acceptance.ts`, `OfferPanel.tsx`, `ReviseOffer.tsx`, `KeepOffer.tsx`, `WithdrawOffer.tsx` — the offer on chain and its terms in a letter |
| Hiring | `board.ts`, `Board.tsx`, `jobs.ts`, `JobPanel.tsx`, `applicants.ts`, `Applicants.tsx`, `applications.ts` — the public board, posting, applying, interviewing |
| Pay | `deliver.ts`, `PayPanel.tsx`, `release.ts`, `payee_check.ts`, `pay_outcome.ts`, `sent_payment.ts`, `PaystubDelivery.tsx`, `usePaystubDelivery.ts`, `receipts.ts`, `review_feed.ts`, `ReviewPanel.tsx`, `history_probe.ts` — one private transfer per person, one at a time, each from what the last one left (`release.ts` is the seam a run is paid through, and counts Shield's prompts beforehand; `payee_check.ts` checks each person's address against their agreement, and that the agreement is active, before Shield is asked to pay them, and holds anyone who doesn't pass; one Shield didn't confirm is looked for in the account's own transfers before it is called anything), the paystub as a letter, the wallet history as the bank feed |
| Setup | `business_registry.ts`, `RegisterBusiness.tsx`, `NameLookup.tsx`, `account_kind.ts`, `RailPanel.tsx`, `cards.ts`, `CardPanel.tsx`, `public_card.ts`, `PublicCard.tsx`, `credentials.ts`, `IssueCredential.tsx` — names, the registry, one kind of account per wallet, the account's card (issued at setup, claimed or switched in Settings, drawn for anyone on `/card`), a worker's credentials (the inputs, the records, the document as a sealed page, the public status; the business issues and revokes from its team list) |
| Hours and schedule | `HoursChange.tsx`, `hours_inputs.ts`, `PublishTeamSchedule.tsx`, `team_publish.ts`, `MailboxCheck.tsx`, `mailbox_scan.ts` — questioning hours, publishing the week to the team, reading what arrived |
| Events | `events.ts`, `event_reach.ts`, `SendEvent.tsx`, `AnswerEvent.tsx` — the calendar's key to each guest, an event sealed once to every guest, reading invitations (only the organizer's), answering |
| `work/` | The worker side of all of the above: `WorkShield.tsx`, `Inbox.tsx`, `Offers.tsx`, `CounterOffer.tsx`, `Apply.tsx`, `SendTimesheet.tsx`, `AnswerSchedule.tsx`, `HoursChange.tsx`, `Profile.tsx`, `Credentials.tsx` (the credentials businesses issued, accepted or declined), the coworker chat and directory, `execute.ts` |

Tests sit beside the files. The ones ending in `_contract.test.ts` pin canonical forms whose
bytes the chain or the other side depends on; change those only on purpose.
