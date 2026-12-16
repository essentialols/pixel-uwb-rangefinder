# pixel-uwb-rangefinder

Low-level tools for using the Qorvo DW3000 Ultra-Wideband transceiver on a rooted Pixel 7 Pro as a precision radio rangefinder.

**Goal: extract raw Channel Impulse Response (CIR) data and achieve sub-centimeter ranging precision from a phone's UWB chip.**

The Pixel 7 Pro's UWB module is a Qorvo (formerly Decawave) DW3000, used by Android for digital car keys, Nearby Share, and spatial awareness. These tools talk to the kernel driver via reverse-engineered netlink and debugfs interfaces, and try to extract raw radio-domain measurements that Android never exposes.

**No app, no UI.** Kernel interfaces + raw RF impulse data. Ranging sessions are still started through the Android UWB shell (`cmd uwb`), which goes through the stock UWB service and the Qorvo HAL; the capture scripts stop and restart the HAL around kernel module swaps.

## Status

Research log of five sessions on one device (LineageOS, GKI kernel 6.1.145, Magisk root), all on 2026-05-19 and 2026-05-20. The most recent commit is dated 2026-05-20. The goal has not been reached: there is no ranging measurement and no CIR with a real signal in it.

What the repo records as working:

- FiRa ranging sessions at 5 Hz started with `cmd uwb start-fira-ranging-session`, with UCI diagnostic notifications visible in logcat. Without a responder device the RSSI is 0 and the CIR arrays are empty.
- A 4-byte patch to the kernel in `boot_a` (`gki_is_module_unprotected_symbol` forced to return true) that lets the vendor `dw3000.ko` be removed and a binary-patched copy be loaded with `rmmod`/`insmod`.
- Cross-compiling the whole UWB module chain from AOSP source ([BUILD.md](BUILD.md)). The source-built `dw3000.ko` could not be used on the device: it is rejected for CRC/vermagic mismatch or crashes on probe, because the kernel source used (6.1.167) does not match the running kernel (6.1.145).
- Extraction of the vendor calibration data (antenna delays, PDoA tables) with `tools/parse_calibration.py`.

What the repo records about CIR:

- Before the kernel patch (experiments E021 and E022, and the streaming work right after them): a binary-patched vendor `dw3000.ko` read the CIR on every preamble timeout (RXPTO). Frames with non-zero I/Q were streamed and analysed as receiver thermal noise. `data/cir_captures/stream_15frames_v3.bin` (15 frames, non-zero I/Q) and the `baseline_*.csv` files come from this state.
- After the kernel patch (the work FRONTIER.md records as sessions 4 and 5): the patched modules produced frames with valid headers but all-zero I/Q (`data/cir_captures/session4_patched/`, `capture_256bins_clean.bin`). The later patch versions v5b to v10b (`tools/patch_vendor_module*.py`) crashed the device, hung, or returned no data. The last commit concludes that the DW3000 clears its accumulator before the RXPTO handler can read it, and that CIR with content needs a successfully received frame, which needs a second UWB device.
- Monostatic radar (the phone listening for its own reflections) is ruled out in E023: indoor reflections arrive during the TX-to-RX turnaround.

[FRONTIER.md](FRONTIER.md) and [NEXT_SESSION.md](NEXT_SESSION.md) hold the latest state. The Results table below was written before the kernel-patch sessions and has been annotated where they changed the picture.

## Results

| Metric              | Stock  | This project                                                                                                    |
| ------------------- | ------ | --------------------------------------------------------------------------------------------------------------- |
| Raw CIR access      | No     | **Noise only, E021-E022** (16.7fps streaming via 5-patch binary dw3000.ko); zero I/Q in sessions 4-5, see Status |
| CIR bins per frame  | 0      | **64** in E022; the 256-bin frames of session 4 were all zero (cir_config accepts larger counts)                |
| Noise floor         | N/A    | **Characterized** from the E022 data (Rayleigh, sigma=0.264, white)                                             |
| Multipath profiling | No     | Code written (CIRProcessor with leading-edge detection), never run on a real signal                             |
| Ranging precision   | ~10 cm | Pending (needs second UWB device for signal)                                                                    |
| Angle of Arrival    | No     | PDoA extraction ready, needs signal                                                                             |
| Experiments         | 0      | **26** logged in EXPERIMENTS.yaml (E001-E026, sessions 1-4); session 5 is in FRONTIER.md                        |

## Background: why UWB is the RF analog of ToF laser

