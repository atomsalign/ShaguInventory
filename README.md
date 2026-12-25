# ShaguInventory

ShaguInventory shows in the item tooltip how many you own, across all characters on your account. Built for the 1.12.1 and 2.4.3 clients.

![ShaguInventory tooltip](https://raw.githubusercontent.com/shagu/ShaguAddons/master/_img/ShaguInventory/tooltip.jpg)

## Changes in this fork

- Rescans your bags once, 0.5 seconds after the last bag change. It used to rescan 3 to 5 times per loot.
- Only redraws the tooltip when it adds item counts.
- Fixes leaked global variables in the bag scan.

## What it does

- Counts the items in your bags and bank.
- Lists the count per character, with bags and bank apart, plus a total.

## Good to know

- Log in once on each character and open the bank. The addon counts what it has seen.

## Credits

- Original addon by [Shagu](https://github.com/shagu/ShaguInventory), based on InventoryCounter
