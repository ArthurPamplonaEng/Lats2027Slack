# How Far from Failure Is a Zero Slack Reading? Predicting and Guard-Banding the Offset of an FPGA Aging Sensor

Paper, raw data, hardware and analysis of the work submitted to **IEEE LATS 2027** (Latin American
Test Symposium, Lima, 13–16 April 2027).

Arthur Pamplona, Danilo Alencar, Alisson Barros, Lucas Nogueira, Jarbas Silveira (Universidade
Federal do Ceará, UFC) and Fabian Vargas (IHP – Leibniz Institute for High Performance
Microelectronics).

The paper is [`paper/main.pdf`](paper/main.pdf).

## The work in one paragraph

The phase-swept slack sensor of SBCCI 2025 is placed side by side with a functional error checker
on 23 taps of a ripple chain on an Artix UltraScale+ FPGA (xcau15p, 16 nm), and the core voltage is
lowered until the taps fail. On 81 failing taps in four placements, at clock periods of 10 to 18 ns,
the zero reading and the first error are −462 to +404 ps of slack apart (negative: the error comes
first). This offset is the sensor's own sampling skew. Without the analysis-only margins charged to
the sensor's cross-clock path, static timing predicts it to 77 ps rms, against 175 ps for a
constant. The prediction holds out of sample: 70 ps on two placements whose prediction was
committed before they were measured. A static phase on the system clock turns the offset into a
designed guard band without moving the failure voltage. On a 28 nm Artix-7 (Nexys 4 DDR), a
214.6 h burn-in at 1.4 V and 125 °C amounts to a 14.3 mV shift of the slack-voltage curve.

## Layout

| Folder | Contents |
|---|---|
| `paper/` | `main.tex` (IEEEtran conference), `refs.bib`, `figures/` and `generated/`. `generated/` holds `values.tex` (every number in the text), `tab_taps.tex` (Table I) and `tab_sta.tex` (Table II), all written by the analysis. |
| `analysis/` | `run_all.py` writes `paper/generated/`, the figures and `results.json` from `data/`. 16 nm failure validation: `tap_analysis.py`, `tap_offsets.py`, `tap_values.py` and `fig_tap.py`. 28 nm burn-in: `run1.py` and `fig_run1.py`. 16 nm stress bound: `au15p_corners.py`. |
| `data/` | Raw data, never edited, with `SHA256SUMS` (see below). |
| `hw/au15p_tap/` | The 16 nm test structure: `rtl/`, `constr/`, `sim/` (`run_sim.sh` prints `TB RESULT: PASS`) and `scripts/`. The scripts are `build.sh` (implementation and per-tap STA), `make_guard.tcl` (static-phase guard variants), `make_period.tcl` (clock-period variants of a routed design) and the per-tap STA reports `report_taps*.tcl`. Vivado outputs go to `hw/au15p_tap/build/`, which is not versioned. |
| `bench/` | Bench software: `tapbench.py` (programs the FPGA SRAM, reads the 1 s windows, runs the VCCINT shmoo), `stm32_link.py` (core voltage through the STM32 and PMIC) and `vivado_server.tcl` (JTAG, VIO and SYSMON). `bench_log_2026-11-23.md` is the log of the second bench session. |

## Data and provenance

