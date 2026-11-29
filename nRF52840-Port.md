The nRF52840 DK isn't a supported board for the SDK's Matter Bridge. Two sets of board files in each app folder, both copied from the SDK's Matter template sample, make it work:
- `boards/nrf52840dk_nrf52840.{overlay,conf}`: the Matter flash layout with the 8 MB external flash, and BLE connections reduced to 3.
- `sysbuild/mcuboot/boards/nrf52840dk_nrf52840.{overlay,conf}`: the same layout for the bootloader. Without these, MCUboot looks for the app at the wrong address and halts silently.

The Pro Micro uses the board definition that ships with Zephyr: `promicro_nrf52840/nrf52840` for SWD and `promicro_nrf52840/nrf52840/uf2` for UF2. The project adds:
- `boards/promicro_nrf52840_nrf52840.{overlay,conf}` (SWD): app from 0x0, with factory data and settings at the same addresses as on the DK.
- `boards/promicro_nrf52840_nrf52840_uf2.{overlay,conf}` (UF2): app from 0x1000 after the MBR up to 0xdf000, factory data at 0xe9000, settings at 0xea000. The bootloader only writes up to 0xea000, and keeps the 40 KB above that for the app's data. 0xdf000–0xe9000 stays free because a bootloader update stages the new bootloader there (see [Bootloader](Bootloader)). The overlay has the full map.
- `boards/promicro_nrf52840_common.dtsi`: the function button and the disabled peripherals, used by both.

`Kconfig.sysbuild` turns off MCUboot and NCS's MCUboot-based Matter OTA for the Pro Micro. The UF2 boards with a QSPI flash (`enmt`, `enmt-dk`) get Matter OTA without MCUboot instead: `common/boards/enmt_dk.overlay` and `enmt_carrier.overlay` add the flash with `ota_header_partition` and `ota_slot_partition`, which switch on `CONFIG_GATEWAY_OTA`. See [Matter OTA](Matter-OTA).

MCUboot is currently signed with the SDK's default debug key. Generate a project key before relying on firmware updates.
