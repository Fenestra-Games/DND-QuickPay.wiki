# FAQ and troubleshooting

## "This transaction needs Bank Manager approval."

No GM was online, so nothing was taken. A GM must be connected for any transfer. You can change the message under **Transfers and limits**.

## A player says their coins vanished

Coins leave the sender straight away and are held while the transfer is pending. Check **Pending** with `qp.pending()`, or the personal ledger. Declining, cancelling, or expiry returns them. A pending transfer only expires when world time moves.

## The macro says "qp is not defined"

Add `const qp = game.modules.get("dnd-quickpay").api;` at the top of the macro.

## The macro says "must be valid JavaScript"

Check that you pasted real code and not a placeholder such as `...`. `qp.openSend()` needs no arguments.

## The module won't start, or says socketlib isn't ready

Make sure socketlib is installed and enabled. If you installed from a manifest, check that you are on the latest release.

## I can't see a recipient in the list

Players only see tokens they can see, player characters, their own containers, and public containers. The row in [[Permissions and approvals]] may also be set to Blocked.

## A hidden coin type still shows up

Hidden coins are ignored for payment and change. If a character already holds some, they still appear in that character's sheet, but not in the Send dialog.

## Does it work with Item Piles or other modules?

Containers shown as tokens by other modules can be targeted like any token. Please report incompatibilities.

## Warnings from other modules

Console warnings about `renderChatMessage` deprecation come from other modules, not DND QuickPay.

## Reporting a bug

Open an issue at https://github.com/Thriceisalways/DND-QuickPay/issues, or email support@fenestra.gripe. Include the Foundry version, the module version, steps to reproduce, and any red console errors.

> [!IMPORTANT]
> **AMEND:** Add any real questions players ask you here.
