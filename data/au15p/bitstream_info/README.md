# `au15p_hub_B`: the design of the 16 nm stress run (Section V-E)

The 37.4 h run of `data/au15p/run_37h/` and its corners in `data/au15p/corners/` used this design
on both RV02A boards (xcau15p-ffvb676-1-i). The bitstream itself is not in this repository; the
reports next to this file (`au15p_hub_B_timing.rpt`, `au15p_hub_B_utilization.rpt`) are those of
the build that was measured.

| | |
|---|---|
| Build | Vivado 2025.2, top `fpga_hub_top`, from the `au15p-telemetria` branch of the group's IC-Aging-Environment repository (build of 5 Nov 2026) |
| MD5 of the `.bit` | `d6a64886e871487da64ddf394605231e` |
| USR_ACCESS | `0x2DB4C51F` (2026-11-05 12:20:31, the build date; the bench application uses it to recognize the design) |
| Timing | WNS +0.459 ns, WHS +0.033 ns. The worst path is FF1 → FF3 of the sensor itself; FF1, XOR1 and FF3 are fixed to `SLICE_X44Y140` and FF2 to `SLICE_X44Y139` |
| Utilization | 2.96 % of the LUTs, 2.11 % of the registers, 1 DSP |
| Monitored path | a 256-bit ripple-carry adder whose operands alternate every cycle, so that bit 255 toggles only after the carry has crossed all 256 bits |
| Sensor step | 1/(56 f_VCO) with f_VCO = 900 MHz: 19.841 ps |

The design sends one `FPGA_SENSOR` frame per second over the UART, and an `FPGA_INFO` frame with the
DNA and USR_ACCESS. The sweep runs continuously, about 8000 sweeps per second, each starting from
the same phase. Per window it keeps the count, minimum, maximum, sum and sum of squares of the
readings, plus the mean of 1024 SYSMON readings of temperature and VCCINT.

The base reading changes from one build to another, even with the sensor cells fixed, because
the routing of the adder changes. Drift is therefore compared on each board against itself, always
with this bitstream.
