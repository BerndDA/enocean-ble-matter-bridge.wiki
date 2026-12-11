The gateways update their firmware over Thread with standard Matter OTA. [matter-mqtt](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/matter-mqtt) on the Pi acts as the OTA provider. The gateway saves the new image in its external QSPI flash first. After a reboot, the [EnMT UF2 bootloader](Bootloader) copies it into internal flash and starts it.

There is no MCUboot. The UF2 bootloader stays the only bootloader, and the UF2 drive, `SETTINGS.UF2`, the factory data and the settings work as before.

## Boards and apps

| Board | OTA |
|---|---|
| `enmt` (carrier v0.4, W25Q32JV, 4 MB) | yes, tested on the first v0.4 board: the BLE gateway (debug) went from 0.1.0 to 0.1.0+1 over matter-mqtt (2026-12-10); the Nuki gateway (debug) too, 860 KB in about 5 minutes, after the provider fix below (2026-12-11) |
| `enmt-dk` (nRF52840 DK, MX25R6435F, 8 MB) | yes, tested end to end |
| `promicro-uf2`, `promicro` | no: there is no external flash to hold the image |
| `dk` | no: it uses the MCUboot layout, and OTA isn't set up there |

All three apps (BLE, EnOcean and Nuki gateway) have OTA in both debug and release builds. `CONFIG_GATEWAY_OTA` is on whenever the devicetree has the `ota_slot_partition`, so every app gets it on `enmt` and `enmt-dk`, and none gets it on the other boards.

## Updating a gateway

1. Build the image from a clean tree. `VERSION` must be higher than the version on the gateway, for example by raising `VERSION_TWEAK`.

   ```sh
   make release-ota APP=enocean-gateway BOARD=enmt   # build-release-enmt/enocean-gateway-0.1.0+1-enmt.ota
   make ota APP=ble-gateway BOARD=enmt-dk            # debug: build-enmt-dk/ble-gateway-<version>-enmt-dk-debug.ota
   ```

   Both targets always run a pristine build: an incremental build after a `VERSION` bump keeps the old version inside the Matter library. In that case the gateway would never confirm the update, so the build fails ([common/ota/check_version.cmake](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/common/ota/check_version.cmake)).

2. Start the update in matter-mqtt. The gateway must be commissioned into matter-mqtt's fabric. There are three ways:
   - **Web UI:** click the device's *Update* button and choose the `.ota` file.
   - **REST:** `curl -X POST --data-binary @enocean-gateway-0.1.0+1-enmt.ota localhost:8080/api/nodes/<id>/ota`
   - **MQTT:** publish `{"file": "enocean-gateway-0.1.0+1-enmt.ota"}` to `matter/<device>/ota/set`. matter-mqtt looks the file up in `--ota-dir` (default: `ota` next to the store, so `/data/ota` in Docker). Only plain file names are accepted, and retained messages are ignored.

3. Watch the progress. The web UI shows a progress bar, and the status is published (retained) to `matter/<device>/ota`:

   ```json
   {"state":"downloading","attempt":1,"progress":42,"from":65536,"to":65537,"to_string":"0.1.0+1","error":null,"since":"…"}
   ```

   matter-mqtt sets three states itself: `announcing`, `applied` and `failed`. All other states are the gateway's own `UpdateState` (`querying`, `downloading`, `applying`, …). The status is removed 10 minutes after the update ends. `DELETE /api/nodes/<id>/ota` cancels an update.

A full image takes about 3 minutes over Thread (about 5 KB/s with 512-byte BDX blocks). The bootloader's copy takes a few seconds up to about 30 s, depending on how many flash pages changed. During the copy all LEDs pulse as they do when a `.uf2` is written.

### Checks in matter-mqtt

- Only one update runs at a time.
- Before it starts:
  - the device is online and has an OTA requestor;
  - the `.ota` vendor and product ID match the device;
  - the new version is higher than the running one.
- The provider runs inside the matter-mqtt process, with a 30-minute timeout.
- If the device is still Idle 60 s after the announcement, the provider is restarted and the update announced again, up to 3 attempts. Once the download has started, 3 minutes of Idle count as failed.
- If the provider ends with an error but the device already reports the new version, the update counts as applied.
- **Patched matter-controller:** matter-mqtt builds against a vendored copy of matter-controller 0.18.3 (`matter-mqtt/vendor/matter-controller`, through `[patch.crates-io]`). The gateway sends QueryImage *before* its standalone ack of the provider's closing CASE StatusReport. The unpatched provider answered the QueryImage, then took the late ack for the start of a new handshake. It dropped the gateway's BDX ReceiveInit, so the download never started. The gateway stayed in `downloading` until it restarted, and matter-mqtt showed "downloading" without progress. It only worked when the ack happened to arrive first. 0.19.0 has the same code. The fix: in the serve loop only a Sigma1 leaves the session, and other unsecured frames are dropped. A regression test (`serve_ota_ignores_close_ack_after_query_image`) covers this order. Found and fixed on 2026-12-11 with the Nuki gateway on a carrier.

