# Macros and API

Everything is on `game.modules.get("dnd-quickpay").api`. In a macro or the console:

```js
const qp = game.modules.get("dnd-quickpay").api;
```

> [!NOTE]
> `qp` is only a variable you create. It does not exist by itself, so include the line above in every macro.

## Open the dialog

```js
qp.openSend();                                        // your selected token, or your character
qp.openSend(canvas.tokens.controlled[0].actor);       // a particular actor
qp.openSend(canvas.tokens.controlled[0].actor, "receive"); // GM: receive coins
qp.openOptions();
qp.openPublicContainers();
```

## Send coins from code

```js
await qp.request({
  senderUuid: "Actor.xxxx",       // null = coins from nowhere (GM only)
  recipientUuid: "Actor.yyyy",    // actor or container UUID; null = remove coins (GM only)
  amount: { gp: 2, sp: 5 },
  note: "Thanks for the rope",
  visibility: "public",           // "public" | "gm-recipient" | "gm"
  ledgerId: null                  // a business ledger id from qp.ledgers.list()
});

await qp.requestMany(input, ["Actor.aaa", "Actor.bbb"]);  // same amount to each
```

## Managing transfers

```js
qp.pending();                      // your pending transfers (GM sees all)
await qp.accept(id);  await qp.decline(id);  await qp.cancel(id);
await qp.approve(id); await qp.deny(id);     // GM: transfers waiting for approval
await qp.amend(id, { note: "fixed", ledgerId });
qp.log();                          // GM: every resolved transfer
await qp.expireNow();              // GM: expire anything past its deadline
```

## Ledgers

```js
await qp.ledgers.create("Jims Pickles");
qp.ledgers.list();
qp.ledgers.open();                 // the viewer
qp.ledgers.read(ledgerId);
await qp.ledgers.createPersonal(); // GM: journals for every player character
await qp.ledgers.setPersonal(actorUuid, true);  // GM: NPC opt-in
await qp.setLedgerCreators({ mode: "users", users: [userId] }); // "gm" | "users" | "all"
```

## Hooks

All are called with the transfer record.

| Hook | When |
| --- | --- |
| `dnd-quickpay.transferPending` | A transfer is waiting for acceptance |
| `dnd-quickpay.transferResolved` | A transfer ended (completed, declined, expired, cancelled) |
| `dnd-quickpay.transferApproval` | A request is waiting for GM approval |
| `dnd-quickpay.transferApprovalClosed` | An approval request was approved or denied |
| `dnd-quickpay.transferAmended` | A transfer's note or ledger changed |

> [!IMPORTANT]
> **AMEND:** Add any macros you want to showcase (for example a "pay the party" macro).
