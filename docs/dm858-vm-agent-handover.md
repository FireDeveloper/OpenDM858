# OpenDM858 VM agent handover

Orientation for a coding agent working on OpenDM858 inside the Debian build-host VM. Read this first, then `README.md` and the docs it links. Treat it as a starting map, not a spec: the code and the reverse-engineering notes are the source of truth, and line numbers drift.

## What this project is

OpenDM858 is a free, open replacement for the software of the Rigol DM858 bench multimeter: a mainline Linux kernel plus a Rust application that runs the meter directly, in place of the stock Android system and its closed BlueDamsel app. The hardware is an Allwinner R40 (A40i-H) with a Hycon HY3131 analog front end and a 1024x600 display. The app measures the meter's functions, renders the screen in software, and drives the HY3131 over SPI, the front panel over UART, the input relays over a 74HC595 chain, and the display, beeper and RTC. Background is in `README.md` and `docs/`.

## The environment you are in

This VM is the build host, not the meter. Nothing here runs on the instrument; the instrument receives built images over USB (FEL), adb, ssh, or the stock USB-stick updater.

- Host setup: `kernel/sunxi/setup-host.sh` installs the toolchain, the ARM cross compiler, Docker, adb and sunxi-fel on Debian/Ubuntu (apt). On a non-apt distro install the equivalents by hand, including an `arm-linux-gnueabihf-gcc` (the linker named in `meter/.cargo/config.toml`).
- Rust: the toolchain is pinned in `rust-toolchain.toml` (channel 1.99.1, target `armv7-unknown-linux-musleabihf`). The first `cargo` run installs the release and the target, which needs network.
- Kernel and U-Boot build in Docker; the Rust crates build with the host toolchain plus the armv7 musl target.
- The meter is reached over the network: default static IP 192.168.50.147, adb on port 55555, ssh as root. FEL flashing needs raw USB access to the meter (a udev rule for USB `1f3a:efe8`) and a USB-serial adapter for the console. The serial group is `dialout` on Debian/Ubuntu.

## Build, test, run

There is no workspace root; each crate builds on its own.

- Tests: `cargo test` in each crate (`hal`, `dmm`, `render`, `meter`, `dmmd`). The hardware front end in `hal` is `#![cfg(target_os = "linux")]`, so its tests run on Linux only.
- Release binary: `cd meter && cargo build --release --target armv7-unknown-linux-musleabihf`. The static ARMv7 binary lands at `target/armv7-unknown-linux-musleabihf/release/opendm858`.
- Kernel and image: `kernel/sunxi/build.sh` (Linux 6.12 for the R40), `kernel/sunxi/uboot/build.sh` (U-Boot), `kernel/sunxi/initramfs.sh` (the boot image: kernel + U-Boot + opendm858).
- Try on the meter without installing: `adb reboot efex` then `kernel/sunxi/fel-boot.sh` boots the build into RAM; a power cycle returns everything, nothing is written to the eMMC.
- Preview the screen on the host: the app has headless modes `--repl`, `--script`, `--shot`; `python3 meter/tools/ui-server.py` serves the screen in a browser at `http://localhost:8123` and drives it over the script commands.
- Drive a running build: `echo 'key cap' > /tmp/opendm858-cmd`; `echo dbg > /tmp/opendm858-cmd` dumps the front end's last decode trace to `/tmp/opendm858.log`; `reg rr [vv]` reads and writes HY3131 registers live, `rawcfg` writes a whole configuration row.

Full detail: `docs/dm858-build.md`.

## Repository layout

- `hal/` the hardware layer: the HY3131 front end and its configuration tables, the stock calibration decode, the 595 relays, the front panel.
- `dmm/` the measurement domain: functions, ranges, autorange, REL/dB/dBm/statistics, SCPI.
- `dmmd/` the SCPI daemon.
- `meter/` the screen and application; `meter/tools/ui-server.py` is the browser viewer.
- `render/` the software renderer: canvas, font atlas, PNG encoder.
- `kernel/sunxi/` Linux, U-Boot, the boot scripts (FEL, the initramfs) and the install tools (`emmc-install.sh`, `mkbootimg.py`, `build-gel.py`).
- `docs/` the reverse-engineering notes, the build instructions and the verification records.

## What to work on

The plan and ordering live in `docs/dm858-feature-roadmap.md`. Start at Wave 0 (surface data already in the code: internal-temperature display, warmup/settled indicator, duty cycle and pulse width, screenshot) and Wave 1 (aperture/NPLC resolution, the committed chrony frequency timebase, metrology statistics). The roadmap carries each feature's landing point, effort, risk tag, and the chrony mini-spec: the frequency apply point is the `4_915_280.0` constant in `hal/src/dm858/stock_hw.rs`, and the measurement reuses the harvest loop's tick-and-span accumulation. Read the roadmap's "open hardware questions" before touching any feature tagged as needing bench verification.

Read these before changing the front end or the boot path: `docs/dm858-hy3131.md` (the HY3131 protocol and registers), `docs/dm858-boot.md` (the boot chain and install), `docs/dm858-reference-measurements.md` (what is verified against the Fluke), `docs/dm858-595-map.md` (the relay byte map).

## Safety

- This is experimental test-equipment software, not a calibrated instrument. Do not rely on its readings for anything that matters.
- The stock system, its calibration and its licence live in partitions that are never written. FEL/RAM boot writes nothing to the eMMC and a power cycle restores the meter; prefer it for testing.
- The 74HC595 latch state is unreadable and the software cache is the only record. Writing arbitrary 595 bytes can actuate range and input relays; any first actuation must default to a known input-safe, highest-range state (see `docs/dm858-595-map.md` and the safety notes in `docs/dm858.md`).

## House rules for code and commits

These match the maintainer's working style; follow them even if your own defaults differ.

- Source is strict ASCII. The long em and en dash are banned in code and docs; write `-` or `--`. Markdown prose is one line per paragraph, uncapped; code comments are one sentence per line, wrapped at 160 characters.
- Comments use the team prefix system: `//&` file regions, `//^` and `//-` in-function structure, `//?` rationale (the non-obvious why), `//!` a single-line hazard; trailing plain-comment intent labels on statement lines; `//TODO:` `//BUG:` `//TEST:` tags.
- Do not write a number that counts what the repo contains (functions, files, presets); keep numbers that are values (sizes, offsets, limits, measured figures).
- Keep each item's doc comment in step with its signature and behaviour in the same edit.
- Do not hand-edit generated or fetched third-party sources (for this repo, the Linux and U-Boot trees the kernel scripts fetch, and the reverse-engineered vendor tables); work in the project's own crates and scripts.
- Git: do not stage, commit or push unless the maintainer asks in that instance. Commit messages and pull-request bodies carry no attribution lines (no Co-Authored-By, no generated-with footer).

## Notes verified while preparing this handover

- Windows cannot build the `meter` binary (its headless path uses Unix-only I/O: `fcntl`, raw fds, mmap); the library crates (`render`, `dmm`, `hal`) do build there. This VM is the build environment.
- The source tree distributed as a zip has no git history; the code with history lives in the fork this handover was pushed to.