| Folder | What it is | Used in |
|---|---|---|
| `data/au15p_tap/` | 25 VCCINT shmoos of the tapped chain on board 2 (0.949 → 0.725 V and back, 6–11 min each). Each `tap_*.csv` has a `.json` with the bitstream path, its MD5 and the run parameters. **20 Nov 2026** (8 shmoos): `shmoo1–3` (placement A), `shmooB1–2` (B), `shmooAguard` and `shmooBguard` (A′ and B′, +250 ps guard), `shmooBguard125` (B″, +125 ps). **23 Nov 2026** (17 shmoos, see the bench log): `shmooA12`…`A18` and `shmooB12`…`B18` (A and B at 12–18 ns), `shmooC1–2` and `shmooD1–2` (C and D at 10 ns), `shmooC14`, `C18`, `D14`, `D18`, and `shmooArep` (A repeated, used only for repeatability). `vivado_transcript.log` is the JTAG session log. | Sections V-A to V-C, Figs. 2–3, Tables I–II |
| `data/au15p_tap/build_frozen/` | The 19 measured builds, each with `tap_top.bit`, `tap_top.ltx` and its per-tap STA (`taps_sta_detail.csv`, plus `taps_sta.csv` for the 10 ns builds). They are `impl` (A), `impl_b`, `impl_c` and `impl_d` (placements A–D), the guards `impl_aguard`, `impl_bguard` and `impl_bguard125`, and the period variants `impl_a12`…`impl_d18`. `MD5SUMS` holds the bitstream checksums. The analysis reads the STA from here. | STA model (Section V-B) |
| `data/nexys4_run1/` | Run 1 on the Nexys 4 DDR (28 nm). `Tentative_1_*.csv` is the 214.6 h burn-in log (1 Hz), and `Corners_20260602_*.csv` is the post-burn-in voltage sweep. `corners_from_screenshots.csv` transcribes the pre-burn-in, post-burn-in and cold corners from the application screenshots, some of which are in `corners_screenshots/`. | Section V-D, Fig. 4 |
| `data/au15p/` | The earlier 16 nm stress run on boards 1 and 2 (RV02A, design `au15p_hub_B`). `corners/` holds the corners before and after the run, `run_37h/` the 37.4 h run at 0.85 V in an oven at 85 °C, and `bitstream_info/` the timing and utilization reports of the design. | Section V-E |

Raw files are kept exactly as recorded, byte for byte (`.gitattributes` disables line-ending
conversion under `data/`). Some of them are in Portuguese: log headers, column names such as
`placa` (board) and `ponto` (point), and bench notes. To check the data:

```bash
cd data && sha256sum -c SHA256SUMS && (cd au15p_tap/build_frozen && md5sum -c MD5SUMS)
```

## Reproducing

```bash
# environment (once)
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt

# numbers, tables and figures, then the PDF
.venv/bin/python analysis/run_all.py
cd paper && pdflatex main && bibtex main && pdflatex main && pdflatex main && cd ..

# a zip of the paper for Overleaf (compile main.tex with pdfLaTeX)
(cd paper && zip -qr ../overleaf.zip main.tex refs.bib figures generated)
```

If the TeX installation lacks IEEEtran (e.g. the Debian/Ubuntu TeX Live without
`texlive-publishers`), put `IEEEtran.cls` and `IEEEtran.bst` from CTAN on `TEXINPUTS` and
`BSTINPUTS`.

Hardware (Vivado 2025.2, xcau15p-ffvb676-1-i):

```bash
hw/au15p_tap/sim/run_sim.sh                       # ~1 min, TB RESULT: PASS
hw/au15p_tap/scripts/build.sh                     # placement A: build/impl/tap_top.bit and STA
TAP_PBLOCK=SLICE_X34Y5:SLICE_X49Y54 hw/au15p_tap/scripts/build.sh hw/au15p_tap/build/impl_c
vivado -mode batch -source hw/au15p_tap/scripts/make_guard.tcl \
  -tclargs <routed.dcp> <out_dir> <system-clock phase in degrees>
vivado -mode batch -source hw/au15p_tap/scripts/make_period.tcl \
  -tclargs <routed.dcp> <out_dir> <MMCM divide = period in ns>
```

Bench (board 2 on the JTAG, STM32 on a serial port). Only the FPGA SRAM is written, never the
flash, and the core voltage is kept between 0.70 and 0.92 V and returned to 0.85 V at the end.
`TAP_BUILD` selects the build, for example one of the frozen ones:

```bash
export TAP_BUILD=$PWD/data/au15p_tap/build_frozen/impl
python3 -I bench/tapbench.py program
python3 -I bench/tapbench.py shmoo --from 0.92 --to 0.70 --back --windows 6 --tag shmoo
```

## Rules of the project

- Raw data are never edited. New data come with a `.json` of metadata and enter `SHA256SUMS`.
- Every number in the paper comes from `paper/generated/values.tex`. To change a number, change
  the script and rerun `analysis/run_all.py` instead of editing the `.tex` by hand. The analysis is
  deterministic: two runs write identical files.