Options: `--ota-port` (UDP port of the provider, 5560), `--ota-dir`, and `--mqtt-ws` (MQTT over WebSockets, for example `wss://broker:443`, so the web UI can show live progress; without it the UI polls `/api/nodes` every 3 s).

## Flow

```mermaid
sequenceDiagram
    participant U as MQTT / web UI
    participant P as matter-mqtt (Pi)
    participant A as gateway app (Zephyr)
    participant Q as QSPI flash
    participant B as UF2 bootloader

    U->>P: trigger: .ota image
    P->>A: AnnounceOTAProvider
    A->>P: QueryImage
    P-->>A: QueryImageResponse (version > current)
    loop BDX, 512 B blocks
        P->>A: block
        A->>Q: strip .ota header, write payload to slot, update SHA-256
        A-->>P: UpdateStateProgress %
        P-->>U: matter/{device}/ota (retained)
    end
    A->>A: check size and hash
    A->>Q: write EMOT header (commits the update)
    A->>P: ApplyUpdateRequest
    P-->>A: ApplyUpdateResponse (proceed)
    A->>B: reboot
    B->>Q: read header, hash slot
    alt header valid and slot hash matches
        B->>B: copy slot to 0x1000 (pages that already match are skipped), verify
        B->>Q: erase header
    else header invalid or hash differs
        B->>Q: erase header, old app stays
    end
    B->>A: start app
    A->>P: NotifyUpdateApplied
    P->>U: state "applied"
```

## Flash layout

Internal flash keeps the UF2 layout ([Bootloader](Bootloader), [nRF52840 Port](nRF52840-Port)): the app runs from 0x1000 to 0xDF000 (888 KB).

External QSPI flash, at the same offsets on both chips ([common/boards/enmt_dk.overlay](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/common/boards/enmt_dk.overlay), [enmt_carrier.overlay](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/common/boards/enmt_carrier.overlay)):

| Offset | Size | Partition | Content |
|---|---|---|---|
| 0x000000 | 4 KB | `ota_header_partition` | OTA header (one erase sector) |
| 0x001000 | 888 KB | `ota_slot_partition` | image slot: raw app binary for 0x1000 |
| rest | | | free |

The OTA header ([firmware/bootloader/enmt_ota.h](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/bootloader/enmt_ota.h), shared by the bootloader and the app) is little endian:

| Field | Type | Meaning |
|---|---|---|
| `magic` | u32 | `"EMOT"` |
| `header_version` | u32 | 1 |
| `load_addr` | u32 | must be 0x1000 |
| `size` | u32 | image bytes, at most 0xDE000 |
| `sw_version` | u32 | Matter software version of the image (for logging) |
| `sha256` | u8[32] | over the `size` bytes in the slot |

The header works as the commit:

- **Commit:** the app writes the header only after it has written the whole slot and checked its hash. A partly downloaded image never has a header.
- **Clean start:** the app erases the header when a download starts or is aborted, so a half-written slot never sits behind an old header.
- **After a good copy:** the bootloader erases the header once internal flash matches it.
- **Bad image:** the bootloader also erases a header that is invalid or whose slot hash doesn't match. A bad image is tried only once, and the old app keeps running.
- **Power loss during the copy:** the header is still there, and the next boot copies again. Pages that already hold the right data are skipped.
- **Order with the UF2 drive:** the bootloader handles the header before it starts the UF2 drive, so a `.uf2` flashed afterwards is never overwritten by an older staged image. If the new app is broken, the UF2 drive is still available.

## Firmware

[common/ota/gateway_ota.cpp](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/common/ota/gateway_ota.cpp):

