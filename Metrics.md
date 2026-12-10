All gateways, release builds included, serve Prometheus metrics at `http://[<gateway IPv6>]/metrics`, next to the [status page](Status-Page-and-Network-Log). A Prometheus (or Grafana Alloy, VictoriaMetrics) on a host with a route into the Thread network scrapes them; a ready stack with dashboards is in [spike/metrics-stack](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/spike/metrics-stack).

## Format

Prometheus text format 0.0.4 (`Content-Type: text/plain; version=0.0.4`), with `# TYPE` lines but no `# HELP` (saves flash). Gauges and counters only, integer values except where a unit asks for decimals (`21.53` °C, `2.950` V). Counters (`_total`) count since boot and restart at 0; `rate()` and `increase()` handle that. Text values are labels of an `_info` metric whose value is always 1 (`gateway_info{version="0.1.0",...} 1`).

No new buffer for it: the output goes through the status JSON buffer (`CONFIG_GATEWAY_WEB_JSON_BUFFER`, 6 KB) in chunks. Each chunk runs the writer again on the Matter thread and keeps the lines from the first one not yet sent; the body has no `Content-Length` and ends with the connection. A scrape is 3 KB (Nuki) to 11 KB (BLE gateway with 8 sensors and thermostats), two chunks at most, and takes 0.5–4 s over Thread; keep the scrape timeout at 10 s. If a device appears between two chunks, the lines after it shift: that one scrape gets a duplicate or missing line, the next is fine.

The JSON page and the metrics share the buffer. A request that finds it in use waits and is answered next (oldest first, within the 15 s connection timeout), so the page and a scraper never get an error from each other.

Code: [common/web/metrics.h](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/common/web/metrics.h) (writer), [common/web/web_server.cpp](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/common/web/web_server.cpp) (chunks, queue), `src/web_status.cpp` of each app (its metrics). Host test: `make test` (firmware/common/tests/host/metrics).

## Metrics

`instance` and `job` come from the scrape configuration. Device metrics have only the labels named here; per-device information that doesn't change goes into the device's `_info`.

### All gateways

| Metric | Type | Labels / notes |
|---|---|---|
| `gateway_info` | info | `app` (enocean, ble, nuki), `version`, `sdk`, `board`, `boot_reason` |
| `gateway_uptime_seconds` | gauge | drops to 0 at a restart |
| `gateway_boots_total` | counter | Matter's reboot count, kept across restarts |
| `gateway_heap_free_bytes`, `gateway_heap_used_bytes` | gauge | Matter heap |
| `gateway_heap_high_watermark_bytes` | gauge | 0 on these boards (not tracked) |
| `gateway_thread_info` | info | `role`, `network`, `channel`, `pan_id`, `partition` |
| `gateway_thread_parent_rssi_dbm`, `gateway_thread_parent_lqi` | gauge | only as a child |
| `gateway_thread_neighbors` | gauge | |
| `gateway_thread_best_neighbor_rssi_dbm` | gauge | strongest neighbor, if any |
| `gateway_matter_commissioning_open` | gauge | 0/1 |
| `gateway_matter_subscriptions` | gauge | active Matter subscriptions |
| `gateway_matter_fabric_info` | info | `index`, `vendor_id`, `label` |

### EnOcean gateway

| Metric | Type | Labels / notes |
|---|---|---|
| `enocean_tcm_up` | gauge | 1 while the TCM answers (base ID known) |
| `enocean_tcm_info` | info | `app_version`, `base_id` |
| `enocean_tcm_base_id_changes_left` | gauge | 255 = unknown |
| `enocean_tcm_received_telegrams_total`, `enocean_tcm_sent_telegrams_total` | counter | |
| `enocean_tcm_crc_errors_total` | counter | `part` = header, data |
| `enocean_tcm_rx_overruns_total`, `enocean_tcm_send_errors_total` | counter | |
| `enocean_device_info` | info | `endpoint`, `id`, `name`, `kind` (eltako, d2), `type` (light, plug), `lamp` |
| `enocean_device_on` | gauge | 0/1; none until the state is known |
| `enocean_device_power_watts` | gauge | devices that measure power |
| `enocean_device_rssi_dbm`, `enocean_device_last_seen_age_seconds` | gauge | once heard |
| `enocean_device_stepping` | gauge | Eltako lamps: the gateway is stepping the actuator |
| `enocean_device_telegrams_total` | counter | telegrams from the device's sender ID |
| `enocean_seen_senders` | gauge | senders in the "heard" table (their IDs are not exported) |

Device metrics have the labels `endpoint`, `id`, `name`: the two lamps of an Eltako FMS61 share its ID, so the endpoint tells them apart.

### BLE gateway

