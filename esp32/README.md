# QDOS on the ESP32-S3

The calculator on a microcontroller instead of a Pi: no Linux, no boot, and
deep sleep between sessions. The shell, the interpreter and the programs are
the same; only the backend underneath is new.

**Target: an ESP32-S3 with 8 MB of octal PSRAM** — the ESP32-S3-WROOM-1-N16R8
module, which the ESP32-S3-DevKitC-1-N16R8 carries; an N8R8 runs it too, short
of DOOM. A chip without PSRAM cannot hold it: the
shell's state and a parsed program need well over the 320 KB a plain ESP32
has. The numbers are below.

It runs on a DevKitC-1-N16R8 with the panel, all 54 keys and a LiPo, waking
from deep sleep on a key. Under Espressif's QEMU it also covers arithmetic,
recursion to the depth limit, every system app, power-off, and the session
coming back on the next boot.

## Building

ESP-IDF 5.5. The component builds Quadrate's runtime, front-end and interpreter
from source: the first configure downloads the Quadrate 0.7.0 source archive,
with u8t and libmpdec, into the build directory (see `../cmake/quadrate.cmake`).

```bash
cd esp32
idf.py build
idf.py -p /dev/ttyACM0 flash monitor
```

On a DevKitC-1 that is the port marked USB. The one marked UART flashes too,
but the console is not on it: the output stops after the ROM's `entry` line,
as if the boot had hung.

Or with no ESP-IDF installed, from this repository's root:

```bash
docker run --rm -it -u $(id -u):$(id -g) -e HOME=/tmp -v $PWD:/work/qdos \
    -w /work/qdos/esp32 espressif/idf:v5.5 idf.py build
```

`QUADRATE_SRC` builds against a local Quadrate tree instead of the release; it
needs `meson subprojects download` run in it once. `idf.py menuconfig`,
under **QDOS**, has the pins, the shell's stack and the call depth.

### Under QEMU

Espressif's QEMU 9.2.2 or later, for the S3's PSRAM; the one in the v5.5 image
is older. `sdkconfig.qemu` moves the console to the UART, and swaps the Sharp
panel, whose SPI QEMU does not emulate, for QEMU's virtual RGB display, shown
in a window at twice the glass's size (`main/qemu_lcd.c`). From the top of the
tree:

```bash
make esp32-qemu
```

That builds with `idf.py`, or the Docker image when there is none, fetches the
QEMU release on first use, and boots. Type at the terminal it was started from,
as at the serial console, below; the window has no keyboard. Each change to the
stack is logged there too, with how much of the shell's stack it has taken.
`QEMU_DISPLAY=none` drops the window, and Ctrl-a x quits.

## Wiring

All of it is in menuconfig; these are the defaults.

| | GPIO | |
|---|---|---|
| Panel VIN | 3V3 | Not 5V: on a DevKitC-1 powered through its USB port, the panel stayed blank from 5V |
| Panel GND | GND | |
| Panel 3Vo | — | The breakout's regulator output; leave it open |
| Panel SCLK | 39 | SPI2, 2 MHz |
| Panel DI (MOSI) | 40 | |
| Panel CS | 41 | Active high, as on the Pi |
| Panel DISP | — | The breakout pulls it up; set a pin to drive it |
| Key rows 0–9 | 8–17 | Open-drain, top row first |
| Key columns 0–5 | 1, 2, 4, 5, 6, 7 | Pull-ups. Must be RTC GPIOs (0–21): they wake the chip |

Left alone on purpose: 0, 3, 45 and 46 are strapping pins, 19 and 20 are the
USB port, and 26 to 37 belong to the flash and the octal PSRAM.

The matrix is the pad's own layout from `src/hal/sim/keypad_ui.c`: row *r*, key
*c* in that row goes to row pin *r* and column pin *c*, and a five-key row leaves
column 5 unwired. Put a diode on each key if three keys at the corners of a
rectangle might ever be down together. Each press is logged at the console as
`key row r col c`, to check the wiring against.

The panel is the Adafruit 4694 breakout, as in [docs/hardware.md](../docs/hardware.md),
on 3V3 logic. Only the lines that changed are sent, and VCOM is toggled once a
second.

## The serial console

The USB port is a keyboard too, as a USB keyboard is on the Pi: what the
simulator's keyboard does, a terminal does. Digits and operators are their
keys, Enter is ENTER, Backspace is DEL, Tab completes, and Escape is ESC. The
arrows are the arrows, F1–F5 the soft row, and F10 is power.

## Uploading

The same port takes files for the inbox, as the Pi's USB drive does, through
`qdosctl` from `tools/qdosctl` (`make install-qdosctl` puts it, its man page
and its bash completion under `/usr/local`):

```bash
qdosctl upload hello.qd ../qdos-doom/doom   # a program, and an app's folder
qdosctl list
qdosctl remove hello.qd
qdosctl push 1 -3 2 && qdosctl run quad     # type at it, too
```

