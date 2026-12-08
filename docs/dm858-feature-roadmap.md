# OpenDM858 feature roadmap

Features worth adding to OpenDM858, grounded in the hardware the DM858 already carries (Allwinner R40 + HY3131, a networked mainline Linux box with a software-rendered touchscreen) and in what the reverse engineering has already recovered. Each entry names where it lands in the tree, a rough effort, and whether it is software-only, needs an image change, or needs bench verification first. The disciplined frequency timebase (chrony) is the committed near-term item and has its own mini-spec below.

This is a planning document, not a promise. Line numbers are as of writing and drift; treat them as a starting point, not a contract.

## Hardware headroom

The reasons these features are possible on this exact hardware, mostly from `docs/dm858-hy3131.md` and the HAL:

- DC resolution is software averaging. For DCV/DCI/ACV/ACI the stock firmware hardcodes the HY3131 timing (R22) and changes nothing on the bus on a rate press; the resolution comes from averaging in software. The integration window is therefore OpenDM858's to define.
- R22 exposes the integrator directly: AD1OS[7:5] AD1CHOP[4:3] AD1OSR[2:0], conversion period = OSR * 30 / SYSCLK, doubled by the chopper, SYSCLK ~4.9152 MHz. OSR runs up to 32768 and the chopper is a toggle (`hal/src/dm858/stock_config.rs`, `rate_r22`/`apply_rate_r22`).
- A 24-bit reciprocal counter (CTA/CTB/CTC) already runs for frequency, period and capacitance. `f = CTB / CTA * 4.9152 MHz`; duty cycle is already computed in `counter_vals` (`hal/src/dm858/stock_hw.rs:783`) and thrown away.
- The chip has an internal temperature sensor. The Sensor cold-junction path already reads it (`hal/src/dm858/stock_hw.rs` near the `cj` computation, ~:1204).
- A true-RMS converter (AD2/AD3) is already decoded for ACV/ACI.
- The stock daemon exposes DCV input-impedance control (`RIGOL_ADC_SetDcvImpe`), a Charge/Discharge pair and a hardware accumulator (register 0x30); none of these are in the Rust HAL yet.
- The box is a networked mainline Linux 6.12 system with a BusyBox userland, a software renderer with a PNG encoder (`render/src/png.rs`), a script/command FIFO (`/tmp/opendm858-cmd`, `meter/src/script.rs`), and a browser viewer (`meter/tools/ui-server.py`). Settings persist as key=value under `/data/opendm858/` (`meter/src/net.rs` `save_lines`/`apply_kv` is the template).
- The single apply point for a frequency-timebase correction is the literal `4_915_280.0` at `hal/src/dm858/stock_hw.rs:851` (the `4915.28` at `:783` is debug-only). Period is derived from `freq_hz`, so it is corrected for free.

Today's user-facing settings are function, range, rate (Slow/Medium/Fast), display digits (4..7, display-only), auto-zero and sensor type (`dmm/src/settings.rs`). The rate is the only resolution lever and it is coarse; `digits` does not change the real resolution. Most entries below add fields to that `Settings` struct and its save/load.

## Committed next: disciplined frequency timebase (chrony)

Every frequency and period reading scales by the HY3131's ~4.9152 MHz crystal, so its accuracy is that crystal's ppm error (a raw crystal is tens of ppm and drifts with temperature). chrony disciplines the R40's kernel clock against the network; the firmware measures the HY3131 crystal against that disciplined clock and applies a correction. Expected residual: ~1 ppm typical on a normal network under continuous discipline, single-digit ppm from a one-shot correction, ~0.1 ppm with a local GPS-PPS source. See `docs/dm858-reference-measurements.md` for where the frequency checks live.

Pieces:

- Image (`kernel/sunxi/initramfs.sh`): cross-compile chrony for `armv7-unknown-linux-musleabihf`, pack the binary, add a minimal `chrony.conf` (NTP pool, or a LAN/GPS source), and start it from the network bring-up. `meter/src/net.rs` already spawns dropbear and udhcpc the same way; chrony follows that pattern. chrony is preferred over BusyBox `ntpd` because it filters network asymmetry, tracks drift continuously, and reports its own frequency error so the firmware knows when to trust the clock.
- Measurement (`hal/src/dm858/stock_hw.rs`): the harvest loop in `read_counter` (:824) already accumulates `freq_sum_n` (sum of CTA ticks) and times each window with `std::time::Instant`. Add a separate long-run pair -- total CTA ticks and total monotonic seconds -- that does not reset on publish. `sysclk_actual = ticks / seconds`, and `correction = sysclk_actual / 4_915_280.0`.
- Apply: multiply the constant at :851 (and :783 for a consistent debug line) by `correction`.
- Trust gating: fold the estimate in only once chrony reports the clock disciplined (small skew) and while the internal-temperature "settled" signal holds (Wave 0 item). Update continuously so the correction tracks tempco and aging.
- Persistence: store `correction` under `/data/opendm858/` so a cold boot starts from the last good value and refines as chrony reconverges.

Correctness notes:

- The measurement must stay on `CLOCK_MONOTONIC` (which `Instant` already uses) -- NTP disciplines that clock. `CLOCK_MONOTONIC_RAW` is deliberately not disciplined; do not switch to it.
- The 300 ms..2 s harvest windows carry the SoC crystal's short-term error, so accumulate the ppm estimate over minutes. That long baseline is where chrony's discipline (and its edge over `ntpd`) shows up.
- App-only SNTP was considered and rejected for this: network path asymmetry is a systematic bias that does not average away with a longer baseline, so it leaves a stubborn few-ppm offset. chrony models that out.

## Feature catalog

Effort and tags use the legend at the end. "Lands in" points at the crate and file the work mostly touches.

### Integration and resolution

The headline metrology: beat the stock meter on the same silicon by owning the integration window.

| Feature | Effort | Tags | Lands in |
|---|---|---|---|
| Aperture / NPLC control (replace coarse S/M/F with integration time in power-line cycles; integer-PLC windows locked to 50/60 Hz give mains normal-mode rejection the ~400 ms Slow does not guarantee) | M | [sw] | `dmm/src/engine.rs`, `dmm/src/settings.rs`, `hal/src/dm858/stock_config.rs` |
| Live uncertainty readout (show the reading with +/- standard error in ppm from the sample spread over the aperture) | S | [sw] | `dmm/src/engine.rs`, `meter/src/screen.rs` |
| Chopper toggle / low-offset mode (AD1CHOP in R22; cancels offset and 1/f noise on 100 mV DC and low ohms; complements the existing auto-zero) | S | [sw] | `hal/src/dm858/stock_config.rs`, `dmm/src/settings.rs` |

### Input path

| Feature | Effort | Tags | Lands in |
|---|---|---|---|
| Selectable DCV input impedance (10 M vs >10 G; `RIGOL_ADC_SetDcvImpe` exists in the stock daemon, absent from the Rust HAL; >10 G stops the meter loading high-impedance sources on low ranges) | M | [hw] | `hal/src/dm858/stock_hw.rs`, `dmm/src/settings.rs` |
| Offset-compensated 4WR ohms (measure with the source current, then reversed or off, and difference out thermal EMF; the flagship low-ohm feature) | M | [hw] | `hal/src/dm858/stock_hw.rs`, `dmm/src/engine.rs` |

### Counter and timer

