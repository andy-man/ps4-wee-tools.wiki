# NoBD: SU-42118-6, SU-35888-2

Usually these errors mean that you have broken BD (BlueRay Drive)

## SW Method

Those stuck on Jailbroken FWs (4.55 / 5.03 / 5.05+ / 5.5x / 6.xx / 6.20 / 6.72 / 7.xx) could also use software method: 

[PS4 NoBD Updater PKG by LightningMods](https://lightningmods.github.io/guide/nobd-guide.html)

## HW Method A - reusable 

`Works almost with all models (MTK is not confirmed)`

1. Find a working phat 12xx console (master) 

1. Unsolder Renesas chip (RC1) from it

1. Unsolder dead Renesas chip (RC2) from your "NoBD" console

1. Now install the working Renesas chip (RC1) to your "NoBD" console

1. Assemble and update your "noBD" console via recovery. Console should be updated now without any issue

1. Disassemble your "noBD" console again and unsolder Renesas chip (RC1)

1. Return Renesas chip (RC1) back to master console

1. Update master console to same FW (that it has) via recovery. This will "reset" Renesas chip (RC1) to be useable again

**Notes:**

* Was tested with master console 1200 JP region

* Master console had 11.00 FW

## HW Method B - one time 

`Works with phat 10xx, 11xx and PRO models only`

1. Find a working drive daughterboard from any phat 1000, 1100 or PRO (e.g. from dead console) with FW **lower** than your current one.

1. Unsolder Renesas chip from it and keep it.

1. Unsolder your dead drive Renesas chip from drive’s daughter board.

1. Solder the working Renesas chip on place of your original one.

1. Install drive daughter board and install the drive to your console and update it either from dashboard or recovery.

1. Console should be updated now without any issue.

1. If you want to re-update it again you should repeat this steps.

**Notes:**

* Donor chip should come from SAC-001 board.

* It is better if you could find one with Renesas chip that made in Japan.

* Because this chip have a special bootloader that help in this trick.

***

# How to exit FSM: SU-39176-6

You can use Syscon Rebuilder to exit/enter FSM boot mode.

`Additional tools` > `Rebuild Syscon's SNVS` > `Minimal setup`

Type | Value | Comment
--- | --- | ---
**00-03** | 1 or 2 | usually 1
**04-07** | 2 or 3 | _or can try other numbers until success_ 
**08-0B** | 1 (Current FW) or 2 (Previos FW) | _in very rare cases you can use 3 (Before Previous FW) and etc_ 

**Notes:**

You can use hint for Type 04-07. Open `Additional tools` -> `Boot modes` and turn on _Show duplicates_.

The record that has most duplicates is probably what you a looking for.

***

# PSN games unlimited copy

1. Add PSN accounts with games to your console and activate it as a primary console and download all games that you want from this accounts.

1. Power off your console and dump your SPI flash and Syscon 2 or 3 times to be sure that you have a correct dumps.

1. Remove the current HDD and install new one and reinstall the same firmware that you had again.

1. Add same PSN accounts that you had added in first step and deactivate this console from all accounts now.

1. Power off your console again and restore your SPI Flash and Syscon dumps that you had made in step 2.

1. Replace the new HDD with your original one (**very important**).

1. Power on console again and now you have activated PSN games 