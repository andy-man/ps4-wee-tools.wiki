### UART

Turn on/off uart output
Usefull for running tests and error monitoring
You can leave it enabled

### Memory test

Tests the memory within UART.
It will do a checksum to confirm if its valid or not.
Disable when finished to avoid issues!

Uart example (good):

    memtest: 0x000000000 - 0x040000000, size: 0x040000000, pattern: RANDOM
    memtest: 0x000000000 - 0x040000000, size: 0x040000000, pattern: RANDOM(invert)
    memtest: 0x25f000000 - 0x280000000, size: 0x021000000, pattern: RANDOM
    memtest: 0x25f000000 - 0x280000000, size: 0x021000000, pattern: RANDOM(invert)
    memtest: done. elapse=4652 msec

Uart example (error):

    memtest: 0x000000000 - 0x040000000, size: 0x040000000, pattern: RANDOM
    ERROR: memory hash miscompare on 0x001400000 - 0x001800000

### RNG/Keystorage test

Uart example (good):

    rng test: done.
    keystorage test: done.

### Buttons swap

Allows to select which button is for confirm/cancel. 
Japanese consoles usually use (X) for cancel and European (X) for confirm

### HDD slow mode

Slow HDD mode loads more assets into memory instead of streaming everything in from storage as needed,

### Memory budget mode

PlayStation 4 dev kits have a "Game Memory Budget Mode" in the debug settings featuring two options: normal and large.
The normal mode setting confirms that 4.5GB of memory is usable for game applications. 
The large mode increases this considerably to 5.25GB, but the docs are clear that the extra RAM here is only available for application development, presumably in order to house debugging data.

### Safe boot

Boot console in safe mode

### Update mode

May fix CE-35888-2/SU-35888-2 errors and may not.
You will require repair your BD chip in this case.

### Arcade mode

Boot console in arcade mode

### Registry recovery

Launch rebuild database procedure

### IDU (Kiosk mode)

It's a mode where the ps4 keeps constantly updating to the latest firmware, used in kiosk
retail consoles. There are usb configurations and also demo discs (isos) for the demos which can be used
together with OMSK (cover and demo downloader)

### Boot mode

FE - Development Mode, FB - Assist Mode, FF - Release Mode

### MANU Mode

Will enable Service Mode on older firmwares.