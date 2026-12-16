# AGENTS.md

## What this is

A research log and tool collection for reverse engineering the Qorvo DW3000 UWB transceiver in one rooted Pixel 7 Pro (LineageOS, GKI kernel 6.1.145), with the aim of reading raw Channel Impulse Response (CIR) data and using it for precise ranging. It holds small C tools that run on the phone, shell scripts that drive captures, Python scripts that binary-patch the vendor `dw3000.ko` and analyse captures, and a set of Markdown notes written session by session.

It is not a library or an app. Nothing here can be exercised without that phone; from a normal checkout you can only read, cross-compile, and run the offline Python analysis on the committed sample data.

## State of the work

- Five sessions, all commits dated 2026-05-19 and 2026-05-20. One branch, `main`.
- The goal is not reached. The last commit concludes that CIR with content cannot be read on preamble timeout (RXPTO) and that a second UWB device acting as responder is needed. Binary patching of the vendor module is described as exhausted.
- Read `FRONTIER.md` and `NEXT_SESSION.md` first; they are the latest state. `README.md` has a Status section that summarises them.

## Commands

All of these are declared in the repo. None can be verified without the cross-compiler or the device.

| Purpose | Command | Notes |
| --- | --- | --- |
| Build C tools | `make` | Static aarch64 binaries in the repo root: `uwb_probe uwb_cir_read uwb_diag uwb_regdump uwb_testmode uwb_spi_raw uwb_pctt_rx uwb_nl_probe`. Uses `aarch64-linux-gnu-gcc`, else `aarch64-unknown-linux-musl-gcc`. |
| Push Makefile targets | `make deploy` | `adb push` to `/data/local/tmp`, plus `uwb_recon.sh`. Touches the device. |
| Clean | `make clean` | Removes the Makefile targets only. |
| Push pre-built tools | `./deploy.sh` | Pushes everything in `build/` and seven scripts from `tools/`. Touches the device. |
| Build one tool by hand | `aarch64-linux-gnu-gcc -static -o pctt_inject tools/pctt_inject.c` | From the header of `tools/pctt_inject.c`. `tools/cir_stream.c`, `tools/cir_reader.c`, `uwb_raw_rx.c` and `uwb_rx_start.c` have no Makefile target either. |
| Patch the vendor module | `python3 tools/patch_vendor_module_v10b.py <vendor.ko> <out.ko>` | Same call shape for every `patch_vendor_module*.py`. Defaults are `/tmp/dw3000_vendor.ko` and `/tmp/dw3000_cir_<version>.ko`. |
| Decode a capture | `python3 tools/cir_stream_decode.py <capture.bin> --csv <stats.csv> --magnitudes <mags.csv>` | Standard library only. |
| Full analysis of a pulled capture | `./tools/analyze_capture.sh <capture_dir> [--baseline <mags.csv>]` | Run from the repo root; it calls `python3 tools/...` by relative path and needs `<capture_dir>/capture.bin`. |
| Repack a boot image | `python3 pack_boot.py --kernel <Image> --orig <boot.img> --output <out.img>` | Needs the `lz4` CLI. |

There is no test suite, no linter configuration, no CI, no package manifest and no requirements file. Python tools use the standard library plus `numpy`; `scipy` (in `tools/cir_noise_characterize.py`) and `matplotlib` (in `tools/analyze_cir.py --plot`) are optional imports.

## Layout

```
*.c (repo root)        Session 1-3 on-device probes: debugfs readers (uwb_probe, uwb_cir_read,
                       uwb_diag, uwb_regdump), netlink tools (uwb_testmode, uwb_nl_probe,
                       uwb_pctt_rx, uwb_rx_start), raw SPI and raw socket attempts
                       (uwb_spi_raw, uwb_raw_rx)
Makefile               Cross-build and adb deploy of eight of the root C tools
*.sh (repo root)       deploy.sh, deploy_modules.sh, flash_and_test.sh, run_session1.sh (host side);
                       uwb_recon.sh, uwb_tx_test.sh (on device)
pack_boot.py           Rebuilds a boot v4 image around a new kernel, keeping the AVB blocks
patches/               One patch adapting AOSP dw3000_spi.c to the 6.1 kernel API (see BUILD.md)
tools/*.c              On-device CIR capture (cir_stream, cir_reader) and netlink testmode/PCTT (pctt_inject)
tools/*.sh             On-device scripts start with #!/system/bin/sh (uwb_autonomous, uwb_testmode_capture,
                       uwb_energy_sense, reflector_experiment, dw3000_*); host scripts start with #!/bin/bash
tools/patch_vendor_module*.py   Binary patches for the vendor dw3000.ko, versions v5b (no suffix) to v10b
tools/cir_*.py, analyze_*.py, decode_*.py, process_baseline.py   Offline decoding and analysis
tools/cir_processing.py         CIRProcessor library (leading edge, multipath); imported by other tools
tools/calibrated_ranging.py, parse_calibration.py   Calibration tables and parser for the vendor UWB config
tools/capture_uci_diag.py, parse_diag_logcat.py, decode_range_ntf.py, decode_uci_pcap.py   UCI/logcat parsers
build/                 Nine pre-built static aarch64 binaries (committed)
data/cir_captures/     Sample captures and derived CSVs (committed)
boot_a_original_backup.img   64 MB backup of the phone's original boot_a partition (committed)
EXPERIMENTS.yaml       Experiment log, E001-E026
*.md                   Session notes; see "Which notes are current"
```

