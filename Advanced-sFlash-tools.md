## Extract/Build sflash' partitions 

These options allows you to extract partitions to folder (SN of console) and make some changes (f.e. replace/patch wifi fw or anything else)

And then you can build everything back

    s0_header        > s0_head
    s0_active_slot   > s0_act_slot
    s0_MBR1          > s0_mbr1
    s0_MBR2          > s0_mbr2
    s0_emc_ipl_a     > sflash0s0x32
    s0_emc_ipl_b     > sflash0s0x32b
    s0_eap_kbl       > sflash0s0x33
    s0_wifi          > sflash0s0x38
    s0_nvs           > sflash0s0x34
    s0_blank         > sflash0s0x0
    s1_header        > s1_head.crypt
    s1_active_slot   > s1_act_slot.crypt
    s1_MBR1          > s1_mbr1.crypt
    s1_MBR2          > s1_mbr2.crypt
    s1_samu_ipl_a    > sflash0s1.cryptx2
    s1_samu_ipl_b    > sflash0s1.cryptx2b
    s1_idata         > sflash0s1.cryptx1
    s1_bd_hrl        > sflash0s1.cryptx39
    s1_VTRM          > sflash0s1.cryptx6
    s1_CoreOS_A      > sflash0s1.cryptx3
    s1_CoreOS_B      > sflash0s1.cryptx3b
    s1_blank         > sflash0s1.cryptx40

## View/Recover HDD EAP keys
## Get HDD EAP keys [keys.bin]
## Base validation and entropy stats
## EMC CFW for Aeolia

EMC (External Micro Controller / southbridge) is a “peripheral” processor on the PS4, that is mostly used for diagnostics/debug/peripheral control.

You can use this CFW to change temperature limits, generate some beeps, change the PS4’s fan speed, control leds and syscon.
This will only work on Phat PS4s models CUH-1000 and CUH-1100.

Additional information about commands [JaiBrute](https://jaicrab.org/?&a=Ps4/Tools/UART) and [PSDevWiki](https://www.psdevwiki.com/ps4/Southbridge#EMC_UART_Debug_Communication)

Command send: **cmd:code (help:A9)**

Code is sum of all bytes + bitwise (&) 0xFF

	def getCmd(str):
		sum = 0
		for i in range(len(str)):
			sum += ord(str[i])
		return str + ':%02X'%(sum & 0xFF)

**List of commands:**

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

**Responses:**

| Code | Text | Description |
|---|---|---|
| 4E | NG  E0000004 | Bad Checksum |
| 51 | NG  F0000006 | Command no found |
| 4C | NG  F0000001 | Incorrect argument |
| 3A | OK  00000000 | Correct command |


