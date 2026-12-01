## Status page

All gateways, release builds included, serve a read-only status page on port 80: `http://<Thread extended MAC>.local/` from the home network (the hostname Matter registers with the border router; `dns-sd -L <instance> _matter._tcp` shows it), or `http://[<gateway IPv6>]/`. `make hosts` ([scripts/matter-hosts.py](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/scripts/matter-hosts.py)) lists all Matter nodes on the network with hostname, global and ULA IPv6 addresses and, for the gateways, the status page link, board, firmware and Thread role. The BLE gateway's page shows the bridged sensors and thermostats with their values (target, valve, mode, flags), battery, signal and reachability, the devices heard, Thread, Matter heap, uptime, firmware and the Matter controllers; The Nuki gateway's page shows the lock (state, door sensor, battery, the two Matter endpoints) and the Bluetooth link to it (beacon signal, requests and connections with failures, the last disconnect reason, the beacon scan). Each page refreshes every 5 s, and `/api/status` returns the same as JSON. `/metrics` has it in Prometheus format, see [Metrics](Metrics). It runs on OpenThread's TCP, so OpenThread is built from source (the prebuilt library has no TCP); the page is gzip-compressed into the firmware. Code: [common/web/](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/firmware/common/web), the page in `src/web/index.html` of each app.

## Log over the network

Debug builds send their console output over UDP to a receiver anywhere on the home network, so a gateway on a USB charger can be watched without a cable:

```sh
make netlog                 # finds the gateway, prints its log until Ctrl-C
make netlog SERIAL=9E749B   # with several gateways: pick one by serial number
make netlog DEBUG=1         # include debug lines (much more Thread traffic)
```

[scripts/netlog.py](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/scripts/netlog.py) finds the gateway through its Matter mDNS records (`dns-sd`, the same path Apple Home uses) and subscribes on UDP port 5140. Nothing needs configuring on either side, and the Mac's address may change. The gateway sends only while a receiver renews its subscription (every 5 s; it lapses after 60 s), info lines and above by default, at most one datagram of 480 bytes per 100 ms. After a gateway restart the log resumes with the next renewal, so the first few seconds of the boot log only show on the console. An idle gateway logs very little. Release builds have no log output. Details: [common/netlog/net_log.h](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/common/netlog/net_log.h).

## Measurements

For RAM, stack and radio measurements: `make diag-flash`, then `make measure` (add `THERMOSTAT=<addr>` to send thermostat commands) and `make summary`. See [Measurements](Measurements).
