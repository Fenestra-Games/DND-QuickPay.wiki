# Ledgers

Ledgers are journals, so the usual journal permissions decide who can read them.

## Business ledgers

Named ledgers such as "Jims Pickles", stored in a folder called **QuickPay Ledgers**.

- Tag a transfer when you send it (the **Ledger** dropdown), or later with `qp.amend(id, { ledgerId, note })`.
- A ledger can be read by anyone with **Observer** permission on its journal.
- By default only GMs can create ledgers. Change this under **Ledgers** in the settings, or with `qp.setLedgerCreators(...)` (see [[Macros and API]]).
- Players can only tag a transfer to a ledger they can read.

## Personal ledgers

One journal per **player character**, in a folder called **QuickPay Personal Ledgers**. Created the first time a transfer touches the character, or all at once from the GM toolbar.

- Owners can read their own.
- Entries show money in and out from the character's point of view, including declined and expired ones.
- A GM-only transfer shows the player "Unknown deposit" with no source and no note.
- A GM removing coins shows as "Pickpocketed": "The GM has picked your pocket" (from the character) or "The GM has picked NAME" (from a container).
- NPCs have no personal ledger unless you switch one on: `qp.ledgers.setPersonal(actorUuid, true)`.


<img width="984" height="824" alt="8" src="https://github.com/user-attachments/assets/55368e3c-b815-4a6f-ab93-3f52457ee49d" />

## The ledger viewer

Open it from the sheet menu (**Coin ledgers**), the GM toolbar, or `qp.ledgers.open()`. It has search, and filters for status, person, and direction, with totals for personal ledgers. The journal page itself is a static table of completed transfers (up to 300 rows), so use the viewer to search.

<img width="776" height="454" alt="9" src="https://github.com/user-attachments/assets/05892af2-a259-4c83-9f5e-e212037bcd89" />

## Limits

Each ledger keeps its latest 1000 entries.
