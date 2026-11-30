The EnOcean gateway bridges EnOcean actuators that are already taught in to a TCM 310/515 module: each one becomes an On/Off Light or On/Off Plug-in Unit endpoint in Matter. It runs on the nRF52840 DK and on the Pro Micro nRF52840 (`BOARD=promicro-uf2` or `BOARD=promicro`, see [Pro Micro nRF52840](Boards)), with the module (for example on an EnOcean Pi hat) on a UART. The protocol work is in [spike/enocean-tcm](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/spike/enocean-tcm/README.md).

| EnOcean Pi (Pi header pin) | DK | Pro Micro |
| --- | --- | --- |
| 1 (3.3 V) | VDD | VCC (3.3 V) |
| 6 (GND) | GND | GND |
| 8 (module RXD) | P1.02 (Arduino D1) | P0.09 |
| 10 (module TXD) | P1.01 (Arduino D0) | P0.10 |

```sh
make flash-erase APP=enocean-gateway   # first time on a board that ran the BLE gateway
make flash APP=enocean-gateway
make test APP=enocean-gateway          # ESP3/EEP parser tests on the Mac
```

Use `flash-erase` when switching a board from one app to the other: otherwise the new app finds the other app's commissioning and bridged devices. Both apps derive the same setup code from the chip ID, but have different product IDs (0x8002 BLE, 0x8003 EnOcean).

Actuators are added in the shell, with the sender ID offset they were taught in with (sender ID = TCM base ID + offset):

```
enocean add 0188EA75 eltako 6 light Flur
enocean add 05017E43 d2 9 plug Kuechenradio
```

| Command | Purpose |
| --- | --- |
| `enocean info` | TCM version, base ID, receive and send counters |
| `enocean seen` | Senders heard since start, with signal strength |
| `enocean list` | Bridged actuators: endpoint, kind, state, power (D2-01) |
| `enocean add <id> eltako\|d2 <offset> light\|plug <name>` | Bridge an actuator; it keeps its endpoint across restarts |
| `enocean lamps <id> <step offset> <name>` | One extra endpoint per contact of a two-channel Eltako in series-switch mode |
| `enocean remove <id>` | Remove it (and its lamps) from Matter |
| `enocean switch <id> on\|off [1\|2]` | Switch it, or one of its lamps, from the shell |

The status page (see [Sensors and thermostats](BLE-Gateway)) shows the actuators with their lamps and power, the TCM and the senders heard.

All `make` and shell commands of the EnOcean gateway are collected in [EnOcean Gateway Commands](EnOcean-Gateway-Commands).

- **Eltako** actuators are switched like by a rocker (one RPS press from the sender ID: `0x30` on, `0x10` off) and confirm with F6 telegrams. Their state is unknown after a restart until they switch once.
- **Two-channel Eltako** actuators (FMS61NP) confirm each contact on its own: `0x70`/`0x50` is contact 1 on/off, `0x30`/`0x10` contact 2. The actuator's endpoint is on while any contact is on. In series-switch mode (SS1: off, contact 1, contact 2, both) a radio sender can't address one contact, so `enocean lamps` adds one endpoint per contact that the gateway reaches by stepping: it presses a second sender, taught in as series-switch pushbutton (lower dial on the pushbutton symbol), until both contacts are as wanted, about 1 s per step. All on and all off go through the actuator's own (central) sender. The wall switch keeps working, and every endpoint follows it.
- **D2-01** actuators get addressed commands (set output, status query). The gateway asks for their state at start and repeats the query until they answer (30 s, doubling up to 10 min).
- **D2-01** endpoints are also Electrical Sensors: the Electrical Power Measurement cluster reports the load's active power, which the gateway asks for after every status answer (and which actuators set up for it report on their own). Apple Home shows it in the accessory's details, as do Home Assistant and other Matter controllers; `enocean list` shows it too.
- A command from Matter sets the endpoint at once; the actuator's confirmation corrects it if it didn't switch. Telegrams from the gateway's own sender IDs (base ID .. base ID + 127) that come back through repeaters are ignored.
- Never change the base ID of the TCM in use: every actuator taught in to it would have to be taught in again. A replacement TCM takes the actuators over with `enocean baseid <old base ID> confirm` (see [EnOcean gateway commands](EnOcean-Gateway-Commands#replacing-the-tcm)).
