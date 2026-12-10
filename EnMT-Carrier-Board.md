KiCad project, fabrication files, case and generator scripts: [hardware/enocean-carrier](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/hardware/enocean-carrier); file links below point there.

A Pro Micro nRF52840 (nice!nano / SuperMini) soldered onto a small 2-layer board that carries a TCM 515. It replaces the Pro Micro + EnOcean Pi hat with four wires, and is the simpler alternative to the [full custom board](EnOcean-Bridge-PCB).

**Firmware: `make flash APP=enocean-gateway BOARD=enmt`** builds [firmware/enocean-gateway](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/firmware/enocean-gateway) for this board: the Pro Micro UF2 build plus the three status LEDs ([common/boards/enmt_carrier.overlay](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/common/boards/enmt_carrier.overlay)): green LINK = Matter/Thread status, yellow RX = a pulse per received telegram (and Matter Identify), red PWR = on once the TCM answers, blinking while it doesn't. The plain Pro Micro build (`BOARD=promicro-uf2`) runs on it too, with the LEDs dark. **The same board without the TCM runs the BLE gateway:** `make flash APP=ble-gateway BOARD=enmt` (RX pulses per BTHome reading, PWR stays on); leave the TCM, its parts and the whip off, or keep them: the BLE gateway doesn't use the UART. **The Nuki gateway** runs on it the same way (`make flash APP=nuki-gateway BOARD=enmt`): RX is on while it talks to the lock, PWR is on when the lock is reached, blinks slowly while it isn't, fast while it looks for a lock to pair, and flashes briefly while not paired (see [Nuki Gateway](Nuki-Gateway)).