- **No `CHIP_OTA_REQUESTOR`.** In NCS that option pulls in MCUboot, `dfu_target` and NCS's own OTA code. Instead, `CONFIG_GATEWAY_OTA` uses Matter's own requestor (`DefaultOTARequestor`, `BDXDownloader`, the OTA Software Update Requestor cluster in the `bridge.zap` files) with our own image processor. One side effect: the Matter shell's `matter ota …` commands answer `Error: 2f`.
- **Setup:** `Gateway::Ota::Init()` runs in each `app_task.cpp` before `StartServer()`. It sets the requestor up when the server is ready, which on Thread happens only after commissioning.
- **Image processor:**
  - The `.ota` header's vendor and product ID must match the factory data. The payload must carry a SHA-256 digest and fit the app area.
  - Blocks go to the slot in 1 KB writes. Each 4 KB sector is erased on first use, and the SHA-256 runs along.
  - `Finalize` compares the hash, then writes the header.
  - `Apply` reboots only if a valid header is there.
- **Stale sessions:** the provider has the controller's node ID. The gateway would send QueryImage, ApplyUpdate and NotifyUpdateApplied over any session it holds to that node, such as matter-mqtt's subscription or its own resumed subscription after a reboot, and none of those answer. So before QueryImage and NotifyUpdateApplied the gateway closes all sessions to the provider node, and before ApplyUpdate only the ones the peer started.
- **Software version:** from the app's `VERSION` file: major<<24 | minor<<16 | patch<<8 | tweak. So 0.1.0 is 0x00010000 and `VERSION_TWEAK = 1` gives 0x00010001. Vendor and product are still the test VID 0xFFF1 and the app's test PID.
- **Size:** OTA adds about 33 KB (QSPI driver, requestor, BDX). Every app still fits the 888 KB app area in debug and release builds. For example, the BLE gateway's debug build on `enmt-dk` is 858 KB.

`common.cmake` builds `zephyr/matter.ota` with NCS's `chip_ota_image()`. It takes the vendor and product from Kconfig, the version and version string from `VERSION`, adds a SHA-256 digest, and uses `zephyr.bin` as the payload. `make ota` / `make release-ota` copy it next to the build as `<app>-<version>-<board>[-debug].ota`.

## Bootloader

[enmt_ota.c](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/bootloader/enmt_ota.c) holds the apply logic, independent of the hardware, and has a host test (`test/ota_test.c` in `./test.sh`). [enmt_qspi_ota.c](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/bootloader/enmt_qspi_ota.c) drives the QSPI and NVMC through registers (READ2O at 8 MHz, sector erase, release from deep power-down). It is called first thing in `main()` and leaves the QSPI disabled, as after a reset. Details are on the [Bootloader](Bootloader) page.

## Tests

Bootloader on the DK, with images staged by [ota-stage.py](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/bootloader/ota-stage.py) (`nrfjprog --program staged.hex --qspisectorerase`):

| Test | Result |
|---|---|
| Empty internal flash, 820 KB image staged | copied, byte-identical, header erased, app runs |
| App replaced by an 876 KB image | app back on USB 31.8 s after reset; most of that is page erase and write (about 0.13 s per page) |
| Corrupt image (one byte flipped) | refused after hashing (2.4 s), header erased, old app unchanged |
| Pin reset 12 s into the copy | next boot finished in 19.9 s (copied pages skipped), byte-identical |
| UF2 drive (GPREGRET 0x57) | unchanged |

End to end on the DK: the EnOcean gateway, updated from 0.1.0 to 0.1.0+1 and triggered over MQTT. 800 KB were downloaded in 2:36 with progress on MQTT, then installed, followed by NotifyUpdateApplied and "applied". The bootloader copied in 7 s, since only 3 of 196 pages differed. Also checked:

- matter-mqtt rejects a non-`.ota` body, the same or an older version, and path traversal;
- the idle watchdog and cancel;
- the web UI.

## Security

Anyone who can publish to `matter/+/ota/set` or reach the web UI can install firmware. The image is sent unsigned, and SHA-256 only catches corruption. So:

- give only matter-mqtt's own user and an admin user write access to `matter/+/ota/set` in the mosquitto ACL;
- keep the web UI on localhost (the default) or on a trusted network.

A possible later step: an Ed25519 signature over the image, with the public key in the bootloader, which checks it before copying.

## Limits

- **No rollback** if the new app boots but hangs. The UF2 drive is still the way out. A later version could keep the previous image in the free QSPI space and count boots until the app confirms.
- **Bootloader updates** don't go over OTA. They stay `BOOTLOAD.UF2` / `update-*.uf2` over USB.
- **One controller process:** run the provider inside the matter-mqtt process that holds the fabric, never as a second process on the same `controller.bin`. The gateway reuses any session to the provider's node ID, so a session left over from another process breaks the update.