CIR frame format, used by every decoder: 48-byte header (`count` u32, `filter` u32, `ts` u64, `utime` u64, `fp_power1..3` u32, `offset` s32, `fp_index` u16, `pdoa` u16, `acc` u16, `type` u8, `dummy` u8) followed by 6-byte records (3-byte real, 3-byte imaginary, signed little-endian 6.18 fixed point). `cir_stream` prefixes each frame with a 4-byte little-endian length.

## Conventions the repo follows

- One experiment, one file. Each C tool is a single self-contained source file whose header comment names the session and experiment id and gives usage, build, deploy and run lines. Keep that header accurate when changing a tool.
- Experiments are numbered `EXXX` and logged in `EXPERIMENTS.yaml` with the schema at the top of that file (`id`, `script`, `date`, `name`, `purpose`, `result`, `verdict`, optional `notes`). Verdicts are `success`, `dead_end`, `partial` or `pending`.
- Patch scripts are never edited to change behaviour. A new attempt is a new file (`patch_vendor_module_v<N>.py`) whose docstring says what the previous version got wrong. Each patch is a tuple of file offset, expected instruction word, replacement word and description.
- C tools are built `-static -Wall -Wextra -O2` for aarch64 and run from `/data/local/tmp` on the phone.
- Dead ends and corrections are written down, not deleted. Later notes correct earlier ones in place with headings such as "CORRECTION".
- Commit subjects are one line stating the finding, often prefixed with the session or experiment id ("session 5c: ...", "E026: ...").

## Committed artifacts: do not hand-edit

- `build/*`: binaries. They were committed after the last change to their sources, but nothing in the repo proves they were built from the current sources.
- `data/cir_captures/*.bin`, `*.csv`, `session4_patched/`: measurement data and tool output. `capture_256bins.bin` is not a clean length-prefixed stream; use `capture_256bins_clean.bin`.
- `boot_a_original_backup.img`: partition backup. Do not modify, regenerate or flash it.

`.gitignore` ignores, among other things, `*.o`, `*.csv`, `*.json`, `*.jsonl`, `*.txt`, `*.ko`, `*.pcapng`, the tool binary names, everything in `tools/` except `.py`, `.sh`, `.c`, `.h`, and `boot_a_original_backup.img`. The tracked files that match those patterns (`build/` binaries, the data CSVs, the boot image) were added deliberately; new files of those kinds will not be staged by a plain `git add`.

## Device-derived files

This repository is public.

- Some of the session notes carry a device identifier and a local checkout path. Do not copy either into other files, commit messages or issues.
- `boot_a_original_backup.img` is a full boot partition image from the owner's device.
- Do not commit kernel modules (`*.ko`), further partition images, logcat dumps or pcap files. Logcat and UCI captures from the phone can contain unrelated system output.
- No credentials were found in the tracked text files. Keep it that way: the scripts need none.

Do not rewrite history or delete these files without the owner.

## Gotchas found by reading the code

