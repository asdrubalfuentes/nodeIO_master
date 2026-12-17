# User manual — Master IO (LoRa ↔ Modbus gateway)

> 🇪🇸 Spanish original: [user manual.md](user%20manual.md)

Board: **Heltec WiFi LoRa 32 V3**. Firmware: `Master IO gateway`.

The Master IO is a **gateway**: on one side it polls up to **8 remote `nodeIO` nodes** over LoRa radio; on the other it is a **Modbus server** — **TCP :502 over WiFi** (the path to the LOGO! 9 PLC) and/or **RTU** on RS-485/USB (bench fallback).

---

## 1. Getting started

1. **Flash one or more `nodeIO` units**. Since they are not adopted they will show **"NOT ADOPTED"** on the OLED.
2. **Flash the Master IO**. With no nodes, it automatically enters the **configuration portal**.
3. **Builtin button** (long press ~5 s) → enters the portal (at any time).
4. Connect over WiFi to `MasterIO-Setup` / `aysafi1234` and open `http://192.168.4.1`.
5. **Discover nodes** → type a LoRa address (1–254) + a name for each node.
6. **Save and reboot** → the Master starts in normal mode.

---

## 2. Normal operation

**Main screen** (OLED):
```
MASTER IO / gateway
Nodos online 2/2
Modbus 1 @ 19200 usb
ult. addr 1 rssi -78
```
(nodes online · Modbus unit/baud/port · last address polled and its RSSI)

**Buttons:**
- **F1** (short press ~1 s) → opens the **node menu**
- **Builtin button** (long press ~5 s) → configuration portal

---

## 3. Node menu

Short press **F1**:
```
MENU NODOS
-> Global
  Nodo 3
  Nodo 5
  Nodo 7
[F1+F2]=Enter [F2]=Salir
```

**Navigation:**
- **F1** (hold) → up
- **F2** (hold) → down
- **F1 + F2** together → select node
- **F2** short → back to the main screen

---

## 4. Viewing a node's data

Select a node in the menu → you see its live data:

```
Nodo 3
AI: 1023 512 256 0
DI: 1 0 1 0
RO: 1 0 0 1
RSSI: -75 | ON
[F1/F2]=Nav [F2L]=Menu
```

**Navigation:**
- **F1** (short press) → previous node
- **F2** (short press) → next node
- **F2** (long press ~3 s) → back to the menu

---

## 5. Configuration portal

Enter with the **Builtin button** (long press).

**Sections:**
- **Adopted nodes**: enable/disable · remove · **OTA** (asks the node to
  update itself, see section 8)
- **Discover nodes**: *Search* (non-adopted nodes) and *ROLLCALL* (rebuild the
  table from nodes already adopted by this gateway, e.g. after erasing the NVS or
  updating the firmware — it does not re-adopt and does not touch the nodes)
- **LoRa**: address, frequency, power, timings
- **Modbus — transport**: TCP (default) / RTU / both · Unit ID · TCP port
- **Plant WiFi (STA)**: SSID/password of the network where the PLC lives, static IP or DHCP
- **Modbus RTU (bench fallback)**: baud rate, format, pins
- **Local IO**: read the Master's own inputs/relays (optional)
- **Portal WiFi**: SSID and password of the configuration SoftAP

"Save and reboot" persists the configuration. In normal mode, if the plant
WiFi is enabled, the screen shows `TCP <ip>:502`.

---

## 6. Default values

| Parameter | Value |
|---|---|
| Master LoRa address | 200 |
| LoRa | 915.0 MHz · BW 125 kHz · SF 9 · CR 4/5 · sync 0x34 · 14 dBm |
| Poll / timeout | 250 ms / 500 ms |
| Modbus | **TCP :502** · Unit ID 1 (RTU fallback: 19200 · 8E1 · USB) |
| Plant WiFi (STA) | disabled (must be configured in the portal) |
| Pulse width (relay) | 500 ms |
| Portal WiFi | `MasterIO-Setup` / `aysafi1234` |

---

## 7. Troubleshooting

| Symptom | Fix |
|---|---|
| "Search" does not find the node | the node is already adopted (use **ROLLCALL**), or a different LoRa channel; bring the antennas closer |
| I updated the firmware and there are no nodes | press **ROLLCALL** (it also runs by itself at boot when the table is empty); the nodes remain adopted |
| A node is always offline | re-adopt it or raise the LoRa timeout |
| The screen says `TCP :502 wifi...` | it cannot associate with the plant WiFi: check SSID/password and coverage |
| The PLC cannot read Modbus TCP | the gateway and the PLC must be on the same segment/VLAN; port 502 open; wait until the screen shows `TCP <ip>` |
| The PLC cannot read Modbus RTU | transport set to RTU/both; check baud rate, parity; the RS-485 DE line |
| I write a coil and the relay does not change | the relay is disabled on the node, or the node is offline |
| The Master reboots when connected over USB | the cable has DTR/RTS active. Fix: a USB cable without DTR/RTS, or in software (see **Technical details**) |
| A node's OTA button says "did not respond" | that node has no maintenance WiFi configured, or it has no LoRa link |

For more technical details, see `firmware/README.md` in the repository ([English](firmware/README.en.md)).

---

## 8. Firmware update (OTA)

Neither the gateway nor the nodes need a cable to update once a new
version has been published.

**The gateway** updates itself: with the plant WiFi connected, it checks for a
new version at boot and every 6 hours, downloads it, checks its integrity
(SHA-256) and reboots. The OLED shows "OTA" and the percentage. During the
download (~1 min) it stops answering Modbus; it resumes after the reboot.

### MQTT bridge (since 1.4.0)

With the plant WiFi connected and the bridge enabled, the gateway **publishes the whole
orchestration over MQTT** (data from the PLC, from the nodes and its own) and **accepts
commands from the cloud**. It is configured in the captive portal, **"MQTT
bridge"** fieldset: enable, broker, port (8883 TLS / 1883), user, password, **site**
(topic root `aysafi/<site>/orq/…`) and publishing period. Topic and payload
details in `MQTT_BRIDGE.md` (`orchetra` repository).

> Enable it only with a **reachable** broker: if it does not answer, every connection
> attempt stalls Modbus for ~4 s.

> **When updating to 1.4.0 the pairing is reset once.** If the nodes
> are on the factory LoRa channel, the gateway rebuilds the table by itself with
> ROLLCALL at boot; if they use a custom channel, adopt them again. From 1.4.0 on
> the pairing survives future updates.

**A node** updates when you press **OTA** on its row in the portal: the node
confirms, reboots into "OTA MODE" and downloads the firmware over its **maintenance
WiFi** (configured once in the node's own portal). If the node
does not have that network configured, the portal reports that it did not respond.

Do not cut power while a unit shows "writing".