| Metric | Type | Labels / notes |
|---|---|---|
| `ble_scan_running`, `ble_scan_active` | gauge | 0/1 |
| `ble_devices_seen` | gauge | BTHome devices in the "heard" table |
| `ble_sensor_info` | info | bridged sensors: `endpoint`, `address`, `name`, `kind` (sensor, thermostat) |
| `ble_sensor_reachable` | gauge | `endpoint`, `address`, `name` |
| `ble_device_rssi_dbm`, `ble_device_last_seen_age_seconds`, `ble_device_max_gap_seconds` | gauge | |
| `ble_device_packets_total`, `ble_device_measurements_total` | counter | all packets, and distinct packet IDs |
| `ble_device_temperature_celsius`, `ble_device_humidity_percent` | gauge | two decimals; on an eQ-3 the room temperature |
| `ble_device_battery_percent`, `ble_device_battery_volts` | gauge | eQ-3 thermostats send only volts |
| `ble_thermostat_target_celsius`, `ble_thermostat_valve_percent` | gauge | eQ-3 with [eq3-custom-fw](https://github.com/dbuezas/eq3-custom-fw) |
| `ble_thermostat_mode` | gauge | 0 auto, 1 manual, 2 holiday |
| `ble_thermostat_boost`, `_window_open`, `_locked`, `_battery_low`, `_connected` | gauge | 0/1 |

`ble_device_*` and `ble_thermostat_*` cover every BTHome device heard, with the labels `address` and `name`: the Matter name for a bridged device, else its advertised name. A value appears once the device has sent it.

### Nuki gateway

| Metric | Type | Labels / notes |
|---|---|---|
| `nuki_paired`, `nuki_scanning` | gauge | 0/1 |
| `nuki_rssi_dbm`, `nuki_beacon_age_seconds` | gauge | once a beacon came in |
| `nuki_lock_state` | gauge | Nuki codes: 0 uncalibrated, 1 locked, 2 unlocking, 3 unlocked, 4 locking, 5 unlatched, 6 unlocked (lock 'n' go), 7 unlatching, 252 calibration, 253 boot run, 254 motor blocked, 255 undefined |
| `nuki_door_state` | gauge | 0 no door sensor, 1 deactivated, 2 closed, 3 open, 4 unknown, 5 calibrating, 16 uncalibrated, 240 tampered, 255 not reported |
| `nuki_battery_percent`, `nuki_battery_critical`, `nuki_battery_charging` | gauge | |
| `nuki_state_age_seconds` | gauge | since the last Keyturner States |
| `nuki_info` | info | `name`, `nuki_id`, `firmware`, `hardware` |
| `nuki_requests_total`, `nuki_request_failures_total` | counter | |
| `nuki_connects_total`, `nuki_connect_failures_total` | counter | |
| `nuki_last_disconnect_reason` | gauge | HCI reason |
| `nuki_advertisements_total` | counter | received by the beacon scan, from any device |
| `nuki_scan_error` | gauge | error of the last failed scan start, 0 = none |
| `nuki_endpoint_reachable`, `nuki_endpoint_lock_state` | gauge | `endpoint`, `name`, `role` (lock, opener); Matter lock state 0 not fully locked, 1 locked, 2 unlocked, 3 unlatched |

## Scraping

The scraper needs a route into the Thread network, as a browser does for the status page. Prometheus has no mDNS, so the targets are the global IPv6 addresses (`make hosts` lists them):

```yaml
scrape_configs:
  - job_name: gateways
    scrape_interval: 30s
    scrape_timeout: 10s
    static_configs:
      - targets: ["[2001:db8::104]:80"]
        labels: {instance: ble}
      - targets: ["[2001:db8::3be1]:80"]
        labels: {instance: enocean}
```

These addresses change: the Thread network's routable prefix comes from the ISP prefix, which changes, or is a ULA (`fdxx:…`) that a border router makes up when it has none, as a HomePod does after a restart. The scrapes then fail. A ULA target works too, since the border routers advertise a route to it. The stack in spike/metrics-stack therefore keeps the gateways' hostnames (`<node>.local`) in `prometheus/gateways.hosts`, and `prometheus/update_targets.py` resolves them and rewrites the `file_sd` targets when an address changes. On the Pi a systemd timer runs it every minute. The host needs mDNS lookups over IPv6: `mdns_minimal` (not `mdns4_minimal`) in `/etc/nsswitch.conf`; macOS does that by itself.

[spike/metrics-stack](https://github.com/BerndDA/enocean-ble-matter-bridge/tree/main/spike/metrics-stack) runs Prometheus and Grafana with docker compose (host networking, for the IPv6 route) and dashboards for all gateways, the EnOcean, BLE and Nuki ones. On a Mac, Colima needs `network.address: true` to get an IPv6 route out of its VM; see its README.

## Storage

The three gateways make about 250 series (EnOcean with 8 devices ~80, BLE with 8 sensors ~135, Nuki ~40). At 30 s that is about 1.5 MB a day in Prometheus (1–2 bytes per sample), so roughly 0.5 GB a year; the stack keeps 10 years or 5 GB, whichever comes first. The values are long-lived states and slow sensor readings, so they compress well.