| Feature | Effort | Tags | Lands in |
|---|---|---|---|
| Duty cycle and pulse width as readings (`counter_vals` at `stock_hw.rs:783` already returns duty; surface it as a secondary value) | S | [sw] | `hal/src/dm858/stock_hw.rs`, `dmm/src/reading.rs`, `meter/src/screen.rs` |
| Selectable gate time for frequency (trade speed against resolution; the harvest span logic at `stock_hw.rs:846` already parameterizes this) | S | [sw] | `hal/src/dm858/stock_hw.rs`, `dmm/src/settings.rs` |
| Totalizer / event counter (open the gate and count edges for batch and pulse counts) | M | [hw] | `hal/src/dm858/stock_hw.rs`, `dmm/src/engine.rs` |
| Disciplined timebase (chrony) -- see the committed section above | M | [img] | image, `hal/src/dm858/stock_hw.rs`, `meter/src/net.rs` |

### Thermal

The chip's internal temperature sensor is already read for cold-junction compensation, so the meter can see its own die temperature now.

| Feature | Effort | Tags | Lands in |
|---|---|---|---|
| Internal-temperature display (surface the code already read in the cold-junction path) | S | [sw] | `hal/src/dm858/stock_hw.rs`, `meter/src/screen.rs` |
| Warmup / settled indicator (watch the internal temp plateau; show SETTLED when drift stops, so the user knows when a reading is in spec, and it gates the timebase correction) | S | [sw] | `dmm/src/engine.rs`, `meter/src/screen.rs` |
| Tempco logging and correction (plot reading against internal temp; optionally learn and apply a per-unit tempco) | M | [sw] | `dmm/src/engine.rs` |

### AC path

| Feature | Effort | Tags | Lands in |
|---|---|---|---|
| AC+DC total RMS and crest factor (peak/RMS); the AC path already decodes the RMS converter for ACV/ACI | M | [hw] | `hal/src/dm858/stock_hw.rs`, `dmm/src/engine.rs` |

### Statistics and analysis

Reuse the existing trend buffer and MIN/MAX/REL stats.