- `make` writes binaries to the repo root, but `deploy.sh` pushes `build/*`. A rebuilt tool is not what `deploy.sh` deploys unless you copy it into `build/`.
- `build/` has no `uwb_spi_raw` or `uwb_nl_probe`; the Makefile has no target for `cir_stream`, `cir_reader`, `pctt_inject`, `uwb_raw_rx` or `uwb_rx_start`.
- Two ways of reaching the phone are mixed. `deploy.sh`, `run_session1.sh`, `make deploy`, `tools/uwb_hotswap_capture.sh` and the `adb` lines in the script headers assume `adb` on the local machine. `deploy_modules.sh`, `flash_and_test.sh`, `tools/setup_patched_module.sh`, `tools/uwb_diag_capture.sh` and `tools/uwb_session.sh` go through `ssh <build-host>` (a build host with the phone attached), and `tools/build_testmode.sh` uses both local `adb` and `ssh <build-host>`. The the build host scripts use paths under `/tmp` on that host, such as `/tmp/android14-kernel`, `/tmp/dw3000-src` and `/tmp/v1_artifacts`.
- `flash_and_test.sh` calls `/data/local/tmp/load_module` on the phone; no source for that helper is in the repo.
- `tools/uwb_hotswap_capture.sh` looks for `modules/dw3000_patched.ko` and for `cir_stream`/`cir_reader` in the current directory. The repo has no `modules/` directory and the binaries are in `build/`.
- `tools/uwb_autonomous.sh` loads `/data/local/tmp/dw3000_patched.ko` if present, otherwise the vendor module. `tools/setup_patched_module.sh` loads `dw3000_cir_stream_v3.ko`, and `NEXT_SESSION.md` uses `dw3000_cir_v7a.ko`. None of these module files are in the repo, and the patch scripts write other names (`/tmp/dw3000_cir_<version>.ko`).
- debugfs paths are inconsistent: `cir_stream.c`, `cir_reader.c` and several host scripts use `/sys/kernel/debug/dw3000/cir_data`, while the register scripts and the root C tools look under `/sys/kernel/debug/dw3000/spi*/`.
- Several analysis tools default to or document `data/cir_captures/baseline_50ms_64bins_mags.csv` and `baseline_50ms_64bins.csv`. Those files are not committed; `baseline_analysis.csv` and `baseline_averaged.csv` are outputs derived from them. The defaults of `tools/process_baseline.py` point at the missing files, so pass `--magnitudes` and `--stats` explicitly.
- Every `patch_vendor_module*.py` copies the input to the output path first and then patches the copy in place. If an expected-word check fails part-way, the script exits non-zero and leaves a partially patched output file. Trampoline words written into dead code space have no expected-value check.
- All offsets in the patch scripts and notes belong to one vendor `dw3000.ko` (the v5b docstring gives its size as 644344 bytes) and one kernel image. They are meaningless for any other build.
- The mcps802154 netlink command numbers differ between tools: `uwb_pctt_rx.c` and `tools/pctt_inject.c` use the enum that `EXPERIMENTS.yaml` (E015) says was verified against the AOSP header (`TESTMODE` = 12); `uwb_nl_probe.c` still carries an older enum (`TESTMODE` = 7).
- `uwb_testmode.c` documents a `-i` option in its header comment that the option parser does not accept. `uwb_spi_raw.c` expects device id `0xDECA0302` in a comment, while the notes record `deca0314` for this chip.
- The notes disagree with each other over time. Examples: `HANDOVER.md` says module loading is blocked (later solved by the kernel patch); `ARCHITECTURE.md` and `CIR_CAPTURE_STATUS.md` say testmode is not compiled into the vendor module (E024 corrects this); `ARCHITECTURE.md` describes a working 5-patch CIR stream (the later sessions got zero I/Q); `BUILD.md` step 7 and `deploy_modules.sh` replace modules on `vendor_dlkm`, which `RELAY_ANALYSIS.md` and `FRONTIER.md` record as blocked by dm-verity. Where notes conflict, the later commit wins.
- Session numbering is not consistent between `EXPERIMENTS.yaml`, `CIR_CAPTURE_STATUS.md` and `FRONTIER.md`; refer to experiment ids or dates instead.
- `README.md` links to a sibling repository with a relative path that only resolves when both repos are checked out side by side.

## Which notes are current

| File | Use it for |
| --- | --- |
| `FRONTIER.md`, `NEXT_SESSION.md` | Latest findings, blockers, the module swap sequence, recovery command |
| `EXPERIMENTS.yaml` | E001-E026 with results; several session 1 entries still say "pending" although `HANDOVER.md` records their outcome; session 5 work is not logged here |
| `ARCHITECTURE.md`, `CIR_CAPTURE_STATUS.md` | Data format, stack diagram, calibration summary; status claims are older than `FRONTIER.md` |
| `BUILD.md` | Cross-compiling the modules from AOSP source |
| `HANDOVER.md`, `SESSION1_DECISIONS.md`, `RELAY_ANALYSIS.md`, `RECOVERY.md`, `REQUIREMENTS.md` | History and the owner's hard constraints (this phone only, no purchases, kernel-level access) |

## Do not do without the owner

- Anything that touches the phone: `make deploy`, `./deploy.sh`, `run_session1.sh`, any `adb` or `ssh <build-host>` command, any script in `tools/` that is not pure offline analysis.
- Flashing or writing partitions: `flash_and_test.sh` (writes `boot_a` with `dd`), the `fastboot flash` commands in the notes, `deploy_modules.sh` (remounts and overwrites vendor module partitions). `RECOVERY.md` documents a boot failure from flashing an unverified image.
- Loading or unloading kernel modules, setting SELinux permissive, stopping the UWB HAL. `FRONTIER.md` records hard lockups and kernel panics from several patched modules.
- Register writes and transmit test modes: `tools/dw3000_regwrite.sh` (`cw-on` enables a continuous-wave transmission), `pctt_inject --cw` and `--cont-tx`.
- Building kernels or modules on the build host, or changing anything under its `/tmp` build trees.
- Removing or rewriting the committed binaries, captures or the boot image, and any history rewrite.

Safe without the device: reading, editing docs, cross-compiling locally, and running the offline Python tools on files under `data/`.
