# LILYGO T-01C3 · IKEA VINDRIKTNING Air Quality Monitor

**Turn a stock IKEA VINDRIKTNING into a networked PM2.5 monitor.** This ESP-IDF firmware runs on the ESP32-C3 inside the [LILYGO T-01C3](https://lilygo.cc/en-us/products/t-01c3), reads the particulate sensor over UART, and serves a live web dashboard with Wi-Fi provisioning and over-the-air firmware updates — no app, no cloud account, no extra hub.

<img src="image.png" alt="T-01C3 dashboard showing a PM2.5 reading, 4-minute trend and live device diagnostics" width="760">

## At a glance

| | |
| --- | --- |
| **Board** | LILYGO T-01C3 (ESP32-C3, 4 MB flash) |
| **Sensor** | Cubic PM1006 inside the IKEA VINDRIKTNING, UART 9600 8N1 (RX only) |
| **Wiring** | `REST` pad → GPIO9 through a level shifter/divider |
| **Firmware** | ESP-IDF v6.2, dual OTA slots with rollback |
| **Interface** | Self-hosted dashboard + settings page, discoverable at `http://aqi.local/` |

## Features

- **Live PM2.5 dashboard** — current value with health band, 4-minute trend chart, sensor/Wi-Fi/uptime/heap diagnostics, refreshed every 2 seconds.
- **Framed serial decoding** — 20-byte PM1006 frames are header- and checksum-validated; corrupt frames are dropped and counted, and the last good value is greyed out when the stream goes quiet for 30 seconds.
- **Wi-Fi provisioning in the browser** — scan for networks, join, and persist credentials in NVS only after the link actually works.
- **Resilient connectivity** — automatic reconnect with exponential backoff (5 s → 5 min), and the provisioning AP comes back after repeated failures so the device never becomes unreachable.
- **Discovery without an IP** — mDNS hostname `aqi.local` plus an `_http._tcp` service advertisement.
- **OTA updates over Wi-Fi** — upload a `.bin` from the settings page; the image is validated and only then selected, with bootloader rollback protection.
- **Self-diagnostics** — a once-a-minute serial status line tracks link state, reconnect count and heap high-water marks.

## Quick start

1. **Flash** the board over USB (see [Build and flash](#build-and-flash)).
2. **Power it up** and connect to its access point — network name `T01C3-xxxxxx` (printed on serial), password `password`.
3. **Open** `http://192.168.4.1/settings`, select your home network and enter its password.
4. **Use it** at `http://aqi.local/` (or the IP shown on the dashboard) once the device joins your Wi-Fi.

## Hardware and wiring

The VINDRIKTNING control board exposes the PM1006 UART stream on the `REST` pad. The sensor streams 20-byte frames at 9600 baud, 8N1, and the driver only listens — no request is sent.

| Sensor board | ESP32-C3 |
| --- | --- |
| `REST` (UART TX, 5 V logic) | `GPIO9` (UART1 RX) via level shifter or divider |
| `GND` | `GND` |

> **Warning:** The `REST` pad idles at 5 V while ESP32-C3 GPIOs are 3.3 V and not 5 V tolerant. Use a level shifter or a divider (for example 1 kΩ in series with 2 kΩ to GND).

GPIO9 is also the ROM boot-strap pin. The sensor line idles high, so normal boot is unaffected — just don't hold it low during reset.

The RX pin, UART port and baud rate are configurable under **Component config → PM1006 particulate sensor (IKEA VINDRIKTNING)** in `idf.py menuconfig`.

## Web UI and API

| Path | Method | Purpose |
| --- | --- | --- |
| `/` | GET | Live dashboard: PM2.5 value and band, 4-minute trend, sensor/Wi-Fi/uptime/heap status. |
| `/settings` | GET | Wi-Fi network provisioning and firmware `.bin` upload. |
| `/api/data` | GET | JSON snapshot used by the dashboard. |
| `/scan` | GET | Scanned Wi-Fi networks as a JSON array. |
| `/connect` | POST | Join a network; `ssid` and `password` are passed as query parameters. |
| `/update` | POST | Raw firmware image (`application/octet-stream`), streamed to the inactive OTA slot. |

The `/api/data` snapshot contains `pm25`, `sensor_online`, `age_ms`, `frames_ok`, `frames_bad`, `rx_bytes`, `uptime_s`, `heap`, `heap_min`, `reconnects`, `ssid`, `rssi`, `ip`, `fw` and `idf`, so the reading can be scraped by Home Assistant or any other tool.

PM2.5 bands follow the common EPA-style breakpoints used by the dashboard: **Good** ≤ 12, **Moderate** ≤ 35.4, **Unhealthy for sensitive groups** ≤ 55.4, **Unhealthy** ≤ 150.4, **Hazardous** above that (µg/m³).

## Discovery

The device answers mDNS as **`aqi.local`** (hostname `aqi`, set in `main/main.c`), so it can be opened at `http://aqi.local/` without knowing its IP. It also advertises the web UI as an `_http._tcp` service on port 80 under the instance name "T-01C3 Air Quality Monitor":

```sh
avahi-resolve -n aqi.local          # aqi.local  192.168.1.42
avahi-browse -rt _http._tcp         # lists the device
```

Rename the host in `main/main.c` if a second device would collide with `aqi.local`. If the name is already claimed on the network, mDNS renames the device (for example `aqi-2.local`) and logs a warning; the status log always prints the name actually in use.

Once a minute the device logs a status line with the link state, IP, RSSI, reconnect count, free and minimum-free heap, and the mDNS name, which makes a slow heap leak or a link that keeps dropping visible over a long run:

```text
I (86400312) app: wifi=up ip=192.168.1.42 rssi=-58 reconnects=1 heap=118640 min_heap=102752 mdns=aqi.local
```

## Provisioning and Wi-Fi flow

The device boots in AP+STA mode. The access point password is always `password`; the network name is printed over serial (for example, `T01C3-123456`).

- **No saved network:** connect to the AP, open `http://192.168.4.1/settings` (or `http://aqi.local/settings`), pick a scanned SSID, enter its password, and connect.
- **On success:** the device saves the credentials, joins the network, and switches to STA-only mode after a short delay. Credentials are only persisted after the link works, so a typo cannot strand the device on the next boot.
- **Saved network:** the device connects automatically on boot and switches to STA-only.

If the link drops, the station reconnects on its own with exponential backoff (5 s, 10 s, 20 s … capped at 5 minutes), so a router reboot or a daily lease change recovers without a power cycle. After four consecutive failures the provisioning AP is re-enabled, so the device is still reachable at `http://192.168.4.1/` while the upstream network is down; it switches back to STA-only once the link is up again. mDNS follows the station interface, so `aqi.local` resolves again as soon as the new IP is leased.

To re-provision, open the settings page while the AP or the home network is reachable.

## Build and flash

```sh
git clone https://github.com/sdrshnptl/esp32-c3-ikea-pm2-sensor.git
cd esp32-c3-ikea-pm2-sensor
idf.py set-target esp32c3
idf.py build
idf.py -p PORT flash monitor
```

Replace `PORT` with the board's serial device (for example, `/dev/ttyACM0` or `COM5`). The board may need its BOOT button held while resetting to enter the ROM serial bootloader.

The first build resolves the `espressif/mdns` managed component listed in `main/idf_component.yml`, so it needs network access to the component registry; `dependencies.lock` pins the resolved version.

## Upload a firmware `.bin` over Wi-Fi

1. Connect to the device network (`T01C3-xxxx` / `password`) or to the configured home network.
2. Open the settings page (AP: `http://192.168.4.1/settings`; STA: `http://aqi.local/settings` or `http://<device-ip>/settings`).
3. Select `build/esp32-c3-ikea-pm2-sensor.bin` and upload.

The update endpoint accepts only images that fit the inactive OTA slot and pass ESP-IDF image validation. The new image is selected only after the full image is received and verified; keep the device powered during an update.

## Partition and flash assumptions

`partitions.csv` reserves two equal 1.75 MiB OTA slots and is sized for a 4 MiB flash variant. Confirm the flash size for the exact board before flashing.

## Project layout

```text
main/                      Entry point: init, sensor start, mDNS, OTA rollback confirm
components/pm1006/         Receive-only UART driver for the PM1006
components/wifi_manager/   AP+STA provisioning, scan, NVS credentials, reconnect/backoff
components/web/            HTTP server, JSON API, dashboard and settings pages
partitions.csv             Two 1.75 MiB OTA slots on 4 MiB flash
sdkconfig.defaults         ESP32-C3 defaults, custom partitions, rollback enabled
```

## Contact

**Sudarshan Patil** — Embedded developer · maker

| | |
| --- | --- |
| GitHub | [@sdrshnptl](https://github.com/sdrshnptl) |
| X | [@sdrshnptl](https://x.com/sdrshnptl) |
| Email | [sdrshnptl@gmail.com](mailto:sdrshnptl@gmail.com) |
| Website | [sdrshnptl.com](http://sdrshnptl.com) · [sudarshanpatil.com](https://sudarshanpatil.com) |

Questions, ideas and build photos are welcome — open an [issue](https://github.com/sdrshnptl/esp32-c3-ikea-pm2-sensor/issues) or reach out directly.