| Feature | Effort | Tags | Lands in |
|---|---|---|---|
| Histogram, drift (ppm/hour trend line), peak-to-peak, sigma | M | [sw] | `dmm/src/engine.rs`, `meter/src/screen.rs` |
| Allan deviation vs tau (characterize a reference's stability; absent from meters at this price) | M | [sw] | `dmm/src/engine.rs`, `meter/src/screen.rs` |
| Math channels and expression evaluator (power from V*(1/shunt), dBm into arbitrary Z, custom derived readings) | M | [sw] | `dmm/src/engine.rs` |
| Pass/fail limit testing (hi/lo bounds, beep and screen colour on out-of-limit) | S | [sw] | `dmm/src/engine.rs`, `meter/src/screen.rs`, HAL beeper |
| Auto-hold (freeze on a stable reading, release on change) | S | [sw] | `dmm/src/engine.rs`, `meter/src/app.rs` |
| Audible value tracking (continuity/ohm pitch tracks the value; a tone follows any reading for nulling and peaking) | M | [sw] | HAL beeper, `meter/src/app.rs` |

### Data and connectivity

The networked-Linux differentiators. The datalogger is foundational infrastructure the web, publishing and alert features reuse.

| Feature | Effort | Tags | Lands in |
|---|---|---|---|
| Datalogger to eMMC/USB (CSV or SQLite, timestamped, selectable interval, persisted under `/data/opendm858`) | M | [sw] | new logging module or `dmm/`, `meter/src/app.rs` |
| Web dashboard (extend `ui-server.py` into live reading + trend + remote control + log download; the screen is already served to a browser and driven over the script FIFO) | L | [sw] | `meter/tools/ui-server.py`, `meter/src/script.rs`, `meter/src/net.rs` |
| SCPI finish + LXI/VXI-11 and/or USBTMC gadget (SCPI for Rigol/34401A/Fluke 45 is partly there; a socket or USBTMC makes the meter a drop-in remote for PyVISA, sigrok, LabVIEW) | L | [img] | `dmm/src/scpi.rs`, `dmmd/`, image (USBTMC gadget) |
| MQTT / Home Assistant / Prometheus publishing (a small daemon that pushes readings; HA auto-discovery or a /metrics endpoint for Grafana) | M | [sw] | new crate or `dmmd/`, `meter/src/net.rs` |
| Webhook / chat alerts on threshold (POST on out-of-bounds: battery cutoff, temp, supply sag) | S | [sw] | `dmm/src/engine.rs`, net |
| Dual-meter pairing (two units over the network for live differential or ratio) | L | [sw] | net, `dmm/` |

### Capture

| Feature | Effort | Tags | Lands in |
|---|---|---|---|
| Burst digitizer (drop OSR for speed, stream AD1 into a ring buffer with a threshold trigger; capture inrush, relay bounce, a cap charge curve, contact chatter; the cap routine already does gated capture) | L | [hw] | `hal/src/dm858/stock_hw.rs`, `dmm/`, `meter/src/screen.rs` |

### UI and UX

| Feature | Effort | Tags | Lands in |
|---|---|---|---|
| Screenshot to USB (`render/src/png.rs` already encodes PNG; a key or command dumps the screen) | S | [sw] | `render/src/png.rs`, `meter/src/app.rs`, `meter/src/script.rs` |
| Embedded scripting (Rhai or Lua on the existing script FIFO for test sequences, timed logging triggers, limit routines) | L | [sw] | `meter/src/script.rs` |
| Idle dimming / stealth, favorites / quick-access, giant-digit remote display | M | [sw] | `meter/src/app.rs`, `meter/src/screen.rs`, HAL brightness |
| TTS spoken readings (hands-free and accessibility probing) | M | [img] | image (small TTS or sampled speech), `meter/src/app.rs` |

### Calibration and diagnostics

| Feature | Effort | Tags | Lands in |
|---|---|---|---|
| Guided calibration wizard (user cal stored next to factory, using the decoded `cali_*.cal` format and `load_cal_points`) | L | [hw] | `hal/src/dm858/stock_hw.rs`, `dmm/`, `meter/src/app.rs` |
| Self-test / diagnostics screen (front-end trace, register peek via the existing `reg`/`rawcfg`, 595 state, internal temp, link status) | M | [sw] | `meter/src/app.rs`, HAL |

## Implementation series

Ordered by value against effort and by dependency. Early waves are software-only, low-risk, and reuse data already in hand; later waves need bench verification or an image change. Start at Wave 0 and 1.

### Wave 0 -- quick wins, nothing new to measure

The data is already in the code; this is surfacing it. Builds momentum with tiny diffs and no hardware risk.

- Internal-temperature display
- Warmup / settled indicator
- Duty cycle and pulse width as readings
- Screenshot to USB

### Wave 1 -- resolution and the committed timebase

The "beat the stock on the same silicon" story, mostly in `dmm`, plus the chrony timebase that is already decided.

- Aperture / NPLC control
- Live uncertainty readout
- Chopper / low-offset mode
- Disciplined timebase (chrony)
- Metrology statistics: histogram, drift, Allan deviation

### Wave 2 -- logging and bench ergonomics

The datalogger is the foundation the connectivity wave builds on; the rest are small and high-use.

- Datalogger to eMMC/USB
- Pass/fail limit testing
- Auto-hold
- Audible value tracking

### Wave 3 -- connectivity

The networked-Linux features that no stock meter at this price exposes. Depend on the reading and logging plumbing from Waves 1 and 2.

- Web dashboard
- SCPI finish + LXI/VXI-11 and/or USBTMC
- MQTT / Home Assistant / Prometheus publishing
- Webhook / chat alerts
- Dual-meter pairing

### Wave 4 -- input path and deeper metrology

Higher risk: each needs a bench probe before the code is worth writing (see open hardware questions).

- Selectable DCV input impedance
- AC+DC total RMS and crest factor
- Offset-compensated 4WR ohms
- Totalizer / event counter and selectable gate time
- Burst digitizer

### Wave 5 -- scripting, UX and calibration polish

- Embedded scripting
- Math channels and expression evaluator
- Idle dimming / stealth, favorites, giant-digit display
- TTS spoken readings
- Guided calibration wizard
- Self-test / diagnostics screen

### Master table

| Wave | Feature | Effort | Tags | Depends on |
|---|---|---|---|---|
| 0 | Internal-temperature display | S | [sw] | -- |
| 0 | Warmup / settled indicator | S | [sw] | internal-temp display |
| 0 | Duty cycle / pulse width | S | [sw] | -- |
| 0 | Screenshot to USB | S | [sw] | -- |
| 1 | Aperture / NPLC control | M | [sw] | -- |
| 1 | Live uncertainty readout | S | [sw] | aperture control |
| 1 | Chopper / low-offset mode | S | [sw] | -- |
| 1 | Disciplined timebase (chrony) | M | [img] | warmup indicator |
| 1 | Metrology statistics | M | [sw] | -- |
| 2 | Datalogger | M | [sw] | -- |
| 2 | Pass/fail limit testing | S | [sw] | HAL beeper |
| 2 | Auto-hold | S | [sw] | -- |
| 2 | Audible value tracking | M | [sw] | HAL beeper |
| 3 | Web dashboard | L | [sw] | datalogger, script FIFO |
| 3 | SCPI finish + LXI/USBTMC | L | [img] | -- |
| 3 | MQTT / HA / Prometheus | M | [sw] | datalogger |
| 3 | Webhook / chat alerts | S | [sw] | pass/fail limits |
| 3 | Dual-meter pairing | L | [sw] | SCPI or a reading socket |
| 4 | DCV input impedance | M | [hw] | impedance bit probe |
| 4 | AC+DC RMS / crest factor | M | [hw] | peak-path probe |
| 4 | Offset-compensated 4WR | M | [hw] | source-reversal probe |
| 4 | Totalizer / gate time | M | [hw] | gate-hold probe |
| 4 | Burst digitizer | L | [hw] | OSR/cadence probe |
| 5 | Embedded scripting | L | [sw] | script FIFO |
| 5 | Math channels | M | [sw] | -- |
| 5 | UX (dimming/favorites/giant digit) | M | [sw] | -- |
| 5 | TTS spoken readings | M | [img] | -- |
| 5 | Calibration wizard | L | [hw] | reference sources |
| 5 | Self-test / diagnostics | M | [sw] | -- |

## Open hardware questions

These gate the [hw] features and want a FEL/RAM-boot bench session before code (the same verification path the measured functions went through):

- DCV input-impedance relay and register bit (gates input-impedance select).
- Ohms source reversal or gating (gates offset-compensated ohms).
- Counter gate-hold behaviour with an open-ended window (gates the totalizer).
- Peak or envelope availability in the AC path (gates crest factor).
- Minimum OSR, fastest AD1 sample cadence, and the data-word scaling (gates the burst digitizer; the HY3131 data-word format is still partly open per `docs/dm858-hy3131.md`).

## Cross-cutting notes

- New settings follow the existing key=value persistence under `/data/opendm858/`; `meter/src/net.rs` (`save_lines`/`apply_kv`) and `dmm/src/settings.rs` are the templates.
- The automation seam is the headless modes (`--repl`, `--script`, `--shot`) and the `/tmp/opendm858-cmd` FIFO (`meter/src/script.rs`). Give every new feature a script verb so the web UI and the tests reach it the same way.
- New binaries (chrony, a TTS engine, the USBTMC gadget) are packed by `kernel/sunxi/initramfs.sh`; BusyBox applets there are a symlink list over one binary.
- The beeper, display brightness and the 595 relays are already in the HAL, so the audible, dimming and range features do not need new drivers.

## Legend

- Effort: S is hours to a day, M is a few days, L is a week or more or multi-part.
- Tags: [sw] software only; [img] needs an image or userland change; [hw] needs bench hardware verification first.