| Property           | VL53L1 (laser ToF)                                  | DW3000 (UWB radio)                          |
| ------------------ | --------------------------------------------------- | ------------------------------------------- |
| Medium             | 940nm VCSEL photons                                 | 6.5/8 GHz RF pulses                         |
| Raw data           | 24-bin photon histogram                             | ~1000-sample CIR (Channel Impulse Response) |
| Time resolution    | ~250 ps/bin                                         | ~1 ns (500 MHz bandwidth)                   |
| Range              | 0--5 m                                              | 0--50+ m                                    |
| Multipath          | Histogram tail analysis                             | CIR multipath peaks                         |
| Precision (stock)  | 11 mm                                               | ~100 mm                                     |
| Precision (target) | 2.3 um (achieved)                                   | < 10 mm                                     |
| Key insight        | Histogram bins encode distance + surface properties | CIR encodes distance + environment geometry |

The CIR is literally the radio equivalent of the ToF photon histogram: a time-domain profile showing when reflected energy arrives. Each peak in the CIR corresponds to a propagation path. The first path = direct line-of-sight distance. Later peaks = reflections off walls, furniture, people.

## Hardware

| Component       | Detail                                                         |
| --------------- | -------------------------------------------------------------- |
| UWB chip        | Qorvo DW3000                                                   |
| Protocol        | IEEE 802.15.4z (HRP UWB)                                       |
| Frequency       | Channel 5 (6489.6 MHz) and Channel 9 (7987.2 MHz)              |
| Bandwidth       | 499.2 MHz                                                      |
| Kernel driver   | `dw3000.ko` (SPI, open-source in AOSP)                         |
| MAC layer       | `mcps802154.ko` (IEEE 802.15.4 MAC)                            |
| FiRa stack      | `mcps802154_region_fira.ko` (FiRa Consortium ranging protocol) |
| PCTT stack      | `mcps802154_region_pctt.ko` (PHY Compliance Test Tool)         |
| AOC integration | `aoc_uwb_platform_drv.ko`, `aoc_uwb_service_dev.ko`            |

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for full system design, data flow, and file organization.

## Requirements

- A Pixel 7 Pro with unlocked bootloader and root (the notes use LineageOS with Magisk, kernel `6.1.145-android14-11`). Kernel and module offsets in the patch scripts are specific to that build.
- `adb` on the host. Several scripts instead reach the phone through a build host with the SSH alias for the build host (`ssh <build-host> "adb shell ..."`); see Known gaps.
- An aarch64 cross-compiler for the C tools: `aarch64-linux-gnu-gcc`, or `aarch64-unknown-linux-musl-gcc` as the Makefile fallback.
- Python 3 with `numpy` for the analysis tools. `scipy` and `matplotlib` are optional (`tools/cir_noise_characterize.py`, `tools/analyze_cir.py --plot`). There is no requirements file.
- The `lz4` command-line tool for `pack_boot.py`.

## Build and deploy

```bash
make            # builds uwb_probe uwb_cir_read uwb_diag uwb_regdump uwb_testmode uwb_spi_raw uwb_pctt_rx uwb_nl_probe (static aarch64) in the repo root
make deploy     # adb push of those binaries and uwb_recon.sh to /data/local/tmp
make clean

./deploy.sh     # adb push of the pre-built binaries in build/ and the on-device scripts in tools/
```

The Makefile does not build `tools/cir_stream.c`, `tools/cir_reader.c`, `tools/pctt_inject.c`, `uwb_raw_rx.c` or `uwb_rx_start.c`. Pre-built static aarch64 binaries of nine tools, including `cir_stream`, `cir_reader` and `pctt_inject`, are committed in `build/`. Kernel modules are not in the repo (`*.ko` is ignored); they are built per [BUILD.md](BUILD.md) or produced from the vendor module with `tools/patch_vendor_module*.py`.

There are no automated tests and no CI.

## Quickstart

```bash
# Prerequisites: rooted Pixel 7 Pro (Magisk), patched dw3000.ko, cross-compiled cir_stream

# 1. Push tools to device
adb root
adb push build/cir_stream tools/uwb_autonomous.sh tools/dw3000_regwrite.sh /data/local/tmp/
adb shell chmod +x /data/local/tmp/uwb_autonomous.sh /data/local/tmp/cir_stream

# 2. Run autonomous capture (500 frames, 200ms interval, 256 CIR bins)
adb shell nohup /data/local/tmp/uwb_autonomous.sh 500 200 0 256 &

# 3. Disconnect ADB, screen off, walk away. Check status later:
adb shell cat /data/local/tmp/uwb_capture/status.txt

# 4. Pull and analyze
adb pull /data/local/tmp/uwb_capture/ data/cir_captures/latest/
./tools/analyze_capture.sh data/cir_captures/latest/
```

