The [releases](https://github.com/BerndDA/enocean-ble-matter-bridge/releases) have release builds (no debug logging, watchdog on) for both boards, so no SDK is needed:

- **Pro Micro / nice!nano clone**: double-tap RST to GND, copy `ble-gateway-<version>-promicro.uf2` to the drive that shows up. Needs UF2 bootloader 0.6.1 or later (see [Bootloader version](Boards)).
- **nRF52840 DK**: flash `ble-gateway-<version>-dk.hex` with nRF Connect Programmer or `nrfutil device program --firmware <file> --options chip_erase_mode=ERASE_ALL`.

Every board computes its own setup code (see [Commissioning](Commissioning)). Read it in the shell with `gateway identity`: on the Pro Micro over its USB port, on the DK over the J-Link's serial port, both at 115200 baud.
