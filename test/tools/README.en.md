# tools/ — Modbus RTU tests

> 🇪🇸 Spanish original: [README.md](README.md)

Python scripts to exercise the Modbus slave of the `nodeIO_master` gateway.
By default they assume firmware with `mbUsb = true`: Modbus goes out over **USB
(UART0, GPIO43/44)**, slave **1**, **19200 8E1**.

## Installation

```sh
pip install -r tools/requirements.txt
```

## Device requirements

The Modbus slave only runs in `MODE_NORMAL`, which needs **≥1 adopted node**.
With an empty table the firmware boots into the portal and does not answer Modbus.

## Usage

```sh
# single snapshot (global block + 8 node blocks, coils and discrete inputs)
python tools/mb_dump.py --port COM8
python tools/mb_dump.py --port COM8 --raw          # + raw registers
python tools/mb_dump.py --port COM8 --parity N     # if you changed the format to 8N1

# over Modbus TCP (firmware with mbTransport = TCP, server :502 over WiFi STA)
python tools/mb_dump.py --tcp 192.168.1.241 --raw

# continuous monitor
python tools/mb_watch.py --port COM8 --interval 1

# write a node relay (slot 0..7)
python tools/mb_relay.py --port COM8 --node 0 --relay 1 --on
python tools/mb_relay.py --port COM8 --node 0 --relay 1 --off
python tools/mb_relay.py --port COM8 --node 0 --relay 2 --pulse
```

Common flags: `--tcp HOST[:PORT]` (Modbus TCP; overrides serial) · `--port --baud
--parity {N,E,O} --stopbits {1,2} --slave --timeout`.

## Register map

In `mb_lib.py` (docstring) and in `../user manual.md` §4. Summary: per node `i`,
base `i*16`; Input Registers FC04 with AI/DI/relays/link/RSSI/age/addr; Discrete
Inputs FC02 with DI + link; Coils FC01/05 with setpoint (`b+0..3`) and pulse
(`b+4..7`). Global block at Ireg 900.
