# Sending coins

## Where to start

- **Character sheet:** open the three-dot header menu and choose **Send coins**. GMs also see **Receive coins**. Everyone sees **Coin ledgers** and **QuickPay options**, and a character that holds a container also gets **Public containers**.
- **Token HUD:** right-click a token you own. The coin buttons are in the left column. GMs get a second button to receive.
- **GM toolbar:** GMs get a DND QuickPay group in the scene controls: Send, Receive, Ledgers, Public containers, Options, Create personal ledgers, and Who can create ledgers.

<img width="919" height="527" alt="3" src="https://github.com/user-attachments/assets/5ef1d3a0-0e76-4c56-8901-f54263db1be3" />

## The Send dialog

The dialog shows what the sender holds. As you type amounts, a live preview shows what will be paid, any change coming back, and what is left. Amount boxes start blank.

<img width="455" height="506" alt="4" src="https://github.com/user-attachments/assets/200c4406-74a0-4bab-847d-d21b95763106" />

### Choosing recipients

- **Targets prefill:** anything you have targeted on the canvas is already chosen when the dialog opens. Actors and containers both work.
- **Pick on the scene:** the crosshair button hides the dialog so you can click tokens. Right-click, Enter, or Escape finishes, and the dialog returns. Players can only pick tokens they can see.
- **The list:** players can choose targeted tokens, tokens they can see, player characters, their own containers, and public containers. GMs also get every actor and container, plus **Nowhere** (creates or removes coins).
- **Several recipients:** add up to 25. Each gets the full amount as its own transfer with its own chat card and its own acceptance. Before any coin moves, the module checks that the sender can cover the total and that every recipient is allowed.

### Other fields

- **Note:** a short message shown on the chat card and in ledgers.
- **Visibility:** *Everyone* (default), *GM and recipient*, or *GM only*.
- **Ledger:** tag the transfer to a business ledger, or choose **New ledger...** to make one.

## How change works

Coins are spent from the largest denomination that fits, and change is made automatically. Electrum is only handed back as change if nothing else works. Hidden denominations (see [[Options reference]]) are never spent and never given as change.

## Acceptance and pending transfers

- Sending to a **player-owned actor** waits for an owner of that actor to accept, unless the sender owns both ends or that character has acceptance turned off.
- Sending to **GM-side actors and containers** completes straight away.
- The sender's coins leave immediately and are held (escrow). **Decline**, **expire**, and **cancel** all return them.
- A pending transfer lasts **12 in-world hours** by default and only counts down when world time moves, such as on a long rest.
- Any owner of the recipient can accept. A GM can accept, decline, or cancel anything on someone's behalf.


<img width="295" height="186" alt="5" src="https://github.com/user-attachments/assets/cb6e3cdb-7557-4a3e-bc50-44c808a52d2e" />

## When no GM is online

Players can't edit other actors, so a GM client must carry out the transfer. With no GM online, the player sees "This transaction needs Bank Manager approval." and nothing is taken. You can change the text in [[Options reference]].
