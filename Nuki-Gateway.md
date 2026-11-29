The Nuki gateway bridges a Nuki Smart Lock (3rd and 4th generation) to Matter over Thread. It talks to the lock over Bluetooth LE and shows it as two Door Lock endpoints, like the ESP32 bridge [nuki-matter-bridge](https://github.com/BerndDA/nuki-matter-bridge) does over Wi-Fi. It runs on the nRF52840 DK and on the Pro Micro nRF52840 (`BOARD=promicro-uf2`, `BOARD=enmt`; see [Boards](Boards)). Tested with a Smart Lock 4.0 (hardware 8.3, firmware 4.10.5) from Apple Home.

```sh
make flash-erase APP=nuki-gateway      # first time on a DK that ran another app
make flash APP=nuki-gateway BOARD=enmt # Pro Micro with the EnMT bootloader (UF2)
make test APP=nuki-gateway             # Nuki protocol tests on the Mac (needs: brew install libsodium)
```

The product ID is 0x8004 (BLE gateway 0x8002, EnOcean gateway 0x8003). On a UF2 board the settings survive a flash: a board that ran another app needs `matter factoryreset` in the shell, or the button held 6 s.

## Pairing with the lock

1. Commission the gateway as usual ([Commissioning](Commissioning)).
2. In the shell: `nuki pair`. Within 60 s, hold the lock's button for 5 s (pairing mode).
3. The gateway pairs as an **app** named "Thread Gateway" and keeps the pairing in its settings. It reads the lock's name, Nuki ID and versions, and the state.

An app authorization works next to a bridge, so nuki_hub, the ESP32 bridge or the Nuki Bridge can stay paired. `CONFIG_GATEWAY_NUKI_ID_TYPE_BRIDGE` pairs as a bridge instead. The name and ID are `CONFIG_GATEWAY_NUKI_NAME` and `CONFIG_GATEWAY_NUKI_APP_ID`.

`nuki unpair` forgets the pairing on the gateway. Remove the authorization in the Nuki app as well.

The Smart Lock Ultra and 5th generation pair with a PIN and aren't supported; the gateway logs a warning when it sees one in pairing mode.

## In Matter

| Endpoint | Name | Behaviour |
| --- | --- | --- |
| 3 | Door opener | Unlock pulls the latch (Nuki unlatch). It rests in Locked, shows Unlocked for 3 s once the lock has unlatched (also when the door is opened from the Nuki app), and falls back to Locked after 30 s. Lock does nothing. |
| 4 | Front door | Lock and Unlock move the bolt only. Lock state follows the lock and keeps its value while the motor runs; a blocked motor shows as not fully locked. Battery in Power Source. |

Apple Home has no unlatch button and asks for Face ID or the passcode for locks, so the separate opener is the safe way to open the door: see the ESP32 bridge's [open-door-control.md](https://github.com/BerndDA/nuki-matter-bridge/blob/main/docs/open-door-control.md). The names are `CONFIG_GATEWAY_NUKI_LOCK_LABEL` and `CONFIG_GATEWAY_NUKI_OPENER_LABEL`. Both endpoints always exist, and are unreachable while the gateway isn't paired.

## Shell

| Command | Purpose |
| --- | --- |
| `nuki status` | Pairing, beacon signal, lock name and versions, last state and battery, request counters |
| `nuki pair` | Pair with a lock in pairing mode |
| `nuki unpair` | Forget the pairing |
| `nuki lock`, `nuki unlock`, `nuki unlatch` | Lock actions (`unlatch` opens the door) |
| `nuki state`, `nuki info` | Read the state, or name, Nuki ID and versions, now |

`nuki status` also shows the connections to the lock (attempts, failures, last disconnect reason) and the beacon scan (on or off, advertisements received). Results appear in the log; with the board away from USB, follow it with `make netlog`.

## Status page and LEDs

The status page (`http://[<gateway IPv6>]/`, see [Status Page and Network Log](Status-Page-and-Network-Log)) shows the lock with its state, door sensor and battery, what the two Matter endpoints report, and the Bluetooth link: beacon signal, lock address, authorization, lock firmware, requests and connections with failures, the last disconnect reason and the beacon scan.

On the [EnMT carrier](EnMT-Carrier-Board):

| LED | Pattern | Meaning |
| --- | --- | --- |
| green LINK | as in all apps | Matter/Thread status |
| yellow RX | on | a connection to the lock is open (a command or a read) |
| red PWR | on | paired, the lock is heard and the last request went through |
| red PWR | fast blink | looking for a lock in pairing mode (`nuki pair`) |
| red PWR | slow even blink | paired, but the lock isn't reached: no beacon for 60 s, or the last request failed to connect |
| red PWR | short flash per second | not paired |

## How it works

- Every request is one short connection: connect, discover the Nuki service, subscribe to indications, exchange the messages, disconnect. A lock action is a challenge, the action, "accepted", "complete", and then a state read on the same connection, about 2 s in all.
- Between requests a passive scan (25 % duty, so Thread keeps its radio time) watches the lock's iBeacon. When it flags new state, the gateway reads it; this is how operations from the Nuki app, the keypad or the button show up. A poll every 10 minutes covers missed beacons.
- A failed connection, a missing reply or a busy lock is retried (3 attempts for actions).
- The protocol code ([nuki_proto.c](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/nuki-gateway/src/nuki/nuki_proto.c)) follows the Nuki Smart Lock API v2 as implemented by NukiBleEsp32 (MIT). Crypto: [TweetNaCl](https://tweetnacl.cr.yp.to) (public domain) for Curve25519 and XSalsa20-Poly1305, HMAC-SHA256 on PSA. The host tests open the gateway's messages with libsodium and play the lock's side of the pairing.
- The Door Lock cluster is served from the gateway's code (attributes through the bridge's external storage, commands through a CommandHandlerInterface), not by the SDK's door lock server, which needs no change to the data model.

## Range

The connection needs a better signal than the beacon. At about -85 dBm, half of the connections failed while being set up (disconnect reason 0x3e); next to the door they work at once. Place the gateway within a few metres of the lock. `nuki status` shows the beacon's signal, and the log the disconnect reason of every failed connection: 0x08, 0x3e and 0x02 (lock not found within 10 s) point to range, 0x16 is the gateway closing a connection after a successful exchange. The status page shows the same, and red PWR blinks slowly while the lock isn't reached.

On a bare Pro Micro there is no Matter OTA: a firmware update needs USB, while the commissioning and the pairing survive it. On the EnMT carrier v0.4 (`BOARD=enmt`) it updates over Thread, see [Matter OTA](Matter-OTA).
