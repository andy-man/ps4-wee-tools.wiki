## Extract NOR's partitions
## Build dump from extracted files
## View / Recover HDD EAP keys
## Get HDD EAP keys [keys.bin]
## Base validation and entropy stats
## EMC CFW for Aeolia

EMC (External Micro Controller / southbridge) is a “peripheral” processor on the PS4, that is mostly used for diagnostics/debug/peripheral control.

You can use this CFW to change temperature limits, generate some beeps, change the PS4’s fan speed, control leds and syscon.
It gives you low level control on a processor used for diagnostics and to control some PS4 peripherals.
This will only work on Phat PS4s models CUH-1000 and CUH-1100.

Use [JaiBrute2](https://jaicrab.org/Ps4/Tools/UART/JaiBrute2.zip) to send commands bellow. Additional info about [JaiBrute](https://jaicrab.org/?&a=Ps4/Tools/UART)

List of commands (5.05)

| Code | Command | Description |
|---|---|---|
| A9 | help |  |
| A8 | R16 |  |
| A6 | R32 |  |
| 79 | R8 |  |
| AD | W16 |  |
| AB | W32 |  |
| 7E | W8 |  |
| F0 | _hdmi |  |
| A3 | boot |  |
| DA | bootadr |  |
| 0A | bootenable |  |
| 48 | bootmode |  |
| 91 | buzzer |  |
| B4 | cb |  |
| F7 | cclog |  |
| 96 | ccul |  |
| 1A | cec |  |
| B2 | cktemprid |  |
| 6B | combuf |  |
| 70 | comlog |  |
| 5E | csarea |  |
| 29 | ddr |  |
| 8C | ddrc |  |
| 9B | ddrr |  |
| A0 | ddrw |  |
| 0B | devpm |  |
| 88 | dled |  |
| 5F | dsarea |  |
| E4 | ejectsw |  |
| 7A | errlog |  |
| 7C | etempr |  |
| B2 | fdownmode |  |
| 1B | fduty |  |
| 74 | flimit |  |
| FA | fmode |  |
| 84 | fservo |  |
| E9 | fsstate |  |
| 68 | fstartup |  |
| 97 | getmacadr |  |
| 98 | halt |  |
| 3D | haltmode |  |
| 03 | hdmir |  |
| 04 | hdmis |  |
| B2 | hdmistate |  |
| 08 | hdmiw |  |
| 98 | help |  |
| 33 | mbu |  |
| 22 | mduty |  |
| FE | nvscsum |  |
| FA | nvsinit |  |
| CE | nvsl2sw |  |
| 6A | osarea |  |
| 96 | osbootparam |  |
| 84 | osdebuginfo |  |
| F2 | osstate |  |
| 90 | pcie |  |
| 5C | pdarea |  |
| 6E | powcount |  |
| 06 | powersw |  |
| 3B | powupcause |  |
| D3 | qafinfo |  |
| C8 | r16 |  |
| C6 | r32 |  |
| 99 | r8 |  |
| FC | resetsw |  |
| 38 | rtc |  |
| 8D | runseq |  |
| B6 | s3state |  |
| C4 | sb | switches the bank of the ps4, ultra brick |
| 1B | sbnvs |  |
| 79 | scfupdbegin | syscon update begin, destroyer brick |
| 44 | scfupddl | syscon update download, destroyer brick |
| AB | scfupdend | syscon update end, destroyer brick |
| D0 | scnvsinit | initializes nvs, ultra hyper mega brick |
| 75 | scpdis |  |
| E8 | screset |  |
| CB | scversion |  |
| 37 | sdkversion |  |
| 1D | sdnvs |  |
| 11 | smlog |  |
| 3D | socdmode |  |
| 76 | socuid |  |
| 0D | spoff |  |
| AF | spon |  |
| 15 | sqlog |  |
| 77 | ssbdis |  |
| F8 | startwd |  |
| 10 | state |  |
| 82 | stinfo |  |
| 90 | stopwd |  |
| AF | stwb |  |
| 65 | subsysid |  |
| 44 | subsysinfo |  |
| 5C | syspowdown |  |
| A2 | task |  |
| 17 | tempr |  |
| 59 | temprlog |  |
| 50 | testpcie |  |
| AA | thrm |  |
| 3E | uareq1 |  |
| 3F | uareq2 |  |
| F5 | version |  |
| EC | vshinfo |  |
| CD | w16 | writes in uint16_t to any place emc controls, brick |
| CB | w32 | writes in uint32_t to any place emc controls, brick |
| 9E | w8 | writes in uint8_t to any place emc controls, brick |
| 3C | wsc |  |
| 3A | OK | 00000000 |


