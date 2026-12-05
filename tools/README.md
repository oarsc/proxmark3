# tools/ (distrobox)

Minimal distrobox container to build and use the Proxmark3. It is based on
`debian:trixie-slim`, with the ARM toolchain and `libbluetooth-dev`.

The host is not modified. `do` builds the image and `dtb` creates the
container and adds the host UART GID inside it only.

## First run

From the repository root:

```sh
./tools/do      # build pm3-utils:local
./tools/dtb     # create/configure the pm3 distrobox
```

`do` with no arguments only builds the image. `dtb` creates the container the
first time, adds the host serial GID inside the container, and puts `pm3`
and the flashing helpers in the container's `PATH`. It uses `--no-entry`, so
no desktop entry is added to your home. No `make udev`, no `make accessrights`,
and no logout.

## Build the project

The image only contains the toolchain and dependencies. Compile the client and
firmware once into the mounted repo:

```sh
./tools/dtb make -j"$(nproc)" PLATFORM=PM3RDV4
```

Use the one matching your hardware:

| PLATFORM      | Device                                            |
|---------------|---------------------------------------------------|
| `PM3RDV4`     | Proxmark3 RDV4 (default)                          |
| `PM3GENERIC`  | RDV1, RDV2, Easy, clones                          |
| `PM5`         | Proxmark5                                         |
| `PM3ICOPYX`   | iCopy-X / Proxmark3 Max (`PLATFORM_EXTRAS=FLASH`) |
| `PM3ULTIMATE` | Proxmark3 Ultimate                                |

For an RDV4 with the Blue Shark BT add-on, add `PLATFORM_EXTRAS=BTADDON`.
If you omit `PLATFORM`, the repo defaults to `PM3RDV4`, which is wrong for
other boards. To set it once, create `Makefile.platform`:

```sh
./tools/dtb sh -c 'printf "PLATFORM=PM3RDV4\n" > Makefile.platform'
```

Edit that file if your board is not an RDV4, then
`./tools/dtb make -j"$(nproc)"` works without the variable.
`./tools/dtb make PLATFORM=` lists every platform.

## Use

```sh
./tools/dtb bash
./tools/dtb pm3 --list
./tools/dtb pm3
./tools/dtb pm3-flash-all   # flash the firmware built for your PLATFORM
./tools/dtb pm3 -p bt:AA:BB:CC:DD:EE:FF
```

You only need to run `make` again after changing the source code. The container
is persistent: packages installed inside survive, and running `dtb` again
reuses it.

## Device access

`dtb` finds the GID of `/dev/ttyACM*`, or the host `uucp`/`dialout` group, and
creates a group with that GID inside the container. Your host user and host
groups are untouched.

If the device is plugged in later or its GID changes, run `./tools/dtb` again
to refresh the group.

## Bluetooth

`bt:<MAC>` and `ble:<MAC>` use the host Bluetooth adapter through distrobox.
For `ble:<name>` (LE name scan), the client needs raw HCI capabilities; run
that one with sudo:

```sh
./tools/dtb sudo ./pm3 -p ble:MyPM5
```

## Optional extras

Install them inside the container; the host is not touched:

```sh
./tools/dtb sudo apt update
./tools/dtb sudo apt install qt6-base-dev
./tools/dtb make clean
./tools/dtb make -j"$(nproc)" PLATFORM=PM3RDV4
```

- Qt: graph window (`hw tune`, `data plot`). It works with the host display
  through distrobox.
- Python: `libpython3-dev` enables `script run` for `.py` scripts. Some
  scripts also need `numpy`, `matplotlib`, `PIL`, `pyaudio`, etc.

## Notes

- The container cannot change host udev or ModemManager. If ModemManager is
  active, it may interfere with the Proxmark.
- If the Proxmark appears as `/dev/ttyACM1`, run `./tools/dtb` again to refresh
  the device group if needed.
- If you move the repository, run `./tools/dtb` again to refresh the `pm3`
  helpers in the container's `PATH`.
