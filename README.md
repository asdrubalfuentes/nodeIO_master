<div align="center">

# nodeIO_master

**Pasarela LoRa ⇄ Modbus TCP/RTU con puente MQTT: integra hasta 8 nodos remotos con un PLC Siemens LOGO! 9 y con la nube.**

![ESP32](https://img.shields.io/badge/ESP32-S3%20%C2%B7%20Heltec%20V3-E7352C?logo=espressif&logoColor=white) [![PlatformIO](https://img.shields.io/badge/PlatformIO-Arduino-F5822A?logo=platformio&logoColor=white)](https://platformio.org) ![LoRa](https://img.shields.io/badge/LoRa-915%20MHz-1C9C8C) ![Modbus](https://img.shields.io/badge/Modbus-TCP%20%C2%B7%20RTU-0A66C2) ![MQTT](https://img.shields.io/badge/MQTT-TLS-660066?logo=mqtt&logoColor=white) [![Release](https://img.shields.io/github/v/release/asdrubalfuentes/nodeIO_master?label=release)](https://github.com/asdrubalfuentes/nodeIO_master/releases/latest)

🇪🇸 **Español** · [🇬🇧 English](README.en.md)

</div>

<p align="center"><img src="https://raw.githubusercontent.com/asdrubalfuentes/nodeIO_Hardware/main/3D_PCB1_2026-08-30.png" alt="nodeIO board (3D render)" width="420"></p>

## ✨ Lo más destacado

- **Sondeo no bloqueante** de hasta 8 nodos `nodeIO`, con cola de escrituras y detección online/offline.
- **Servidor Modbus TCP :502 por WiFi y/o RTU por RS-485**, con un mapa de registros versionado y congelado (Mapa A / A2 / G).
- **Puente MQTT** con tópicos JSON por planta, estación y nodo, y comandos desde la nube sin consumir conexiones del PLC.
- **Autoactualización OTA** cada 6 h y disparo de OTA a los nodos desde el portal; la identidad (tabla de nodos, canal, WiFi) sobrevive a las actualizaciones.
- **Herramientas de prueba en Python** para volcar, vigilar y probar el mapa Modbus.

## 🧩 Parte de un sistema completo

Este repositorio es una pieza de la **plataforma de telemetría y control de pozos de AYSAFI**: E/S remotas por LoRa, pasarela Modbus, PLC Siemens LOGO! 9, HMI táctil y puente a la nube. Cada pieza vive en su propio repo y todas cumplen un mismo contrato de registros.

```
 Campo / Field                      Planta / Plant                         Nube / Cloud
 ┌─────────────┐   LoRa 915 MHz   ┌───────────────┐  Modbus TCP  ┌──────────────┐
 │ nodeIO  ×8  │ ───────────────► │ nodeIO_master │ ◄──────────► │ LOGO! 9 PLC  │
 │ 4-20 mA, DI │                  │   (gateway)   │              │ / PLC-SIM    │
 │ relés/relays│                  └──────┬────────┘              └──────────────┘
 └─────────────┘                         │ Modbus TCP ──► miHMI / miHMI7
                                         └ MQTT/TLS  ──► broker ──► SCADA / apps
```

| Repo | Rol |
|---|---|
| [nodeIO_Hardware](https://github.com/asdrubalfuentes/nodeIO_Hardware) | Placa electrónica (PCB) del nodo remoto |
| [nodeIO](https://github.com/asdrubalfuentes/nodeIO) | Firmware del nodo remoto LoRa · 4 AI · 4 DI · 4 relés |
| [nodeIO_master](https://github.com/asdrubalfuentes/nodeIO_master) | Pasarela LoRa ⇄ Modbus TCP/RTU + puente MQTT **← este repo** |
| [orchetra](https://github.com/asdrubalfuentes/orchetra) | Contrato de registros, lógica del PLC y documentación del sistema |
| [miHMI](https://github.com/asdrubalfuentes/miHMI) | HMI táctil 2,8" (ESP32 CYD, LVGL) |
| [miHMI7](https://github.com/asdrubalfuentes/miHMI7) | HMI táctil 7" (ESP32-S3, LVGL) |
| [modbusWEB](https://github.com/asdrubalfuentes/modbusWEB) | Herramienta web Modbus + simulador del PLC |

---

## 📘 Documentación técnica

Pasarela **LoRa ↔ Modbus** para **Heltec WiFi LoRa 32 V3** (ESP32-S3 + SX1262).
Sondea hasta 8 nodos `nodeIO` por LoRa y los expone como **servidor Modbus**:
**TCP :502 sobre WiFi STA** (por defecto — es la vía hacia el PLC LOGO! 9 / PLC-SIM)
y/o **RTU** en RS-485/USB (respaldo de banco). El mapa es el **MAPA A** del
contrato [`orchetra/REGISTER_MAP.md`](https://github.com/asdrubalfuentes/orchetra/blob/main/REGISTER_MAP.md).
El descubrimiento y la adopción de nodos se hacen desde su portal cautivo.

Antes fue un clon de [`nodeIO`](https://github.com/asdrubalfuentes/nodeIO); hoy solo comparte `src/io.{h,cpp}` y
`src/images.h` byte a byte.

---

## 1. Toolchain

```sh
pio run
pio run -t upload
pio device monitor -b 115200      # solo log; Modbus va por RS-485
```

`platformio.ini` → `lib_deps`: `ropg/Heltec_ESP32_LoRa_v3`, `bakercp/CRC32`,
`emelianov/modbus-esp8266`.

---

## 2. Arquitectura

| Módulo | Responsabilidad |
|---|---|
| `src/main.cpp` | Estados `MODE_NORMAL` / `MODE_PORTAL` / `MODE_MENU` / `MODE_NODE_VIEW`, splash, OLED de estado, botones. `otaMaybeCheck()` (al conectar la WiFi y cada 6 h). **Único TU que incluye `heltec_unofficial.h`.** |
| `src/master_config.{h,cpp}` | `MasterConfig` en NVS (namespace `masterio`, blob + magic): LoRa, transporte Modbus (`mbTransport`, `mbTcpPort`), RTU, **WiFi STA** (`staSsid/staPass/staStatic/staIp/...`), polling, IO local, AP y **tabla de nodos** `MasterNode nodes[8]`. Helpers `masterFindByMac/Addr`, `masterAddNode`, `masterRemoveNode`, `mbFormatToConfig`. |
| `src/lora_master.{h,cpp}` | Lado LoRa: `masterBegin()`, `masterPollLoop()` (round-robin `RD`, cola de escritura `WR`/`WP`, marcado online/offline en `snap[8]`), y los bloqueantes `masterDiscover()` / `masterAdopt()` / `masterRelease()` usados por el portal. |
| `src/net_master.{h,cpp}` | WiFi STA para Modbus TCP: `netBegin()` (arranca STA si `mcfg.staEnabled`), `netLoop()` (FSM de reconexión), `netStaUp()` / `netStaIp()`. Independiente de la radio LoRa. Solo en MODO NORMAL; el portal sigue en SoftAP. |
| `src/modbus_gw.{h,cpp}` | **`ModbusRTU` + `ModbusIP`** (misma API `ModbusAPI<T>`). El mapa y `publish()` se escriben una vez con plantillas (`mapRegister<>`, `publishTo<>`) y se aplican al/los transporte(s) activo(s) según `mcfg.mbTransport`. El servidor TCP arranca cuando la WiFi STA obtiene IP. Callbacks `onSetCoil` → `masterQueueRelays/Pulse` (con sombra `relaySet[][]` para no depender de qué backend recibió la escritura). |
| `src/portal_master.{h,cpp}` | Portal cautivo (DNS :53 `*`, WebServer :80). Rutas `/` `/save` `/scan` `/rollcall` `/adopt` `/remove` `/toggle` `/nodeota`. La radio sigue viva en modo portal para descubrir/adoptar. |
| `src/ota_update.{h,cpp}` | Cliente **OTA "GitHub Releases pull"** (módulo común de [`orchetra/tools/ota`](https://github.com/asdrubalfuentes/orchetra/tree/main/tools/ota)): `version.txt` → `firmware.bin` + verificación `SHA-256`. Autoactualiza el gateway; ver §9. |
| `src/io.{h,cpp}` | Copia de `nodeIO` (pines/ISR/relés). Aquí solo se usan los botones y, si `localIoEnabled`, las lecturas AI/DI. |

`lora_master.cpp` y `modbus_gw.cpp` incluyen `<RadioLib.h>` / `<ModbusRTU.h>` y
`extern SX1262 radio;` (la instancia global vive en `heltec_unofficial.h`,
incluido solo por `main.cpp`).

Dependencias entre módulos: `modbus_gw` → `lora_master` (lee `snap[]`, encola
escrituras). `portal_master` → `lora_master` + `master_config`. Sin ciclos.

---

## 3. Flujo

```
setup(): heltec_setup(); masterConfigLoad(); ioInit(0,0); splash();
         nodeCount == 0 ? { masterBegin(); enterPortal(); }
                        : { masterBegin(); netBegin(); modbusBegin(); MODE_NORMAL }

loop():  heltec_loop();
         BUTTON_1 > 3 s -> enterPortal()   (para polling+Modbus; radio sigue viva)
         MODE_PORTAL: portalLoop(); drawPortalScreen(); return;
         MODE_NORMAL: netLoop(); masterPollLoop(); modbusTask(); drawStatusScreen();
```

`modbusTask()` arranca el servidor Modbus TCP la primera vez que `netStaUp()` es
cierto (evita hacer `bind` sin red), luego sirve `task()` y publica `snap[]`.

`masterPollLoop()` es una máquina de estados no bloqueante: cada `pollMs` avanza
al siguiente slot habilitado y envía `RD` (o el `WR`/`WP` encolado); espera
`ackTimeoutMs`; `offlineAfter` fallos → `snap[i].online = false`.

---

## 4. Protocolo LoRa

Misma trama que el nodo (ver [`nodeIO/PROTOCOL.md`](https://github.com/asdrubalfuentes/nodeIO/blob/main/PROTOCOL.md)), incluidos los añadidos de
aprovisionamiento:

- `DISC` (→255) → el gateway recoge `IAM,<mac>,<fw>` de los nodos sin adoptar.
- `ROLLCALL` (→255) → los nodos **ya adoptados** responden `HERE,<mac>,<addr>,<masterAddr>`.
  `masterRollcall()` reconstruye `mcfg.nodes[]` desde ahí (solo los que dicen ser
  suyos y con dirección libre) y persiste. Se lanza al arrancar con la tabla vacía
  y desde el botón del portal. Los nodos **no** se des-adoptan; `RELEASE` sigue
  siendo la única vía. `dispatchReply()` también absorbe balizas `HERE` no
  solicitadas durante el sondeo normal.
- `ADOPT,<mac>,<addr>,<freq>,<sf>,<bw>,<cr>,<sync>,<pwr>` (→255) → el nodo guarda
  dirección + canal y responde `ACK,<mac>`.
- `RELEASE,<mac>` → el nodo vuelve a "sin adoptar".
- `OTA,<mac>` → `masterOtaTrigger(slot)` (bloqueante, desde el portal `/nodeota`):
  el nodo confirma `ACK,<mac>,OTA` y reinicia en modo actualización. Ver §9.
- Operación: `RD` → `ST,...`; `WR,<r1..r4>`; `WP,<idx>,<ms>`.

El gateway usa `mcfg.masterLoraAddr` (def. 200) como `src` y `mcfg.lora*` como
canal autoritativo, que empuja en cada `ADOPT`.

---

## 5. Mapa Modbus (MAPA A del contrato)

Es el **MAPA A** de [`orchetra/REGISTER_MAP.md`](https://github.com/asdrubalfuentes/orchetra/blob/main/REGISTER_MAP.md),
**congelado byte a byte**. Definido en `modbus_gw.h`. Unit ID `mcfg.mbSlaveId`
(el servidor TCP responde con cualquier Unit ID). Bloque por nodo `i` = 0..7,
base `i*16`: Input Reg (AI/DI/relés/link/RSSI/edad/addr/fw), Discrete Inputs (DI +
link), Coils (consigna de relé + disparo de pulso). Bloque global en Ireg 900;
bloque IO local (si `localIoEnabled`) en Ireg 904+ y Coil 900+.

**Transporte** (`mcfg.mbTransport`): `MBT_TCP` (def., `:mcfg.mbTcpPort` = 502
sobre WiFi STA), `MBT_RTU` (RS-485/USB), `MBT_BOTH`. En `MBT_BOTH` una escritura
de coil en un backend no se refleja en el otro (bench; en planta se usa solo TCP).

> **Al subir `CFG_MAGIC`** (p.ej. la migración a WiFi STA, `03`), la NVS vieja no
> valida y la tabla de nodos queda vacía — pero el arranque lanza **`ROLLCALL`**
> y la reconstruye sola desde los nodos en el campo (que ya **no** se
> des-adoptan). Si alguno no aparece, usa el botón ROLLCALL del portal o
> re-adóptalo. Tras un cambio de `CFG_MAGIC` **el OTA no basta**: hay que flashear
> por USB una vez.

---

## 6. Cómo extender

**Nuevo campo de config:** añádelo a `MasterConfig`, default en
`masterConfigFactory()`, **sube `CFG_MAGIC`** en `master_config.cpp`, e input en
`portal_master.cpp::buildPage()` + parseo en `handleSave()`.

**Nuevo registro Modbus:** amplía `NODE_BLK` o el bloque global en `modbus_gw`,
dando de alta en `modbusBegin()` y publicando en `publish()`.

**Otro comando LoRa saliente:** añade un `sendFrame(addr, "XX,...")` y, si espera
respuesta, un caso en `dispatchReply()`.

**Multi-master:** cada nodo solo obedece `ADOPT`/`RELEASE` con su MAC y, ya
adoptado, filtra por `masterAddr`. Para mover un nodo, `masterRelease()` en un
gateway y `masterAdopt()` en el otro.

---

## 7. Sincronización con nodeIO

Solo `src/io.{h,cpp}` y `src/images.h` deben mantenerse idénticos entre ambos
proyectos. `platformio.ini` diverge (este añade `modbus-esp8266`). Todo lo demás
es específico del gateway.

---

## 8. Notas de hardware

- UART1 Modbus por defecto en GPIO2/3 + DE GPIO4 = regleta AI del carrier; válido
  con `localIoEnabled = false`. Configurable en el portal.
- `mb.begin(&Serial1, dePin)` gestiona el DE/RE del RS-485; `dePin = -1` → UART TTL
  sin control de dirección.
- WiFi (2.4 GHz, radio interna del ESP32-S3) y LoRa (915 MHz, SX1262 por SPI) son
  independientes: coexisten sin interferir. `net_master.cpp` usa `WiFi.setSleep(false)`
  para latencia de Modbus TCP (el gateway va con alimentación fija).
- **STA vs portal:** en MODO NORMAL, si `staEnabled`, el gateway se une a la WiFi
  de planta (STA). El portal cautivo sigue siendo SoftAP y solo vive en MODO
  CONFIG; al guardar se reinicia y vuelve a STA.

---

## 9. OTA (autoactualización + disparo a nodos)

Módulo `src/ota_update.{h,cpp}` + CI `.github/workflows/release.yml` — modelo
"GitHub Releases pull" de [`orchetra/OTA_ROLLOUT.md`](https://github.com/asdrubalfuentes/orchetra/blob/main/OTA_ROLLOUT.md).

- **Publicar:** `git tag vX.Y.Z` sobre `main` → el workflow compila con
  `-D FW_VERSION_OVERRIDE=X.Y.Z` y publica un Release `latest`
  (`firmware.bin` + `version.txt` + `firmware.sha256`). Sin CI se usa
  `FW_SEMVER` de `main.cpp` (`1.2.0`). Sin secrets: la WiFi del gateway vive en
  NVS/portal.
- **Gateway:** `otaMaybeCheck()` corre en `MODE_NORMAL` en cuanto `netStaUp()`,
  y luego cada 6 h. Si `version.txt > FW_SEMVER`, descarga, verifica el SHA-256
  mientras escribe la partición OTA libre y reinicia. Durante la descarga
  (~30–60 s) el servidor Modbus queda en pausa.
- **Nodos:** botón **OTA** por fila en el portal → `masterOtaTrigger(slot)` manda
  `OTA,<mac>` y espera el `ACK`. El nodo (nodeIO ≥ 1.3.0) se actualiza por su
  propia WiFi de mantenimiento (ver [`nodeIO/PROTOCOL.md`](https://github.com/asdrubalfuentes/nodeIO/blob/main/PROTOCOL.md)).
- **Chequeo manual del propio gateway** (banco / puesta en marcha), sin
  esperar la ventana de 6 h — ambos reusan `otaMaybeCheck(true)` y muestran
  el progreso en el OLED (`otaOled()`):
  - **F2 mantenido 4-5s** (modo normal).
  - **Comando por Serial/USB** (115200 baud): escribir `buscar actualizacion`
    (o `ota`) + Enter. Se desactiva solo si el USB está en uso como
    transporte Modbus RTU (`mcfg.mbUsb`).
- Partición `default_8MB.csv` = dual-OTA (app0/app1 de 3.19 MB); no se toca.

---

## 10. Puente MQTT (`FW_SEMVER 1.4.0`, **implementado**)

Contrato: [`orchetra/MQTT_BRIDGE.md`](https://github.com/asdrubalfuentes/orchetra/blob/main/MQTT_BRIDGE.md) +
[`REGISTER_MAP.md §7 — MAPA G`](https://github.com/asdrubalfuentes/orchetra/blob/main/REGISTER_MAP.md).

El gateway es el **único publicador MQTT** de la orquestación (el LOGO! no habla
MQTT y no gana conexiones).

- **`modbus_gw` — MAPA G** (solo backend TCP): `mbTcp.addHreg(0, .., 106)` =
  espejo de MAPA B (lo escribe el LOGO! con *Network Output* FC16); `mbTcp.addCoil(1000, .., 32)`
  = comandos de la nube (el LOGO! los lee con *Network Input* FC01). Los coils
  de pulso (`+2/+3/+4/+5/+8/+9`) se auto-limpian tras `MAPG_PULSE_DWELL_MS`
  (1,5 s > periodo del Network Input). API: `modbusMirrorHreg()`, `modbusCmdCoil()`.
- **`mqtt_bridge`** (`PubSubClient` + `ArduinoJson`, TLS opcional vía
  `WiFiClientSecure::setInsecure()`). `mqttBridgeLoop()` en `MODE_NORMAL`:
  reconexión (bloquea ~4 s, reintento 20 s), `loop()`, publicadores por timer
  (`plant`/`station/*`/`node/*` cada `mqttPubMs`; `gw/state`+`nodes` cada 30 s),
  y el callback de `…/cmd`. `gw/cmd rollcall|ota` se ejecutan en `main` fuera del
  callback (`mqttTakeWant*()`).
- **`net_master`** arma **SNTP** al asociar la WiFi (`netEpoch()` → `ts`).
- **Config en el portal cautivo** (fieldset "Puente MQTT"): habilitar, broker,
  puerto, TLS, usuario, clave, sitio, periodo. En `MasterConfig` (claves de
  identidad NVS, ver abajo).
- Relés de nodo desde MQTT (`node/<addr>/relay`) reusan la ruta LoRa `WR`/`WP`
  (no pasan por MAPA G). `station/<s>/scale/set` reservado, aún sin implementar.

### Identidad NVS separada (`master_config`)

La **tabla de nodos**, el **canal LoRa**, la **dir. del master**, la **WiFi STA**
y la **config MQTT** se guardan como **claves sueltas** (`id_*`, sin `magic`) +
un espejo en **LittleFS** (`/id.bin`). Subir `CFG_MAGIC` para features nuevas ya
**no borra el emparejamiento**. `CFG_MAGIC` 03→04 (este bump lo reinicia una
última vez — ver `CHANGELOG.md`).

## Documentación

| Documento | Para quién |
|---|---|
| [`user manual.md`](user%20manual.md) | Instaladores y personal de planta |
| [`firmware/README.md`](firmware/README.md) | Binarios de firmware precompilados |
| [`test/tools/README.md`](test/tools/README.md) | Herramientas de prueba Modbus en Python |
| [`CHANGELOG.md`](CHANGELOG.md) | Historial de versiones |

---

## 👤 Autor

**Asdrúbal José Fuentes** — fundador de **[AYSAFI · Ingeniería y Tecnología](https://aysafi.com)**, Coquimbo, Chile.

Ingeniería de punta a punta: diseño electrónico, firmware embebido, comunicaciones industriales (Modbus, LoRa, MQTT) y software web para automatización, telemetría e IoT. Tecnología desarrollada desde regiones, con foco en soluciones eficientes y sustentables.

📧 [asdrubal@aysafi.com](mailto:asdrubal@aysafi.com) · 🌐 [aysafi.com](https://aysafi.com) · 🗂️ [Más proyectos](https://github.com/asdrubalfuentes)

> ¿Necesitas algo parecido para tu planta, condominio o proyecto? Escríbeme.

<p align="center"><a href="https://aysafi.com"><img src="https://raw.githubusercontent.com/asdrubalfuentes/miHMI/main/assets/logos/src/LOGO%20AYSAFI%20-%20Horizontal.svg" alt="AYSAFI · Ingeniería y Tecnología" width="220"></a></p>
