Firmware for nRF52840 gateways that bring existing devices into a Matter smart home over Thread. There are three separate apps, built from a shared bridge core:

- **BLE gateway** ([firmware/ble-gateway/](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/firmware/ble-gateway)): BLE temperature/humidity sensors and BLE thermostats (for example eQ-3 radiator valves).
- **EnOcean gateway** ([firmware/enocean-gateway/](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/firmware/enocean-gateway)): EnOcean actuators (Eltako, D2-01) through a TCM 310/515 module on a UART. See [EnOcean gateway](EnOcean-Gateway).
- **Nuki gateway** ([firmware/nuki-gateway/](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/firmware/nuki-gateway)): a Nuki Smart Lock over Bluetooth LE, as two Matter door locks. See [Nuki gateway](Nuki-Gateway).

Both are based on the nRF Connect SDK Matter Bridge application and are meant for home use, not certification. Source: [BerndDA/enocean-ble-matter-bridge](https://github.com/BerndDA/enocean-ble-matter-bridge).

## Pages

**Using the gateways**
- [Ready-Made Firmware](Ready-Made-Firmware): release builds, no SDK needed
- [Commissioning](Commissioning): setup codes, Apple Home, factory reset
- [BLE Gateway](BLE-Gateway): BTHome sensors and eQ-3 thermostats, shell commands
- [EnOcean Gateway](EnOcean-Gateway) and its [commands](EnOcean-Gateway-Commands): Eltako and D2-01 actuators through a TCM module
- [Nuki Gateway](Nuki-Gateway): pairing, the two door lock endpoints, shell commands
- [Status Page and Network Log](Status-Page-and-Network-Log): web status page, log over UDP, measurements
- [Matter OTA](Matter-OTA): firmware updates over Thread from matter-mqtt, staged in the QSPI flash

**Hardware**
- [Boards](Boards): nRF52840 DK, Pro Micro (UF2 or SWD), EnMT carrier
- [EnMT Carrier Board](EnMT-Carrier-Board): Pro Micro + TCM 515 on a small carrier, with case
- [EnOcean Bridge PCB](EnOcean-Bridge-PCB): own board with nRF52840, TCM 515 and USB-C
- [Bootloader](Bootloader): UF2 bootloader for the carrier: LED pattern, pairing codes, settings backup and cloning, Matter OTA images from the QSPI flash

**Development**
- [Toolchain Setup](Toolchain-Setup) and [Building and Flashing](Building-and-Flashing)
- [Repository Layout](Repository-Layout)
- [nRF52840 Port](nRF52840-Port): board files, flash layouts
- [Design](Design): architecture, device handling, risks, plan
- [Measurements](Measurements): memory, stack and radio


## Status

Open tasks and decisions are in [TODO.md](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/TODO.md).

| Step (from the [design](Design)) | State |
| --- | --- |
| 1. Toolchain and stock bridge on a DK | Done. See [the spike](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/spike/matter-bridge-nrf52840). |
| 2. Commission into a controller | Done. Commissioned into Apple Home, with a HomePod as the Thread border router. |
| 3. Advertisement-based sensors | Done for temperature and humidity: pvvx sensors (BTHome v2, unencrypted) are added to Matter automatically and show up in Apple Home. Battery level and low-battery warnings are reported too. |
| 4. One thermostat (connect on demand) | Done: eQ-3 CC-RT-BLE with [custom firmware](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/spike/eq3-flash/README.md). Values come from its broadcasts; target and Off/Heat are set from Apple Home over a short GATT connection per command. |
| 5. Measure, then scale up or move to the nRF5340 | Measured with sensors and with thermostat commands, see [Measurements](Measurements). The nRF52840 has enough headroom, and Thread stays stable. Far sensors are the weak point. |

`firmware/ble-gateway` started as the spike with the parts the gateway doesn't need removed: the simulated devices, the on/off light and switch device types, the smart plug variant and the nRF5340/nRF54 board files. Memory use on the nRF52840 DK:

| Image | Flash | RAM (reserved at build time) |
| --- | --- | --- |
| Gateway app (`make build`) | 897 KB of 975 KB (92 %) | 229 KB of 256 KB (87 %) |
| Gateway app (`make release`) | 810 KB of 975 KB (83 %) | 225 KB of 256 KB (86 %) |
| MCUboot | 24 KB of 28 KB (85 %) | 18 KB |

It takes up to 10 BTHome devices (for example 4 sensors and 4 thermostats) and 20 Matter endpoints.
