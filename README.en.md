<div align="center">

# nodeIO_master

**LoRa ⇄ Modbus TCP/RTU gateway with an MQTT bridge: connects up to 8 remote nodes to a Siemens LOGO! 9 PLC and to the cloud.**

![ESP32](https://img.shields.io/badge/ESP32-S3%20%C2%B7%20Heltec%20V3-E7352C?logo=espressif&logoColor=white) [![PlatformIO](https://img.shields.io/badge/PlatformIO-Arduino-F5822A?logo=platformio&logoColor=white)](https://platformio.org) ![LoRa](https://img.shields.io/badge/LoRa-915%20MHz-1C9C8C) ![Modbus](https://img.shields.io/badge/Modbus-TCP%20%C2%B7%20RTU-0A66C2) ![MQTT](https://img.shields.io/badge/MQTT-TLS-660066?logo=mqtt&logoColor=white) [![Release](https://img.shields.io/github/v/release/asdrubalfuentes/nodeIO_master?label=release)](https://github.com/asdrubalfuentes/nodeIO_master/releases/latest)

[🇪🇸 Español](README.md) · 🇬🇧 **English**

</div>

<p align="center"><img src="https://raw.githubusercontent.com/asdrubalfuentes/nodeIO_Hardware/main/3D_PCB1_2026-08-30.png" alt="nodeIO board (3D render)" width="420"></p>

## ✨ Highlights

- **Non-blocking polling** of up to 8 `nodeIO` nodes, with a write queue and online/offline detection.
- **Modbus TCP :502 server over WiFi and/or RTU over RS-485**, with a versioned, frozen register map (Map A / A2 / G).
- **MQTT bridge** with JSON topics per plant, station and node, plus cloud commands that do not consume PLC connections.
- **Self-updating OTA** every 6 h and OTA triggering for the nodes from the portal; identity (node table, channel, WiFi) survives upgrades.
- **Python test tools** to dump, watch and test the Modbus map.

## 🧩 Part of a complete system

This repository is one piece of **AYSAFI's well telemetry and control platform**: LoRa remote I/O, a Modbus gateway, a Siemens LOGO! 9 PLC, touch HMIs and a cloud bridge. Each piece lives in its own repo and all of them honour a single register contract.

```
 Campo / Field                      Planta / Plant                         Nube / Cloud
 ┌─────────────┐   LoRa 915 MHz   ┌───────────────┐  Modbus TCP  ┌──────────────┐
 │ nodeIO  ×8  │ ───────────────► │ nodeIO_master │ ◄──────────► │ LOGO! 9 PLC  │
 │ 4-20 mA, DI │                  │   (gateway)   │              │ / PLC-SIM    │
 │ relés/relays│                  └──────┬────────┘              └──────────────┘
 └─────────────┘                         │ Modbus TCP ──► miHMI / miHMI7
                                         └ MQTT/TLS  ──► broker ──► SCADA / apps
```

| Repo | Role |
|---|---|
| [nodeIO_Hardware](https://github.com/asdrubalfuentes/nodeIO_Hardware) | Remote node carrier board (PCB) |
| [nodeIO](https://github.com/asdrubalfuentes/nodeIO) | LoRa remote node firmware · 4 AI · 4 DI · 4 relays |
| [nodeIO_master](https://github.com/asdrubalfuentes/nodeIO_master) | LoRa ⇄ Modbus TCP/RTU gateway + MQTT bridge **← this repo** |
| [orchetra](https://github.com/asdrubalfuentes/orchetra) | Register contract, PLC logic and system documentation |
| [miHMI](https://github.com/asdrubalfuentes/miHMI) | 2.8" touch HMI (ESP32 CYD, LVGL) |
| [miHMI7](https://github.com/asdrubalfuentes/miHMI7) | 7" touch HMI (ESP32-S3, LVGL) |
| [modbusWEB](https://github.com/asdrubalfuentes/modbusWEB) | Modbus web tool + PLC simulator |

---

## 📘 Technical documentation

**LoRa ↔ Modbus** gateway for the **Heltec WiFi LoRa 32 V3** (ESP32-S3 + SX1262).
It polls up to 8 `nodeIO` nodes over LoRa and exposes them as a **Modbus server**:
**TCP :502 over WiFi STA** (default — this is the path to the LOGO! 9 PLC / PLC-SIM)
and/or **RTU** on RS-485/USB (bench fallback). The map is **MAP A** of the
contract [`orchetra/REGISTER_MAP.md`](https://github.com/asdrubalfuentes/orchetra/blob/main/REGISTER_MAP.en.md).
Node discovery and adoption are done from its captive portal.

It started as a clone of [`nodeIO`](https://github.com/asdrubalfuentes/nodeIO); today it only shares `src/io.{h,cpp}` and
`src/images.h` with it, byte for byte.

---

## 1. Toolchain

```sh
pio run
pio run -t upload
pio device monitor -b 115200      # log only; Modbus runs over RS-485
```

`platformio.ini` → `lib_deps`: `ropg/Heltec_ESP32_LoRa_v3`, `bakercp/CRC32`,
`emelianov/modbus-esp8266`.

---

## 2. Architecture

| Module | Responsibility |
|---|---|
| `src/main.cpp` | `MODE_NORMAL` / `MODE_PORTAL` / `MODE_MENU` / `MODE_NODE_VIEW` states, splash, status OLED, buttons. `otaMaybeCheck()` (when WiFi connects and every 6 h). **The only TU that includes `heltec_unofficial.h`.** |
| `src/master_config.{h,cpp}` | `MasterConfig` in NVS (namespace `masterio`, blob + magic): LoRa, Modbus transport (`mbTransport`, `mbTcpPort`), RTU, **WiFi STA** (`staSsid/staPass/staStatic/staIp/...`), polling, local IO, AP and the **node table** `MasterNode nodes[8]`. Helpers `masterFindByMac/Addr`, `masterAddNode`, `masterRemoveNode`, `mbFormatToConfig`. |
| `src/lora_master.{h,cpp}` | LoRa side: `masterBegin()`, `masterPollLoop()` (round-robin `RD`, `WR`/`WP` write queue, online/offline marking in `snap[8]`), and the blocking `masterDiscover()` / `masterAdopt()` / `masterRelease()` used by the portal. |
| `src/net_master.{h,cpp}` | WiFi STA for Modbus TCP: `netBegin()` (starts STA if `mcfg.staEnabled`), `netLoop()` (reconnection FSM), `netStaUp()` / `netStaIp()`. Independent of the LoRa radio. Only in NORMAL MODE; the portal stays on SoftAP. |
| `src/modbus_gw.{h,cpp}` | **`ModbusRTU` + `ModbusIP`** (same `ModbusAPI<T>` API). The map and `publish()` are written once with templates (`mapRegister<>`, `publishTo<>`) and applied to the active transport(s) according to `mcfg.mbTransport`. The TCP server starts when the WiFi STA gets an IP. `onSetCoil` callbacks → `masterQueueRelays/Pulse` (with a `relaySet[][]` shadow so it does not matter which backend received the write). |
| `src/portal_master.{h,cpp}` | Captive portal (DNS :53 `*`, WebServer :80). Routes `/` `/save` `/scan` `/rollcall` `/adopt` `/remove` `/toggle` `/nodeota`. The radio stays alive in portal mode to discover/adopt. |
| `src/ota_update.{h,cpp}` | **"GitHub Releases pull" OTA** client (shared module from [`orchetra/tools/ota`](https://github.com/asdrubalfuentes/orchetra/tree/main/tools/ota)): `version.txt` → `firmware.bin` + `SHA-256` verification. Self-updates the gateway; see §9. |
| `src/io.{h,cpp}` | Copy from `nodeIO` (pins/ISR/relays). Here only the buttons are used and, if `localIoEnabled`, the AI/DI readings. |

`lora_master.cpp` and `modbus_gw.cpp` include `<RadioLib.h>` / `<ModbusRTU.h>` and
`extern SX1262 radio;` (the global instance lives in `heltec_unofficial.h`,
included only by `main.cpp`).

Module dependencies: `modbus_gw` → `lora_master` (reads `snap[]`, queues
writes). `portal_master` → `lora_master` + `master_config`. No cycles.

---

## 3. Flow

```
setup(): heltec_setup(); masterConfigLoad(); ioInit(0,0); splash();
         nodeCount == 0 ? { masterBegin(); enterPortal(); }
                        : { masterBegin(); netBegin(); modbusBegin(); MODE_NORMAL }

loop():  heltec_loop();
         BUTTON_1 > 3 s -> enterPortal()   (stops polling+Modbus; radio stays alive)
         MODE_PORTAL: portalLoop(); drawPortalScreen(); return;
         MODE_NORMAL: netLoop(); masterPollLoop(); modbusTask(); drawStatusScreen();
```

`modbusTask()` starts the Modbus TCP server the first time `netStaUp()` is
true (avoids a `bind` without a network), then serves `task()` and publishes `snap[]`.

`masterPollLoop()` is a non-blocking state machine: every `pollMs` it moves on
to the next enabled slot and sends `RD` (or the queued `WR`/`WP`); it waits
`ackTimeoutMs`; after `offlineAfter` failures → `snap[i].online = false`.

---

## 4. LoRa protocol

Same frame as the node (see [`nodeIO/PROTOCOL.md`](https://github.com/asdrubalfuentes/nodeIO/blob/main/PROTOCOL.en.md)), including the provisioning
additions:

- `DISC` (→255) → the gateway collects `IAM,<mac>,<fw>` from non-adopted nodes.
- `ROLLCALL` (→255) → **already adopted** nodes answer `HERE,<mac>,<addr>,<masterAddr>`.
  `masterRollcall()` rebuilds `mcfg.nodes[]` from there (only those that claim to be
  its own and have a free address) and persists it. It runs at boot when the table is empty
  and from the portal button. Nodes are **not** un-adopted; `RELEASE` remains
  the only way. `dispatchReply()` also absorbs unsolicited `HERE` beacons
  during normal polling.
- `ADOPT,<mac>,<addr>,<freq>,<sf>,<bw>,<cr>,<sync>,<pwr>` (→255) → the node stores
  address + channel and answers `ACK,<mac>`.
- `RELEASE,<mac>` → the node goes back to "not adopted".
- `OTA,<mac>` → `masterOtaTrigger(slot)` (blocking, from the `/nodeota` portal route):
  the node confirms `ACK,<mac>,OTA` and reboots into update mode. See §9.
- Operation: `RD` → `ST,...`; `WR,<r1..r4>`; `WP,<idx>,<ms>`.

The gateway uses `mcfg.masterLoraAddr` (default 200) as `src` and `mcfg.lora*` as the
authoritative channel, which it pushes with every `ADOPT`.

---

## 5. Modbus map (contract MAP A)

It is **MAP A** of [`orchetra/REGISTER_MAP.md`](https://github.com/asdrubalfuentes/orchetra/blob/main/REGISTER_MAP.en.md),
**frozen byte for byte**. Defined in `modbus_gw.h`. Unit ID `mcfg.mbSlaveId`
(the TCP server answers any Unit ID). Block per node `i` = 0..7,
base `i*16`: Input Registers (AI/DI/relays/link/RSSI/age/addr/fw), Discrete Inputs (DI +
link), Coils (relay setpoint + pulse trigger). Global block at Ireg 900;
local IO block (if `localIoEnabled`) at Ireg 904+ and Coil 900+.

**Transport** (`mcfg.mbTransport`): `MBT_TCP` (default, `:mcfg.mbTcpPort` = 502
over WiFi STA), `MBT_RTU` (RS-485/USB), `MBT_BOTH`. In `MBT_BOTH` a coil write
on one backend is not reflected on the other (bench; in the plant only TCP is used).

> **When bumping `CFG_MAGIC`** (e.g. the migration to WiFi STA, `03`), the old NVS does not
> validate and the node table ends up empty — but boot runs **`ROLLCALL`**
> and rebuilds it by itself from the nodes in the field (which are **no longer**
> un-adopted). If one does not show up, use the portal's ROLLCALL button or
> re-adopt it. After a `CFG_MAGIC` change **OTA is not enough**: the unit must be flashed
> over USB once.

---

## 6. How to extend

**New config field:** add it to `MasterConfig`, default in
`masterConfigFactory()`, **bump `CFG_MAGIC`** in `master_config.cpp`, and an input in
`portal_master.cpp::buildPage()` + parsing in `handleSave()`.

**New Modbus register:** extend `NODE_BLK` or the global block in `modbus_gw`,
registering it in `modbusBegin()` and publishing it in `publish()`.

**Another outgoing LoRa command:** add a `sendFrame(addr, "XX,...")` and, if it expects
a reply, a case in `dispatchReply()`.

**Multi-master:** each node only obeys `ADOPT`/`RELEASE` with its own MAC and, once
adopted, filters by `masterAddr`. To move a node, `masterRelease()` on one
gateway and `masterAdopt()` on the other.

---

## 7. Synchronisation with nodeIO

Only `src/io.{h,cpp}` and `src/images.h` must be kept identical between the two
projects. `platformio.ini` diverges (this one adds `modbus-esp8266`). Everything else
is gateway-specific.

---

## 8. Hardware notes

- Modbus UART1 defaults to GPIO2/3 + DE GPIO4 = the carrier's AI terminal block; valid
  with `localIoEnabled = false`. Configurable in the portal.
- `mb.begin(&Serial1, dePin)` handles the RS-485 DE/RE; `dePin = -1` → TTL UART
  without direction control.
- WiFi (2.4 GHz, the ESP32-S3's internal radio) and LoRa (915 MHz, SX1262 over SPI) are
  independent: they coexist without interfering. `net_master.cpp` uses `WiFi.setSleep(false)`
  for Modbus TCP latency (the gateway runs on fixed power).
- **STA vs portal:** in NORMAL MODE, if `staEnabled`, the gateway joins the plant
  WiFi (STA). The captive portal is still a SoftAP and only lives in CONFIG
  MODE; saving reboots and returns to STA.

---

## 9. OTA (self-update + node triggering)

Module `src/ota_update.{h,cpp}` + CI `.github/workflows/release.yml` — the
"GitHub Releases pull" model from [`orchetra/OTA_ROLLOUT.md`](https://github.com/asdrubalfuentes/orchetra/blob/main/OTA_ROLLOUT.en.md).

- **Publish:** `git tag vX.Y.Z` on `main` → the workflow builds with
  `-D FW_VERSION_OVERRIDE=X.Y.Z` and publishes a `latest` Release
  (`firmware.bin` + `version.txt` + `firmware.sha256`). Without CI,
  `FW_SEMVER` from `main.cpp` (`1.2.0`) is used. No secrets: the gateway WiFi lives in
  NVS/portal.
- **Gateway:** `otaMaybeCheck()` runs in `MODE_NORMAL` as soon as `netStaUp()`,
  and then every 6 h. If `version.txt > FW_SEMVER`, it downloads, verifies the SHA-256
  while writing the free OTA partition and reboots. During the download
  (~30–60 s) the Modbus server is paused.
- **Nodes:** an **OTA** button per row in the portal → `masterOtaTrigger(slot)` sends
  `OTA,<mac>` and waits for the `ACK`. The node (nodeIO ≥ 1.3.0) updates itself over its
  own maintenance WiFi (see [`nodeIO/PROTOCOL.md`](https://github.com/asdrubalfuentes/nodeIO/blob/main/PROTOCOL.en.md)).
- **Manual check of the gateway itself** (bench / commissioning), without
  waiting for the 6 h window — both reuse `otaMaybeCheck(true)` and show
  progress on the OLED (`otaOled()`):
  - **F2 held for 4-5 s** (normal mode).
  - **Serial/USB command** (115200 baud): type `buscar actualizacion`
    (or `ota`) + Enter. Disabled only if USB is being used as the
    Modbus RTU transport (`mcfg.mbUsb`).
- Partition table `default_8MB.csv` = dual-OTA (3.19 MB app0/app1); left untouched.

---

## 10. MQTT bridge (`FW_SEMVER 1.4.0`, **implemented**)

Contract: [`orchetra/MQTT_BRIDGE.md`](https://github.com/asdrubalfuentes/orchetra/blob/main/MQTT_BRIDGE.en.md) +
[`REGISTER_MAP.md §7 — MAP G`](https://github.com/asdrubalfuentes/orchetra/blob/main/REGISTER_MAP.en.md).

The gateway is the orchestration's **only MQTT publisher** (the LOGO! does not speak
MQTT and does not gain connections).

- **`modbus_gw` — MAP G** (TCP backend only): `mbTcp.addHreg(0, .., 106)` =
  mirror of MAP B (written by the LOGO! with *Network Output* FC16); `mbTcp.addCoil(1000, .., 32)`
  = cloud commands (read by the LOGO! with *Network Input* FC01). Pulse coils
  (`+2/+3/+4/+5/+8/+9`) clear themselves after `MAPG_PULSE_DWELL_MS`
  (1.5 s > the Network Input period). API: `modbusMirrorHreg()`, `modbusCmdCoil()`.
- **`mqtt_bridge`** (`PubSubClient` + `ArduinoJson`, optional TLS via
  `WiFiClientSecure::setInsecure()`). `mqttBridgeLoop()` in `MODE_NORMAL`:
  reconnection (blocks ~4 s, retry every 20 s), `loop()`, timer-driven publishers
  (`plant`/`station/*`/`node/*` every `mqttPubMs`; `gw/state`+`nodes` every 30 s),
  and the `…/cmd` callback. `gw/cmd rollcall|ota` run in `main` outside the
  callback (`mqttTakeWant*()`).
- **`net_master`** arms **SNTP** when the WiFi associates (`netEpoch()` → `ts`).
- **Configuration in the captive portal** ("MQTT bridge" fieldset): enable, broker,
  port, TLS, user, password, site, period. In `MasterConfig` (NVS identity
  keys, see below).
- Node relays from MQTT (`node/<addr>/relay`) reuse the LoRa `WR`/`WP` path
  (they do not go through MAP G). `station/<s>/scale/set` reserved, not yet implemented.

### Separate NVS identity (`master_config`)

The **node table**, the **LoRa channel**, the **master address**, the **WiFi STA**
and the **MQTT config** are stored as **individual keys** (`id_*`, no `magic`) +
a mirror in **LittleFS** (`/id.bin`). Bumping `CFG_MAGIC` for new features **no longer
erases the pairing**. `CFG_MAGIC` 03→04 (this bump resets it one
last time — see `CHANGELOG.md`).

## Documentation

| Document | Audience |
|---|---|
| [`user manual.en.md`](user%20manual.en.md) | Installers and plant staff |
| [`firmware/README.en.md`](firmware/README.en.md) | Pre-built firmware binaries |
| [`test/tools/README.en.md`](test/tools/README.en.md) | Python Modbus test tools |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history (Spanish) |

---

## 👤 Author

**Asdrúbal José Fuentes** — founder of **[AYSAFI · Engineering & Technology](https://aysafi.com)**, Coquimbo, Chile.

End-to-end engineering: electronic design, embedded firmware, industrial communications (Modbus, LoRa, MQTT) and web software for automation, telemetry and IoT. Technology built outside the big capital cities, with a focus on efficient and sustainable solutions.

📧 [asdrubal@aysafi.com](mailto:asdrubal@aysafi.com) · 🌐 [aysafi.com](https://aysafi.com) · 🗂️ [More projects](https://github.com/asdrubalfuentes)

> Need something similar for your plant, building or project? Get in touch.

<p align="center"><a href="https://aysafi.com"><img src="https://raw.githubusercontent.com/asdrubalfuentes/miHMI/main/assets/logos/src/LOGO%20AYSAFI%20-%20Horizontal.svg" alt="AYSAFI · Ingeniería y Tecnología" width="220"></a></p>
