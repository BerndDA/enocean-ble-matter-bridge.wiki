The gateway scans continuously for BTHome v2 advertisements (25 % duty cycle, so Thread keeps most of the radio time). A device heard for the first time is added automatically and stored, so it keeps its endpoints across reboots:
- **Sensors** (pvvx firmware) become a Temperature Sensor and a Humidity Sensor endpoint, named `Sensor XXXX` after the last two bytes of the address.
- **eQ-3 thermostats** (eq3-custom-fw) become one Thermostat endpoint with room temperature, target, Off/Heat, valve opening and battery. A target or mode set from Matter is sent to the thermostat over one short GATT connection (7–14 s until it has it) and also switches it to manual mode. The thermostat's pairing PIN must be off.

  A thermostat renamed with eq3-custom-fw airs `eQ3-<name>`, and is named `<name>` in Matter (`eQ3-Dusche` becomes `Dusche`). The name comes in scan responses, so a new thermostat is added only after up to 20 s of active scanning (`CONFIG_GATEWAY_EQ3_NAME_WAIT_S`). Without a name it gets `Thermostat XXXX`. The gateway then keeps looking every 10 minutes (`CONFIG_GATEWAY_EQ3_NAME_RETRY_MIN`, 20 s active scan each), renames it once the name is heard, and stores the new label. Far thermostats may never be heard well enough for that.

Each device shows manufacturer, model and its Bluetooth address as serial number. A device is reported unreachable after 10 minutes without packets; its last values stay readable, so Apple Home shows "No Response". After a restart, a sensor reports no value until its first packet arrives.

Shell commands (in nRF Terminal, 115200 baud):

| Command | Purpose |
| --- | --- |
| `gateway seen` | All BTHome devices heard, with their latest values (thermostats on a second line) |
| `gateway sensors` | Devices bridged to Matter, with endpoints and reachability |
| `gateway remove <addr>` | Remove a device (for example a neighbour's) and ignore it from now on |
| `gateway unignore <addr>` | Allow an ignored device to be added again |
| `gateway ignored` | List ignored addresses |
| `gateway target <addr> <celsius>` | Set an eQ-3 thermostat's target, for tests (4.5 = off) |
| `gateway pause <s>` | Pause the background scan for measurements (`0` resumes) |
| `gateway identity` | Chip ID, serial number and Matter setup code (also in release builds) |
| `gateway bootloader` | Pro Micro (UF2) only: restart into the UF2 bootloader |

`make term` opens the shell from a terminal.

Settings in [Kconfig](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/ble-gateway/Kconfig): `GATEWAY_BTHOME_AUTO_ADD`, `GATEWAY_BTHOME_MAX_SENSORS` (default 10), `GATEWAY_BTHOME_UNREACHABLE_TIMEOUT_S` (default 600), the scan window and interval, and for thermostats `GATEWAY_EQ3_TARGET_SETS_MANUAL`, `GATEWAY_EQ3_ATTEMPTS` and the timeouts.

Parser tests run on the Mac: `make test`.