The shell reads the inbox again as soon as a file lands, so a new app is in
APPS without a restart. Nothing else may have the port open meanwhile, a
monitor included. An upload is a Ctrl-B and a command line, which typing never
sends, then the file's bytes; each file is checked against its CRC-32 and
renamed into place whole. See `src/hal/serial_console.c`, which the simulator
serves too, and qdosctl(1). A native module
cannot be uploaded: with no dynamic linker it has to be built in, as DOOM is.

## Power

Power-off saves the session, as everywhere, then the chip goes into deep sleep
with every key row held low, so any key wakes it. Waking is a fresh start
that restores the session from flash: under QEMU the shell is up 1.3 s after
reset, which the real chip has yet to time. Auto-off goes the same way.

On battery, a single LiPo goes through a charger board with a boosted 5 V
output, and that goes through a switch into the DevKit's 5V pin. A board that
only passes the cell's 3.0–4.2 V on works through the same pin, but leaves the
DevKit's 3.3 V regulator little headroom as the cell runs down. The board must
keep its output up at deep-sleep current, or no key can wake the chip; many
boost boards switch off at light load. Switch off before plugging in the
DevKit's own USB port, or the two 5 V supplies meet.

**Open:** VCOM stops while the chip sleeps, and the panel is still powered.
The breakout cannot switch itself off, so either the panel's supply gets a
switch, or the ULP coprocessor keeps toggling VCOM through sleep.

## Memory

Measured under QEMU. What lives where:

| | where | size |
|---|---|---|
| The shell's stack | internal RAM | 224 KB, of which the shell uses 42 KB and each Quadrate call level about 1.25 KB more |
| The shell's state, parsed programs, the value stack | PSRAM, by `malloc` | 0.5–0.9 MB |
| The shell's and Quadrate's static buffers | PSRAM, by linker fragment | 150 KB |
| Free once the shell is up | | 153 KB internal, 7.5 MB PSRAM |

The stack has to be internal RAM: the store is on flash, and a task whose stack
is in PSRAM may not touch flash. That is what limits recursion. Quadrate
refuses a call deeper than `QDOS_CALL_DEPTH`, 100 by default against the Pi's
256, which keeps 99 levels at 165 KB well inside the stack.

## Storage

| partition | | |
|---|---|---|
| `system` | 512 KB, read-only FAT | `programs/system`, built into an image and flashed with the firmware |
| `data` | 4 MB, wear-levelled FAT | `user/` — everything QDOS writes; `inbox/` — uploads |

The layout fits 8 MB of flash.

## What the Pi has that this does not

- **Uploaded native modules.** There is no dynamic linker. A module can only be
  linked into the firmware and listed in `main/builtins.c`; the app folder then
  holds a file of its name, and opening that is a lookup. DOOM is done this way,
  below.
- **The USB drive.** The S3 has a USB device controller and TinyUSB has a
  mass-storage class, so this is possible, but it is not done. The inbox is
  written over the console instead, by `qdosctl`.
- **A battery gauge.** Nothing measures the cell yet.
- **The time of day.** It reads as unset until something sets the clock. The
  RTC keeps the time through deep sleep, but nothing sets it yet.

## DOOM

`sdkconfig.doom` builds DOOM in: the doomgeneric engine and qdos-doom's host,
from `../doomgeneric` and `../qdos-doom` beside this tree, in `components/doom`.
The `doom` app folder -- `main.qd`, `doom1.wad` and a stand-in `libdoom.so` -- is
put in the system store, which is 6 MB for it, so it needs 16 MB of flash (an
N16R8). Put the shareware `doom1.wad` in `../qdos-doom/doom`, or point `DOOM_WAD`
at it, then from a fresh sdkconfig:

```bash
rm -f sdkconfig
idf.py -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.doom" build
```

Changing the partition table moves the data partition, so the first flash
starts the store empty. Internal RAM is the tight part: DOOM's own buffers are
in PSRAM, `info.c`'s tables stay in flash, and the internal reserve is 32 KB
instead of 64, which leaves the shell up with 76 KB internal free. Every frame
goes to the panel whole, at 2 MHz, which is about 50 ms of the frame time.

## How the port is put together

- `components/quadrate`: Quadrate's runtime, front-end, interpreter, u8t and
  the math module, compiled from the Quadrate tree. It uses that tree's
  `platform/pthread` (newlib has no C11 threads) and `platform/none` (no
  processes, no dynamic linker).
- `components/qdos_core`: the same sources as `qdos_core` in `meson.build`, less
  the evdev keypad and the fbdev blit. It is built with `QDOS_NO_DLOPEN` and
  `QDOS_CAPTURE_STDIO`, which catches what `print` writes through a per-task
  `stdout` rather than a pipe.
- `main/`: the backend (`hal_esp32.c`), the panel (`sharp_lcd.c`), the matrix
  (`keymatrix.c`), the USB port's half of the serial console (`serial_keys.c`;
  what its bytes mean is `src/hal/serial_console.c`, shared with the
  simulator) and the entry point.
