# USB flashing — `nodeIO_master`

> 🇪🇸 Spanish original: [README.md](README.md)

Board: **Heltec WiFi LoRa 32 V3** (ESP32-S3, 8 MB flash, QIO @ 80 MHz).
Partition table `default_8MB.csv` (**dual-OTA**: 3.19 MB app0/app1).

> USB flashing is only needed for a unit's **first boot** or
> after bumping `CFG_MAGIC`. Afterwards the gateway updates itself over OTA (see
> `README.md` §9 and [`orchetra/OTA_ROLLOUT.md`](https://github.com/asdrubalfuentes/orchetra/blob/main/OTA_ROLLOUT.en.md)).

## From the repo

```sh
pio run -t upload
```

## With esptool (standalone binaries)

| File | Offset |
|---|---|
| `bootloader.bin` | `0x0000` |
| `partitions.bin` | `0x8000` |
| `boot_app0.bin` | `0xe000` |
| `firmware.bin` | `0x10000` |

```sh
esptool.py --chip esp32s3 --port COM? --baud 460800 write_flash -z \
  0x0000 bootloader.bin  0x8000 partitions.bin  0xe000 boot_app0.bin  0x10000 firmware.bin

# app only (bootloader already present):
esptool.py --chip esp32s3 --port COM? --baud 460800 write_flash -z 0x10000 firmware.bin
```

## Notes

- **Default Modbus transport: TCP :502** over WiFi STA (the plant network is
  configured in the portal). RTU on RS-485/USB remains as a bench fallback.
- With `mbUsb = true` (RTU over USB, UART0 GPIO43/44) the log console is
  disabled. For RS-485 on `Serial1`, untick "Output over USB" in the portal.
- The Modbus map (MAP A) is in `README.md` §5 and in
  [`orchetra/REGISTER_MAP.md`](https://github.com/asdrubalfuentes/orchetra/blob/main/REGISTER_MAP.en.md) — it is **frozen byte for byte**.

## Reset via DTR/RTS when opening the port (CP210x)

The Heltec USB resets the ESP32 if DTR/RTS go high when the port is opened → a boot loop
when a Modbus client connects carelessly. In Python:

```python
ser = serial.Serial()
ser.port = "COM8"; ser.baudrate = 19200
ser.dtr = False; ser.rts = False        # BEFORE open()
ser.open(); time.sleep(3)               # wait for reset + LoRa acquire
```

The scripts in `test/tools/` already do this. Hardware alternative: a USB cable without
DTR/RTS, or bridging the reset capacitor (C9).

## Pins (configurable in the portal)

| Signal | Default pin |
|---|---|
| Modbus RX / TX | GPIO43 / GPIO44 (UART0/USB) · or GPIO2 / GPIO3 (Serial1) |
| Modbus DE/RE | GPIO4 (Serial1/RS-485 only) |
| Button F1 / F2 | GPIO47 / GPIO48 |
| Builtin button (portal, >5 s) | GPIO0 |