`uwb_autonomous.sh` loads `/data/local/tmp/dw3000_patched.ko` if that file is on the device and falls back to the vendor module otherwise. With the vendor module, or with the patched modules built after the kernel patch, this pipeline does not return CIR samples with content (see Status). It sets SELinux to permissive, stops the UWB HAL and swaps kernel modules; FRONTIER.md records hard lockups from some module and `cir_config` combinations.

See [NEXT_SESSION.md](NEXT_SESSION.md) for detailed setup and [ARCHITECTURE.md](ARCHITECTURE.md) for system design.

## Kernel driver source

The DW3000 driver and full MAC/FiRa stack are open-source in AOSP:

- **Driver:** [kernel/google-modules/uwb/qorvo/dw3000](https://android.googlesource.com/kernel/google-modules/uwb/qorvo/dw3000/)
- **Branch:** `android-gs-pantah-5.10-android14-qpr3`
- **Structure:**
  - `kernel/drivers/` -- DW3000 SPI driver, register access, CIR readback
  - `mac/` -- Full IEEE 802.15.4z MAC with FiRa ranging, scheduling, crypto
  - `mac/fira_access.c` -- FiRa ranging session control
  - `mac/fira_frame.c` -- Frame construction/parsing
  - `mac/fira_sts.c` -- Scrambled Timestamp Sequence (security)

`patches/0001-dw3000-spi-adapt-for-kernel-6.1.patch` adapts `dw3000_spi.c` from that branch to the 6.1 kernel API; BUILD.md describes how it is applied.

## Reverse engineering strategy

This is the plan written before the first session. Sessions 1 to 5 have since been run; what actually happened is in Status above, [EXPERIMENTS.yaml](EXPERIMENTS.yaml) and [FRONTIER.md](FRONTIER.md). Everything that needs a received signal (steps 8 to 10 and most of 12 to 18) is still open.

Based on the methodology proven in [pixel-tof-rangefinder](../pixel-tof-rangefinder) (220+ experiments, 9 sessions):

### Session 1: Reconnaissance

1. **Enumerate device nodes:** Find `/dev/` entries, sysfs interfaces, netlink families for the UWB subsystem
2. **Map ioctl/netlink surface:** What commands does the driver accept? Which are compiled out on the Pixel build?
3. **Identify power-on sequence:** How does Android initialize the DW3000? SPI bus, GPIO reset, firmware loading
4. **Check AOC involvement:** The AOC has `aoc_uwb_platform_drv.ko` -- is UWB routed through the sensor hub or directly via SPI?
5. **Read kernel source:** The DW3000 driver is open-source. Map the register access functions, CIR readback paths, diagnostic registers
6. **Probe without Android:** Can we talk to the DW3000 directly without the Android UWB service running?

### Session 2: First ranging measurement

7. **Build a probe tool:** Minimal C program that opens the netlink/SPI interface and triggers a single ranging exchange
8. **Two-device ranging:** UWB needs a responder. Options: second phone, UWB dev kit, or self-ranging via loopback/reflection
9. **Extract CIR:** Read the DW3000's CIR accumulator registers after a successful ranging exchange
10. **Baseline measurement:** Stock precision at known distances (1m, 2m, 5m, 10m)

### Session 3: Raw data and signal processing

11. **CIR analysis:** Implement leading-edge detection, peak extraction, multipath identification
12. **Clock drift compensation:** DW3000 uses crystal oscillator -- characterize and compensate
13. **Noise floor characterization:** Allan deviation analysis on ranging data (same method as ToF)
14. **First path power estimation:** Use CIR shape to estimate NLOS (non-line-of-sight) conditions

### Session 4+: Advanced applications

15. **Through-wall detection:** CIR multipath analysis to detect objects behind walls
16. **Material characterization:** Different materials produce different CIR signatures (like ToF surface fingerprints)
17. **Angle of Arrival:** If the DW3000 supports PDoA (Phase Difference of Arrival), extract angular measurements
18. **Indoor positioning:** Combine multiple ranging measurements for 2D/3D positioning

## Key technical questions to answer

1. **Is CIR data accessible on this firmware?** The DW3000 has CIR accumulator registers, but Google may have disabled readback.
2. **Can we range without Android UWB service?** Or is the SPI bus locked by the HAL?
3. **Does the AOC mediate UWB access?** The `aoc_uwb_*` modules suggest the AOC may be in the path.
4. **What's the register map?** The DW3000 User Manual (publicly available from Qorvo) documents the full register set, including CIR memory at offset 0x15:00.
5. **STS (Scrambled Timestamp Sequence) -- can we bypass it?** FiRa ranging uses STS for security. For self-ranging experiments, we need to either configure matching STS keys or use non-STS modes.

Answers recorded so far:

1. The driver exposes `cir_data` and `cir_config` in debugfs, but it reads the accumulator only after a successfully received frame. Without a responder there is nothing to read; see Status.
2. Not achieved. Taking the scheduler over netlink returns EBUSY while the vendor HAL runs (E009), and with the HAL stopped the chip stays powered down after the scheduler is replaced (E018). All ranging in the repo is started through `cmd uwb` (E012).
3. No. SESSION1_DECISIONS.md records that the AOC only controls the reset GPIO and is not in the data path.
4. The tools address registers through the debugfs register files (`0x0` DEV_ID, `0x150000` accumulator memory, and others listed in `tools/dw3000_explore_regs.sh`).
5. Not addressed yet.

## Documents in this repo

| File                                                       | What it holds                                                                 | Currency                                    |
| ---------------------------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------- |
| [FRONTIER.md](FRONTIER.md), [NEXT_SESSION.md](NEXT_SESSION.md) | Latest findings, blockers, module swap and recovery commands                  | Current (session 5)                         |
| [EXPERIMENTS.yaml](EXPERIMENTS.yaml)                       | Experiment log E001-E026                                                      | Sessions 1-4; some early entries still say "pending" |
| [ARCHITECTURE.md](ARCHITECTURE.md), [CIR_CAPTURE_STATUS.md](CIR_CAPTURE_STATUS.md) | System diagram, CIR data format, file list                                    | Session 3-4 state                           |
| [BUILD.md](BUILD.md)                                       | Cross-compiling the kernel modules from AOSP source                           | Build steps valid; its deploy step failed in practice (dm-verity) |
| [HANDOVER.md](HANDOVER.md), [SESSION1_DECISIONS.md](SESSION1_DECISIONS.md), [RELAY_ANALYSIS.md](RELAY_ANALYSIS.md), [RECOVERY.md](RECOVERY.md), [REQUIREMENTS.md](REQUIREMENTS.md) | Session 1 notes: constraints, decisions, module-signing analysis, boot recovery | Historical                                  |

## Known gaps

- Several scripts are tied to one setup: `deploy_modules.sh`, `flash_and_test.sh`, `tools/build_testmode.sh`, `tools/setup_patched_module.sh`, `tools/uwb_diag_capture.sh` and `tools/uwb_session.sh` call `ssh <build-host>` and use paths under `/tmp` on that host.
- `tools/uwb_hotswap_capture.sh` looks for `modules/dw3000_patched.ko` and for `cir_stream` and `cir_reader` in the current directory; none of these exist in the repo (the binaries are in `build/`).
- Several analysis tools default to or document `data/cir_captures/baseline_50ms_64bins_mags.csv` and `baseline_50ms_64bins.csv`, which are not committed.
- The patch scripts default to `/tmp/dw3000_vendor.ko` as input. Their offsets belong to one specific vendor module build; they compare the instruction words they replace against expected values and stop on a mismatch.
- `flash_and_test.sh`, `deploy_modules.sh` and the recovery commands write to the phone's boot and module partitions. RECOVERY.md documents a boot failure from flashing an unverified image. `boot_a_original_backup.img` in the repo root is the 64 MB backup of the original `boot_a` partition that the recovery commands refer to.
- No license file.

## References

- [Qorvo DW3000 product page](https://www.qorvo.com/products/p/DW3000) -- datasheet, user manual
- [IEEE 802.15.4z-2020](https://standards.ieee.org/standard/802_15_4z-2020.html) -- HRP UWB PHY amendment
- [FiRa Consortium](https://www.firaconsortium.org/) -- UWB ranging interoperability specs
- [AOSP DW3000 kernel driver](https://android.googlesource.com/kernel/google-modules/uwb/qorvo/dw3000/) -- full source
- [pixel-tof-rangefinder](../pixel-tof-rangefinder) -- sister project, methodology reference
