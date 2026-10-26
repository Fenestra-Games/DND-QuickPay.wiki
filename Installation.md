# Installation

## Requirements

- Foundry VTT v14.367 or newer
- The dnd5e system
- The socketlib module

## Install

1. Open **Add-on Modules** in the Foundry setup screen and choose **Install Module**.
2. Paste this into **Manifest URL**:
   `https://github.com/Thriceisalways/DND-QuickPay/releases/latest/download/module.json`
3. Install **socketlib** the same way (search for it).
4. Launch your world, open **Manage Modules**, and enable **DND QuickPay** and **socketlib**.

<img width="673" height="252" alt="2" src="https://github.com/user-attachments/assets/64e6611e-53cd-4ab6-b954-396fefbd72db" />

> [!Foundry Module Coming Soon]
> **AMEND:** 

## Updating

Foundry offers the update from the Add-on Modules screen when a new release is published. Players get the update when they next load the world.

## Uninstalling

Disable the module. Ledger journals (in the folders "QuickPay Ledgers" and "QuickPay Personal Ledgers") stay in your world until you delete them. Any coins in a pending transfer are held by the module, so resolve or expire pending transfers before you disable it.

> [!NOTE]
> Resolve pending transfers first: with the module disabled, escrowed coins cannot be returned automatically.
