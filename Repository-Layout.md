| Path | Contents |
| --- | --- |
| [firmware/ble-gateway/](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/firmware/ble-gateway) | The BLE gateway app |
| [firmware/enocean-gateway/](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/firmware/enocean-gateway) | The EnOcean gateway app |
| [firmware/bootloader/](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/firmware/bootloader) | UF2 bootloader for the EnMT carrier (and the DK as a stand-in): LED pattern on the three status LEDs, Matter pairing codes, settings backup/restore (cloning) and bootloader download over the UF2 drive |
| [firmware/common/](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/firmware/common) | Shared by both apps: bridge core, Matter device types, Matter identity from the chip ID, network log, shared Kconfig (`common.cmake`, `Kconfig`) |
| [Makefile](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/Makefile) | Shortcuts: build, flash, tests, shell, measurements (`make` lists them; `APP=enocean-gateway` for the EnOcean gateway) |
| [scripts/](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/scripts) | `ncs-env.sh` sets up the SDK and toolchain; `diag-capture.py` and `diag-summary.py` for measurements |
| [hardware/enocean-carrier/](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/hardware/enocean-carrier) | [EnMT Carrier Board](EnMT-Carrier-Board):  2-layer carrier (46.5 × 33.4 mm) for a Pro Micro nRF52840 + TCM 515, hand-soldered; the Pro Micro build runs unchanged |
| [hardware/enocean-bridge-pcb/](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/hardware/enocean-bridge-pcb) | [EnOcean Bridge PCB](EnOcean-Bridge-PCB):  Own PCB for the EnOcean gateway: nRF52840 + TCM 515 + USB-C, pin-compatible with the Pro Micro build (design, KiCad library) |
| wiki/ | This wiki as a git submodule (`git submodule update --init wiki`); edit pages there, commit and push inside `wiki/`, then commit the new pointer in the main repository |
| [spike/](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/spike) | Experiments, one folder each, kept as reference: the toolchain smoke test (`hello-world`), the first bridge port (`matter-bridge-nrf52840`), eQ-3 flashing tools (`eq3-flash`), and an EnOcean TCM on UART for a future EnOcean gateway (`enocean-tcm`) |
