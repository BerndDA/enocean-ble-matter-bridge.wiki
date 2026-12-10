The Pro Micro (also sold as nice!nano clone or "SuperMini") is a second option next to the DK. It runs the same firmware, and there are two ways to flash it:

- **`BOARD=promicro-uf2`**: keeps the UF2 bootloader the board ships with. You flash over USB by copying a file. No wiring needed.
- **`BOARD=promicro`**: flashed over SWD with the DK as programmer. This erases the UF2 bootloader, and gives a little more flash and a real full erase.
- **`BOARD=enmt`**: the [EnMT carrier board](EnMT-Carrier-Board), a nice!nano with a TCM 515 (not fitted for the BLE gateway), for both apps. Same as `promicro-uf2` plus the carrier's three status LEDs ([common/boards/enmt_carrier.overlay](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/common/boards/enmt_carrier.overlay), [common/status_leds](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/common/status_leds/status_leds.h)): green LINK (Matter/Thread status), yellow RX (a pulse per packet from a bridged device: EnOcean telegram or BTHome reading; Matter Identify blinks it), red PWR (on; the EnOcean gateway blinks it while the TCM doesn't answer). Green and red are dimmed with PWM: 3 % and 40 % duty when on (`CONFIG_GATEWAY_LINK_LED_PERCENT`, `CONFIG_GATEWAY_PWR_LED_PERCENT`, [common/status_leds/led_dim.c](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/common/status_leds/led_dim.c)). `promicro-uf2` also runs on the carrier, with the LEDs dark. The carrier's own UF2 bootloader ([Bootloader](Bootloader)) shows its state on the same three LEDs.
  - **`TCM=j2`** (EnOcean gateway only, `make … APP=enocean-gateway BOARD=enmt TCM=j2`): an external TCM, for example the EnOcean Pi hat with its TCM 310, on the carrier's J2 pads instead of the TCM 515 ([enocean-gateway/boards/enmt_tcm_j2.overlay](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/enocean-gateway/boards/enmt_tcm_j2.overlay)). The UART moves from P0.09/P0.10 to P0.06 (TX, J2 pad 3) and P0.08 (RX, J2 pad 4). Own build folders (`build-enmt-tcm-j2`) and OTA images (`…-enmt-tcm-j2.ota`). Wiring on the [carrier page](EnMT-Carrier-Board).
- **`BOARD=enmt-dk`**: the `enmt` build on an nRF52840 DK that runs the EnMT bootloader for the DK ([Bootloader](Bootloader), board `enmt_dk`), as a stand-in for the carrier: the status LEDs on the DK's LED1 (green LINK), LED2 (yellow RX) and LED3 (red PWR), Button 1 as function button. Flashed over the DK's nRF USB port (J3) like the carrier, so it keeps the UF2 layout and the commissioning ([common/boards/enmt_dk.overlay](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/common/boards/enmt_dk.overlay)). `BOARD=dk` shows the same LEDs, but with MCUboot over the J-Link.

| | DK | Pro Micro, UF2 | Pro Micro, SWD |
| --- | --- | --- | --- |
| Flashing | J-Link on board | `.uf2` file over USB | SWD from the DK's Debug Out |
| Bootloader | MCUboot, no OTA set up | Adafruit or EnMT UF2, no OTA (the carrier v0.4 has it, see below) | none, no OTA |
| Flash (debug / release) | 866 / 783 KB of 952 KB | 845 / 769 KB of 888 KB | 845 / 769 KB of 988 KB |
| Full erase | `make flash-erase` | not possible over UF2; use the factory reset (EnMT bootloader: empty `SETTINGS.UF2`, see [Bootloader](Bootloader)) | `make flash-erase BOARD=promicro` |
| RAM (reserved at build time) | 213 KB | 218 KB (USB stack) | 218 KB |
| Shell | UART through the J-Link | USB CDC on the board's own USB port | same |
| Factory reset | hold Button 1 for 6 s | optional button between P1.06 and GND, held for 6 s, or `matter device factoryreset` in the shell | same |
| Status LED | LED1 | the LED on P0.15 | same |
| 32 kHz clock | crystal | internal RC oscillator, because many clones have no crystal | same |

Matter OTA needs the external QSPI flash to hold the new image, so it works on `enmt` (carrier v0.4) and `enmt-dk`, in all three apps and in debug and release builds. There is no OTA on a bare Pro Micro (`promicro-uf2`, `promicro`). See [Matter OTA](Matter-OTA).

**UF2 (`BOARD=promicro-uf2`).** Run:

```sh
make flash BOARD=promicro-uf2   # builds ble-gateway.uf2 and copies it to the drive; the board restarts
make term BOARD=promicro-uf2    # shell over the Pro Micro's USB port
```

If the board isn't on its UF2 drive yet, `make flash` sends `gateway bootloader` over the USB shell first (`make term` must be closed) and waits for the drive. The very first time, or with firmware older than that command, short RST to GND twice quickly instead; the board then shows up as a USB drive.

`scripts/make-uf2.py` merges the app and the Matter factory data into one `ble-gateway.uf2`. The settings live in an area the bootloader never writes, so they survive every flash. That's also why `flash-erase` doesn't work here. To start from scratch, use `matter device factoryreset` or the button instead.

**Bootloader version.** The gateway needs UF2 bootloader 0.6.1 or later; check the first line of `INFO_UF2.TXT` on the drive. Older versions, such as the 0.6.0 that some clones ship with, only write up to 0xAD000 and would silently drop the end of the gateway and its factory data. Update by copying `update-nice_nano_bootloader-<version>_nosd.uf2` from the [Adafruit releases](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases) to the drive; it keeps the SoftDevice, which the first `ble-gateway.uf2` then overwrites. Tested: 0.6.0 updated to 0.11.0 this way, and the gateway runs on it. Details in [spike/uf2-bootloader-dk](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/spike/uf2-bootloader-dk/README.md).

**SWD (`BOARD=promicro`).** The DK flashes the Pro Micro through its **Debug Out** header (P20). Connect the header to the SWD pads on the back of the Pro Micro: SWDIO, SWDCLK, GND, and VTref (pin 1) to the Pro Micro's 3.3 V. The DK switches to the external target when it sees a voltage on VTref. Power the Pro Micro over its own USB port, which also carries the shell. The first flash must be a full erase, because the UF2 bootloader's data sits where this variant keeps its settings:

```sh
make flash-erase BOARD=promicro   # once; afterwards `make flash BOARD=promicro`
make term BOARD=promicro
```

To go back to UF2 afterwards, flash the board's UF2 bootloader hex over SWD again.

The build folders end in `-promicro`, `-promicro-uf2` or `-enmt`. `make measure` only finds the DK's port.

The DK and the Pro Micro have different Matter credentials (see [Commissioning](Commissioning)), so both can be commissioned at once.
