# Permissions and approvals

Open **Configure Settings, Module Settings, DND QuickPay, Permissions** (GM only).

<img width="799" height="693" alt="6" src="https://github.com/user-attachments/assets/5f9896ab-44e3-4b6f-a4f4-06a253290081" />

## The grid

Each row is **Allowed**, **Needs GM approval**, or **Blocked**.

| Row | Default |
| --- | --- |
| Player to another of their own characters | Allowed |
| Player to another player's character | Allowed |
| Player to an NPC or other GM-side actor | Allowed |
| Player to a container they own | Allowed |
| Player to a public container | Allowed |
| Player to any other container | Blocked |

A player must always own the actor they pay from. GMs are never restricted.

## Needs GM approval

The player's request is recorded, but no coins move. A GM gets a card with **Approve** and **Deny**. The sender can cancel while they wait. An approved request runs as a normal transfer (and may then wait for acceptance). Requests expire in the same way as pending transfers.

<img width="299" height="202" alt="7" src="https://github.com/user-attachments/assets/5c45bf4a-a318-4a85-a1b6-c27c71381f78" />
<img width="298" height="179" alt="7 2" src="https://github.com/user-attachments/assets/6bea935c-3137-41d0-b561-617be845e6af" />

## Limits

In **Transfers and limits**:

- **Ask to confirm above:** a confirmation prompt for large sends. 100 gp by default, 0 turns it off.
- **Largest transfer a player may make:** a cap in gp, 0 means no limit.
- **Most recipients in one send:** up to 25.

## Who can create coins

Only GMs can create coins from nowhere (a blank sender) or remove them (a blank recipient). Players cannot mint or burn coins by any route.