![Board, top](https://raw.githubusercontent.com/BerndDA/enocean-ble-matter-bridge/main/hardware/enocean-carrier/enocean-carrier-top.png)

Status: **v0.4**: schematic and board done, fabrication files exported ([fab/](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/hardware/enocean-carrier/fab)), not ordered yet. Git tags `enocean-carrier-v0.1` … `enocean-carrier-v0.4`. ERC clean; DRC 0 errors, 0 unconnected and schematic parity OK, only silkscreen warnings. Open items are in the repo's [TODO.md](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/TODO.md).

What changed since v0.2:
- **v0.3:** longer TCM 515 pads for hand soldering (footprint `EnOcean:TCM515_HandSolder`), C3 0.45 mm to the right to keep its distance from them.
- **v0.4:** wire pads for an I2C expansion (J2) and a piezo in the lid (J3), an optional 4 MB QSPI flash (U3) on Pro Micro left 5–10, TCM reset on right 5, the schematic redrawn in functional blocks, and the case updated (piezo mount, light-pipe block, pockets for the new solder joints).

The flash holds the image for [Matter OTA](Matter-OTA): the `enmt` build and the bootloader use it (tested on the first v0.4 board). The I2C and piezo pins are wired but not yet used by the firmware.

## Why a carrier

The Pro Micro brings the hard parts: the nRF52840 with its RF match and 2.4 GHz antenna, USB, the 3.3 V regulator and the UF2 bootloader. The carrier only needs the TCM 515 and a handful of small parts. That means 2 layers, no fine pitch and no via in pad; JLC places the small parts, you solder the two modules.

Compared with the custom board: about €20–25 per board instead of €40–55, but bigger (46.5 × 33.4 mm, with the module 2.5 mm above the carrier on its pin headers).

## Pin map

| Function | Pro Micro pin (from the USB end) | nRF52840 | Connects to |
| --- | --- | --- | --- |
| 3.3 V | right 4 (VCC) | regulator output | FB1 → TCM VDD; LED anodes; pull-ups; flash |
| GND | left 3, left 4, right 2 | — | GND pours |
| Reset | right 3 (RST) | P0.18 | SW1 (small SMD button) to GND: press = reset, double-tap = UF2 bootloader |
| UART TX → TCM | right 12 | P0.09 | TCM 515 pin 20 UART_RX |
| UART RX ← TCM | right 11 | P0.10 | TCM 515 pin 21 UART_TX |
| Function button | left 12 | P1.06 | SW2 to GND: hold 6 s for a factory reset |
| Status LEDs | right 10 / 9 / 8 | P1.11 red, P1.13 green, P1.15 yellow | 3.3 V → LED D1 / D2 / D3 → R4 1 kΩ / R5 330 Ω / R6 1 kΩ → pin; **active low** |
| TCM reset | right 5 | P0.31 | TCM 515 pin 24 nRESET (unused by today's firmware; the TCM's pull-up wins). P0.31 is "low frequency I/O only": fine for a reset line |
| I2C SDA / SCL | left 1 / left 2 | P0.06 / P0.08 | J2 pads 3 / 4, R9 / R10 4.7 kΩ pull-ups |
| Piezo | right 6 / right 7 | P0.29 / P0.02 | R7 / R8 100 Ω → J3 pads 1 / 2 (driven in antiphase) |
| Flash QSPI SCK / IO0 / IO1 / CSN / IO2 / IO3 | left 5 / 7 / 6 / 8 / 9 / 10 | P0.17 / P0.22 / P0.20 / P0.24 / P1.00 / P0.11 | U3 CLK / DI / DO / CS / pin 3 / pin 7 (R11 10 kΩ pull-up on CS) |

Left free: P1.04 (left 11), "low frequency I/O only". The pins next to the module's antenna (left 8–12) can only be reached by tracks along the board edge, two lanes per layer, and all four lanes are taken (flash CS / IO2 / IO3, function button).

**Why these pins for the flash:** the nRF52840 Product Specification marks 21 GPIOs "Standard drive, low frequency I/O only" (up to 10 kHz), among them every pin of the Pro Micro's right row and left 11–12. Nordic's recommended QSPI pins are P0.18 (CSN), P0.19 (SCK), P0.21, P0.22, P0.23 and P1.00; of those only P0.22 and P1.00 reach the headers. Left 5–10 are the six header pins without the low-frequency restriction, so the flash gets all of them; with high drive set on them, as the spec asks for QSPI.

The full header order, from [TinyGo's nice!nano pin list](https://tinygo.org/docs/reference/microcontrollers/boards/nicenano/), matches the classic Pro Micro layout. **Before soldering, check it against your module's silkscreen**: RAW, GND, RST and VCC must be the top four pins of the right column with the USB end up and the components facing up. Square pad = pin 1 = P0.06.

**nice!nano v2 with 13 pins per side:** current nice!nano v2 boards have one more pin at the top (USB end) of each side, B+ and B-, for a LiPo battery only. The carrier uses only the 2 × 12 rows below them; per the [nice!nano docs](https://nicekeyboards.com/docs/nice-nano/getting-started/), put no header on B+ / B-, they stay free. Line up the 12-pin headers with the RAW/P0.06 row, not with the top pins. Because of that extra row, pin 1 is 3.81 mm from the module's USB edge (classic Pro Micro footprints: about 2.7 mm). The footprint uses the nice!nano v2 geometry (module 18 × 33.02 mm, from [bstiq/nice-nano-kicad](https://github.com/bstiq/nice-nano-kicad)), so the module's USB end is flush with the carrier's top edge; the silkscreen circles at the top mark B+ / B- (no hole on the carrier). A SuperMini or other clone may differ by a millimetre or so: check that its USB end lines up with the board edge.

On a nice!nano, VCC is switched off while P0.13 is high. The firmware doesn't drive P0.13, and the TCM on VCC works today with the Pi hat.

## Circuit

The circuit follows the TCM 515 User Manual v1.22; details and sources are in the custom board's [EnOcean Bridge PCB](EnOcean-Bridge-PCB#tcm-515-user-manual-v122).

![Schematic](https://raw.githubusercontent.com/BerndDA/enocean-ble-matter-bridge/main/hardware/enocean-carrier/enocean-carrier.png)

The schematic has two blocks: the Pro Micro with everything wired to its pins (I2C, buttons, piezo, LEDs, flash), and the TCM 515 with its supply filter, baud strap and RF path. They connect through the TCM_TX / TCM_RX / TCM_NRESET labels.

- **TCM VDD:** ferrite bead FB1 (600 Ω at 100 MHz) from the Pro Micro's 3.3 V, then C1 22 µF + C2 100 nF at the pin.
- **TCM nRESET:** C3 100 nF to GND at the pin, plus a link to P0.31.
- **nTURBO:** R1 10 kΩ pull-up (57600 baud at power-up). JP1 is an open solder jumper to GND that would select 460800 baud; leave it open.
- **868 MHz:** RF_50 → node.
  - R2 0 Ω up to the whip hole (86 mm wire, as certified). The hole takes wire up to 1.5 mm (1.8 mm drill, 3.2 mm pad), e.g. 1.5 mm² solid copper.
  - R3 0 Ω (not fitted) to the u.FL J1 (not fitted), as the alternative.
  - C4 shunt pad (not fitted) for tuning.
  - The line is 1.0 mm wide with a 0.2 mm gap to the pour (~54 Ω on 1.6 mm FR4; 1.2 mm would be 50 Ω), necked to 0.6 mm between the GND pads 1 and 3 next to RF_50.
- **Two buttons**, SMD tactile switches XKB TS-1187A-B-A-B (5.1 × 5.1 mm, 1.5 mm tall, 160 gf, 0.25 mm travel; LCSC C318884, the only tactile switch in JLC's basic library): SW1 on the Pro Micro's RST, SW2 on P1.06 (function button).
- **Status LEDs:** three single 0805 LEDs in a column, 4 mm apart, each under its own 3 mm light pipe, all from JLC's basic library: D1 red (NationStar NCD0805R1, C84256), D2 green (KT-0805G, C2297), D3 yellow (KT-0805Y, C2296). No blue LED is in the basic library, so yellow takes its place. Anodes on 3.3 V, each cathode through its resistor to a Pro Micro pin: red R4 1 kΩ on P1.11, green R5 330 Ω on P1.13, yellow R6 1 kΩ on P1.15. A pin pulled low lights its LED, about 1.3 mA each for red and yellow, about 2 mA for the (much brighter) green. The firmware dims green and red with PWM: the apps run them at 3 % and 40 % duty when on (green is steady when connected), the bootloader lets green peak at about 8 % while it fades (see [Boards](Boards), [Bootloader](Bootloader)). The first v0.2 had a 3528 RGB LED here (commit 2b49487).
- **I2C expansion (J2):** four 2.54 mm wire pads in Qwiic / STEMMA QT pin numbering (1 GND, 2 3V3, 3 SDA, 4 SCL), with 4.7 kΩ pull-ups R9 / R10. No connector on the board: solder a Qwiic pigtail (JST SH plug on one end, bare wires on the other; black GND, red 3V3, blue SDA, yellow SCL) and any Qwiic sensor plugs onto it. Breakout boards usually bring their own pull-ups; in parallel that stays fine for 100 / 400 kHz.
  - **External TCM on J2:** without the TCM 515, J2 can take an EnOcean Pi hat (TCM 310) on a 4-wire cable, built with `TCM=j2` ([Boards](Boards)): J2 1 GND → Pi header pin 6, 2 3V3 → pin 1, 3 SDA (P0.06, nRF TX) → pin 8 (module RXD), 4 SCL (P0.08, nRF RX) → pin 10 (module TXD). The pull-ups R9 / R10 stay: a UART idles high. The hat doesn't fit in the case. Don't fit the TCM 515 on such a board.
- **Piezo (J3):** two wire pads for a piezo disc in the lid. Two GPIOs drive it in antiphase, which doubles the swing; R7 / R8 100 Ω limit the edge current into the piezo's capacitance and take the voltage spikes a knock on the disc produces.
- **SPI flash (U3, optional):** Winbond W25Q32JVSNIQ, 4 MB, SOIC-8 150 mil, with C5 100 nF and R11 10 kΩ pull-up on CS (keeps it deselected while the nRF52840 boots). All four data lines go to the nRF52840 for its QSPI peripheral (quad read and program). The IQ variant ships with the QE bit set, so pins 3 / 7 are IO2 / IO3 rather than /WP / /HOLD; no external pull-ups (no room next to the antenna). Firmware that only talks plain SPI to it can turn on the GPIO pull-ups on P1.00 / P0.11. It holds the [Matter OTA](Matter-OTA) image slot (header at 0x0, 888 KB slot at 0x1000), and the rest is free, for example for a LittleFS store. Leave U3 off the order and nothing else changes: firmware that expects it just finds no device.
- **No test pads.** The TCM's UART can be probed at the Pro Micro pins. TCM TP1–TP3 stay unconnected (EnOcean recommends pads there for their own debugging).

## Board

[enocean-carrier.kicad_pcb](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/enocean-carrier.kicad_pcb): 46.5 × 33.4 mm, 2 layers, 1.6 mm, GND pours on both sides.

- **The Pro Micro** sits on the left: USB end flush with the top edge, antenna end flush with the bottom edge. Its footprint ([../lib/Modules.pretty](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/hardware/lib/Modules.pretty)) keeps all copper out from between the header rows under the antenna end: the last 12.5 mm of the module (from pins 9/21 down, both layers). Its courtyard covers only the two header rows: the module sits 2.5 mm up on its headers, so low parts fit underneath.
- **Under the Pro Micro** (between the header rows, above the antenna zone): U3 (1.75 mm tall), C5, R11, the I2C pull-ups R9 / R10 and the piezo resistors R7 / R8. JLC places them before you solder the module on.
- **The TCM 515** stands upright next to it (rotated 270°). VDD and UART are at its bottom edge, a few millimetres from the Pro Micro's P0.09/P0.10. RF_50 is at its top edge, facing the whip pad in the top-right corner and the u.FL at the right edge below it (so a pigtail leaves the board directly), as far as possible from the 2.4 GHz antenna. No top copper under the module (keepout in its footprint), and no top tracks along its top pads, so GND pads 1 and 3 next to RF_50 keep their spokes to the pour.
- **TCM pads for hand soldering:** every pad is 2.0 mm long, 0.65 mm past the module edge (the manual's 1.5 mm reach only 0.15 mm past it), so the iron gets at pad and castellation together. Inner pad ends as in the manual.
- **Wire pads:** J2 (I2C) along the top edge above the TCM, SCL SDA 3V3 GND from left to right (square pad = pin 1 = GND, on the right); J3 (piezo) below the TCM's bottom-left corner, above H1. 0.9 mm holes, 1.6 mm pads; labels on the back silkscreen.
- **The parts around the TCM:** C2, C1 and FB1 in a row below it at VDD; R1/JP1 (nTURBO), the three LEDs in a column at the right edge (4 mm apart, for one light pipe each) with R4–R6 to their left, and C3 (nRESET) at its right edge; the two buttons side by side along the bottom edge, same orientation: FUNC (SW2) left, RESET (SW1) right.
- **Rules:** JLC 2-layer limits with margin: 0.15 mm track/clearance minimum, 0.25 mm default tracks, 0.6/0.3 mm vias, all vias tented.

Pictures: [top](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/enocean-carrier-top.png), [bottom](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/enocean-carrier-bottom.png), [TCM pads to solder](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/enocean-carrier-tcm-solder.png), [schematic](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/enocean-carrier.png). The 3D model [enocean-carrier.glb](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/enocean-carrier.glb) opens in [hardware/pcb-viewer.html](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/pcb-viewer.html), with the Pro Micro, case base, lid, push pins, USB-C plug, piezo and whip as parts to show or hide.

## How it's built

Same pipeline as the custom board; the tools are copies adapted to 2 layers:

- [tools/design.py](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/tools/design.py): parts, values, pin → net map, and the sheet layout (blocks, wires, net tags, rotated / mirrored symbols). [tools/gen_schematic.py](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/tools/gen_schematic.py) writes the schematic, and [tools/check_netlist.py](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/tools/check_netlist.py) checks KiCad's netlist against it pin by pin.
- [tools/placement.py](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/tools/placement.py) and [tools/gen_pcb.py](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/tools/gen_pcb.py): board, footprints linked to the schematic, pours, rules, the 868 MHz path, fixed GND vias / links the router must keep, and the keepout along the TCM's top pads. It refuses to overwrite a routed board without `--force`.
- [tools/route.py](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/tools/route.py): Freerouting (`autoroute.py`), then GND stitching (`stitch.py`), then DRC.
- [tools/sync_fields.py](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/tools/sync_fields.py): copies changed symbol fields (LCSC, MPN) onto the routed board without touching tracks.
- [tools/export_fab.py](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/tools/export_fab.py): Gerbers, drill, BOM and CPL for JLCPCB (see [Ordering](#ordering-at-jlcpcb)).
- [tools/render_tcm_solder.py](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/tools/render_tcm_solder.py): the TCM solder map (needs Pillow).

```sh
cd hardware/enocean-carrier
KPY=/Applications/KiCad/KiCad.app/Contents/Frameworks/Python.framework/Versions/Current/bin/python3
python3 tools/gen_schematic.py && python3 tools/check_netlist.py
$KPY tools/gen_pcb.py --force && python3 tools/route.py
$KPY tools/sync_fields.py          # after changing only part numbers / fields
python3 tools/export_fab.py
tools/render_png.sh
python3 tools/render_tcm_solder.py
tools/render_case.sh glb           # 3D model for the viewer
```

Freerouting's result can change with small placement changes: moving C2 by 0.6 mm once left a connection open, v0.4's new tracks first cut off the ground around the TCM's bottom-left corner and left FLASH_IO2 open because it didn't pack the edge lanes beside the antenna; gen_pcb.py now draws those lanes itself. Check DRC after every run. Once the board is edited by hand, stop using `--force`.

## Ordering at JLCPCB

`python3 tools/export_fab.py` writes [fab/](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/hardware/enocean-carrier/fab):

| File | Use |
| --- | --- |
| [enocean-carrier-gerbers.zip](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/fab/enocean-carrier-gerbers.zip) | Gerbers + Excellon drill; upload this as the PCB |
| [enocean-carrier-bom.csv](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/fab/enocean-carrier-bom.csv) | BOM for PCB assembly (JLC columns: Comment, Designator, Footprint, LCSC Part #) |
| [enocean-carrier-cpl.csv](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/fab/enocean-carrier-cpl.csv) | Placement for PCB assembly (Designator, Mid X, Mid Y, Layer, Rotation) |

**PCB:** 2 layers, FR-4 TG135, 1.6 mm (the RF line and the case assume it), 1 oz, green, lead-free HASL, single PCB (no panel, no edge rails or fiducials, no castellated holes: the TCM is castellated, not the carrier). Via covering: tented. Min via hole 0.3 mm. Everything else default; no impedance control or via-in-pad needed. Economic assembly only allows some colours and finishes: with other choices JLC greys "Economic" out and quotes "Standard" (~$51 instead of ~$15 for the assembly).

**Assembly (optional):** "PCB Assembly", Economic, top side.
- **JLC places 21 parts (16 BOM lines)**: FB1, C1, C2, C3, C5, R1, R2, R4–R11, D1–D3, SW1/SW2 and U3. All are from JLC's basic library except U3 (extended: one fee of about $3). Check the LED polarity in JLC's placement preview: the cathode (pad 1) faces left, towards the resistors.
- **Flash variant:** only W25Q32JV…**IQ** or …**JQ** (QE set at the factory). Don't accept an IM / JM substitute: those ship with QE = 0, where pin 7 is a live /HOLD input and this board has no pull-up on it.
- **Without the flash:** untick U3 in JLC's BOM step; C5 and R11 can stay. That saves the extended-part fee and about $1.60 per board. U3 is a large SOIC-8 and easy to solder later by hand.
- **Not in the order:**
  - U1 (Pro Micro on headers) and U2 (TCM 515): you solder those.
  - J2, J3: bare wire pads.
  - R3, J1, C4: not fitted (u.FL option).
- **Placement check:** JLC's preview shows every part on its pads before you confirm. Check the button, U3's pin 1 and the 0805 parts there; rotations should need no correction.
- **Paste on unpopulated pads:** the stencil also puts paste on the TCM 515 pads and the empty u.FL pads, so they come back tinned. That makes hand-soldering the TCM easier.

**Quote, 5 boards (2026-11-25, before shipping and VAT):**

| Item | Cost |
| --- | --- |
| PCBs, 2 layers (incl. $1.10 lead-free HASL, $4 special offer) | $5.10 |
| Assembly setup + stencil | $8.24 + $1.55 |
| Parts placed by JLC (16 lines, U3 about $1.64 each of it) | $8.72 |
| Extended-part fee (U3) | $3.09 |
| SMT placement + nitrogen reflow | $0.44 + $0.91 |
| Shipping to Germany | ~$10–20 |

That's $28 plus shipping for 5 assembled carriers (about $17 without U3). Add 5 × TCM 515 (Digi-Key, ~€12.50 each), Pro Micros (their 2 × 12-pin headers usually come with them), and wire for the whip.

## Parts (per board, hand-soldered)

| Ref | Part | Note |
| --- | --- | --- |
| U1 | Pro Micro nRF52840 (nice!nano v2, SuperMini) | UF2 bootloader ≥ 0.6.1; soldered onto the carrier with its 2 × 12-pin headers (no socket) |
| U2 | EnOcean TCM 515 (868 MHz) | Digi-Key 1084-TCM515, about €12.50; MSL 4: solder within 72 h of opening |
| — | 86 mm wire, up to 1.5 mm thick | whip antenna, into the WHIP hole |
| — | Qwiic pigtail cable (optional) | into J2, for I2C sensors |
| — | Piezo disc 15 mm (optional) | e.g. Murata 7BB-15-6 (15 mm brass, 10 mm ceramic, 6 kHz); wires into J3, disc into the lid |

Placed by JLC (or by hand):

| Ref | Part | LCSC |
| --- | --- | --- |
| FB1 | Ferrite bead 0805, 600 Ω at 100 MHz | C1017 |
| C1 | 22 µF 0805 | C45783 |
| C2, C3 | 100 nF 0805 | C49678 |
| C5 | 100 nF 0603 | C14663 |
| R1 | 10 kΩ 0805 | C17414 |
| R2 | 0 Ω 0805 (whip) | C17477 |
| R4, R6 | 1 kΩ 0603 (red, yellow) | C21190 |
| R5 | 330 Ω 0603 (green) | C23138 |
| R7, R8 | 100 Ω 0603 (piezo) | C22775 |
| R9, R10 | 4.7 kΩ 0603 (I2C pull-ups) | C23162 |
| R11 | 10 kΩ 0603 (flash CS pull-up) | C25804 |
| SW1, SW2 | XKB TS-1187A-B-A-B, 5.1 × 5.1 mm SMD (reset, function) | C318884 |
| D1 / D2 / D3 | LED 0805 red NCD0805R1 / green KT-0805G / yellow KT-0805Y | C84256 / C2297 / C2296 |
| U3 | W25Q32JVSNIQ, 4 MB SPI flash, SOIC-8 150 mil (optional, extended) | C5355146 |
| not fitted | R3 (0 Ω), J1 (Hirose U.FL-R-SMT-1), C4 | u.FL instead of the whip: fit R3 and J1, remove R2 |

## Cost (5 boards, rough, 2026-11-25)

| Item | Cost |
| --- | --- |
| 5 assembled carriers, JLCPCB | ~$28 + shipping ~$10–20 |
| 5 × TCM 515 | ~€63 |
| 5 × Pro Micro nRF52840 (SuperMini clones; a nice!nano costs more) | ~€25–40 |

About €120–150 for five, €25–30 per board.

## Case (3D-printed)

[case/carrier_case.scad](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/case/carrier_case.scad) (OpenSCAD) and the ready STLs in [case/](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/hardware/enocean-carrier/case), rendered by `tools/export_case.sh` (OpenSCAD: `brew install --cask openscad@snapshot`):

| Part | Print |
| --- | --- |
| [carrier_case-plate.stl](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/case/carrier_case-plate.stl) | everything for one print job: base, lid, 4 push pins (2 spares) |
| [carrier_case-base.stl](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/case/carrier_case-base.stl) | upright, no supports |
| [carrier_case-lid.stl](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/case/carrier_case-lid.stl) | already turned upside down, no supports |
| [carrier_case-pin.stl](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/case/carrier_case-pin.stl) | 2×, collar down |

| Closed | Exploded | Open |
| --- | --- | --- |
| ![closed](https://raw.githubusercontent.com/BerndDA/enocean-ble-matter-bridge/main/hardware/enocean-carrier/case/render-closed.png) | ![exploded](https://raw.githubusercontent.com/BerndDA/enocean-ble-matter-bridge/main/hardware/enocean-carrier/case/render-exploded.png) | ![open](https://raw.githubusercontent.com/BerndDA/enocean-ble-matter-bridge/main/hardware/enocean-carrier/case/render-open.png) |

Renders: `tools/render_case.sh` (Blender + Cycles; KiCad's 3D export of the board, the case STLs, and simple stand-ins for the Pro Micro, TCM 515, buttons and whip). Assembly clips: [case/anim.mp4](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/case/anim.mp4) from the buttons side (`tools/render_case.sh anim`, 8 s) and [case/anim-usb.mp4](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/case/anim-usb.mp4) from the USB end, where the acrylic rods drop into the light pipes, a USB-C cable goes in and the LEDs light up: red, green and yellow once each, then green blinks three times (`tools/render_case.sh anim-usb`, 12 s). EEVEE at 32 samples, about 2–3 minutes each; pass a sample count as the second argument (e.g. `anim-usb 16` for a quick draft). `tools/render_case.sh blend` saves the USB clip's scene as [case/enocean-carrier.blend](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/case/enocean-carrier.blend), and `tools/render_case.sh glb` the 3D model for the viewer.

- **Size:** 51.3 × 38.2 × 16.1 mm, for the Pro Micro soldered directly on its pin headers (`pm_mount = "direct"`, the default). For a socketed Pro Micro (female headers) set `pm_mount = "socket"`: about 25 mm tall.
- **Board mounting:** the board lies flat on the 3 mm floor. Pockets 2 mm deep under the two pin rows, the whip pad and the wire pads J2 / J3 take the solder joints: trim the pin and wire ends flush after soldering. No screw: a printed peg (2 mm) on the floor goes up through H1 (between the Pro Micro and the buttons), and a tube under the lid presses the board onto the floor around it; the walls (0.4 mm gap) keep it in place, and the floor is closed. `board_fix = "screw"` in the SCAD file brings back the M2 × 6 mm screw from the top into a hex nut trap on the underside. The USB-C opening is a stadium-shaped hole (12.4 × 6.6 mm, `usb_hole_w`/`usb_hole_h`) around the nice!nano's receptacle, for the cable's plug body; the receptacle stays inside the 0.4 mm wall gap, so the board still goes in from above with the Pro Micro on it.
- **Lid:** held by a friction lip; the logo and "EnMT" engraved on top. The small labels next to the buttons and LEDs (`small_labels`) are off by default: too fine for FDM, fine on MJF / SLS / resin.
  - **Buttons:** two holes with captive push pins. Put them in from below before closing; their collar (5.4 mm) keeps them in, and the tip rests 0.3 mm above the switch (the switch travels 0.25 mm). After closing, check that both pins rattle slightly: if one is stiff, the stack is taller than modelled and the switch stays pressed; raise the 0.3 in `pin_below`. The buttons sit close to the front edge, so the lid's lip is notched around each collar.
  - **LEDs:** one solid block from the lid down to 0.5 mm above the LEDs, joined to the lip, with one 3.2 mm bore per LED for a 3 mm clear acrylic (PMMA) rod. Cut three rods to 10.2 mm (8.2 mm pipe + 2 mm lid; `rod_len`, OpenSCAD echoes it) and press them in from the top until they are flush. Printed holes usually come out 0.1–0.2 mm small, which makes it a press fit. If a rod sits loose, fix it with a drop of glue. Sand the rod ends matte to spread the light into an even dot. Print the lid in an opaque, dark filament: light or translucent plastic lets one LED light up its neighbours' rods.
  - **Piezo:** a ring under the lid over the TCM (`piezo_*`), the only spot with enough height (the ring hangs 2.3 mm and leaves 4.2 mm above the TCM). A 15 mm disc lies ceramic side down on a 0.8 mm ledge, with a 1.2 mm front chamber above it and a 2.5 mm sound hole through the lid: a Helmholtz resonator around 4.5 kHz (estimate; a smaller hole lowers it). Solder the wires to the disc first, then a small dab of glue at the rim in the lip below it (a rim glued all round damps the disc), and route the wires through the notch toward J3.
  - **Whip:** a 3.0 mm hole above the whip pad, so the 86 mm wire (up to 1.5 mm) stands straight up through the lid.
- **u.FL variant:** `sma_hole = true` adds a 6.5 mm hole in the side wall for an SMA bulkhead with a u.FL pigtail.
- **Material:** plastic only near the antennas; no metal parts or metallic filament.

**Before printing, measure your stack:** the height of the Pro Micro above the carrier (`pm_gap`) and of its USB-C (`usb_z`) are estimates. Adjust them, run `tools/export_case.sh`, and check that the USB opening lines up. A quick test print of the base alone shows it.

## Assembly and bring-up

1. Solder the TCM 515 first (castellated pads, iron or hot air), then the small parts and the buttons if JLC didn't. Only 11 of its 31 pads carry a net: GND 1, 3, 6, 15, 23, RF_50 2, UART 20 / 21, VDD 22, nRESET 24, nTURBO 31. Solder all of them (the GND pads next to RF_50 matter for the antenna); the 20 others are NC or test points and can stay dry ([solder map](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/hardware/enocean-carrier/enocean-carrier-tcm-solder.png)). Leave JP1 open.
2. Solder an 86 mm wire into the WHIP hole, standing upright if possible.
3. Optional: a Qwiic pigtail into J2, the piezo's wires into J3 (disc in the lid, see Case).
4. Solder the Pro Micro on with its pin headers (short ends into the carrier, plastic spacer between the boards): USB end at the board edge, components up, square pad = pin 1. Flash it before soldering if you like; it works either way.
5. `make flash APP=enocean-gateway BOARD=enmt`; red PWR must stay on (blinking = no answer from the TCM), and `enocean info` must show the TCM version and base ID. If the TCM stays silent, [spike/tcm-probe](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/spike/tcm-probe) shows its line levels: on the first board, nRESET (pad 24) read low even with the pull-up, so the TCM was held in reset until the joint was reworked.
