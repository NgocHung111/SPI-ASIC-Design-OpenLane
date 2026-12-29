# SPI-ASIC-Design-OpenLane

SystemVerilog RTL design, self-checking verification, and RTL-to-GDSII physical implementation (**OpenLane 2 / Sky130A**) for a **1-Controller, 4-Peripheral SPI** interface.

**Course:** Thực hành Thiết kế Vi mạch (`23DTV_CLC2`) — Faculty of Electronics and Telecommunications (FETEL), VNU-HCM University of Science  
**Team 5:**
- Hồ Trọng Hải — `23207050`
- Nguyễn Ngọc Hùng — `23207060`
- Nguyễn Ngọc Dũng — `23207048`

---

## Directory Structure

```text
SPI-ASIC-Design-OpenLane/
├── src/                        # SystemVerilog RTL source files
│   ├── SPI.sv                  # Top-level wrapper (1 Controller + 4 Peripherals)
│   ├── SPI_Controller.sv       # SPI Controller FSM, SCK divider, TX/RX shift logic
│   └── SPI_Periphery.sv        # SPI Peripheral module (synthesizable, no tri-state Z)
├── verify/                     # Verification testbenches
│   ├── SPI_TB.sv               # Self-checking RTL testbench (27 checks)
│   └── tb_SPI_postlayout.sv    # Post-layout gate-level testbench (27 checks)
├── openlane/                   # OpenLane 2 configuration and Sky130A results
│   ├── config.json             # Flow configuration (clock 50 MHz, util 40%)
│   └── results/                # Signoff GDSII, netlists, constraints, and reports
│       ├── SPI.gds
│       ├── SPI.nl.v
│       ├── SPI.pnl.v
│       ├── SPI.def
│       ├── SPI.lef
│       ├── SPI.sdc
│       ├── metrics.json
│       ├── metrics.csv
│       ├── manufacturability.rpt
│       ├── stat.rpt
│       ├── sta_summary.rpt
│       ├── irdrop.rpt
│       ├── drc_violations.magic.rpt
│       └── lvs.netgen.rpt
├── docs/                       # Documentation, slides, and result figures
│   ├── Bao_cao_SPI_Nhom5.pdf
│   ├── Slide_SPI_Nhom5.pdf
│   └── images/
│       ├── block_diagram.png
│       ├── rtl_waveform.png
│       ├── rtl_test_console.png
│       ├── postlayout_waveform.png
│       ├── postlayout_test_console.png
│       ├── detailed_routing.png
│       ├── sta_summary.png
│       └── klayout_layout.png
└── README.md
```

---

## Architecture Overview

- **Topology:** 1 `SPI_Controller` connected to 4 `SPI_Periphery` instances (`SPI_P_0` – `SPI_P_3`).
- **Frame Format:** 8-bit TX from Controller to selected Peripheral (LSB-first), followed by a configurable `PAUSE` (default: 5 clock cycles), then 8-bit RX from Peripheral back to Controller.
- **Chip Select:** 2-bit input `CS_in` decoded to 4-bit active-low one-hot `CS_out[3:0]`; a 4:1 multiplexer routes the active Peripheral's `CIPO` line back to the Controller (replacing high-Z tri-state drivers for clean ASIC synthesis).
- **Clock Target:** `50 MHz` (`CLOCK_PERIOD = 20.0 ns`).

![SPI Top-Level Block Diagram](docs/images/block_diagram.png)

---

## Verification Results

### RTL Simulation (`verify/SPI_TB.sv`)
Self-checking directed verification covering reset, all four peripherals (`00/FF`, `FF/00`, `AA/55`, `A5/5A`), unselected peripheral isolation, consecutive transfers, busy re-trigger rejection, held-high `start_comm`, and reset during transfer.

- **Result:** `PASS=27, FAIL=0`

![RTL Simulation Waveform](docs/images/rtl_waveform.png)
![RTL Test Console Output](docs/images/rtl_test_console.png)

### Post-Layout Gate-Level Simulation (`verify/tb_SPI_postlayout.sv`)
Re-verified against the post-PnR Verilog netlist (`openlane/results/SPI.nl.v`) synthesized for `sky130_fd_sc_hd`.

- **Result:** `PASS=27, FAIL=0`

![Post-Layout Waveform](docs/images/postlayout_waveform.png)
![Post-Layout Test Console Output](docs/images/postlayout_test_console.png)

---

## OpenLane 2 Physical Implementation (`sky130A`)

Key metrics from `RUN_2026-08-03_17-51-44` (`openlane/results/metrics.json` and `.rpt` files):

| Metric | Value |
| :--- | :--- |
| PDK / Standard Cell Library | `sky130A` (`sky130_fd_sc_hd`) |
| Clock Period / Target Frequency | `20.0 ns` (`50 MHz`) |
| Die Dimensions / Area | `134.03 × 144.75 µm` (`19,400.8 µm²`) |
| Core Area | `15,033.2 µm²` |
| Post-Synthesis Cell Count / Area | `441` cells / `6,050.80 µm²` (`122` FFs) |
| Post-PnR Stdcell Count / Area | `889` cells / `8,220.38 µm²` |
| Stdcell Core Utilization | `54.68%` |
| Total Wirelength / Vias | `13,348 µm` / `4,345` vias |
| Total Power (`nom_tt_025C_1v80`) | `1.416 mW` (Internal `0.842 mW`, Switching `0.574 mW`, Leakage `10.54 nW`) |
| Hold Worst Slack (9 corners) | `+0.1095 ns` (`0` violations, TNS = `0.0000`) |
| Setup Worst Slack (9 corners) | `+3.2264 ns` (`0` violations, TNS = `0.0000`) |
| Max Cap / Max Slew Violations | `0` / `0` |
| Worst IR-Drop (`VPWR` / `VGND`) | `0.844 mV` (`0.05%`) / `0.699 mV` (`0.04%`) |

### Signoff Checks (`manufacturability.rpt`)

| Check | Status | Details |
| :--- | :--- | :--- |
| Antenna | Passed ✅ | `0` violating nets/pins |
| Magic DRC | Passed ✅ | `0` errors |
| KLayout DRC | Passed ✅ | `0` errors |
| Netgen LVS | Passed ✅ | `0` errors, `0` unmatched devices/nets/pins |
| XOR Check | Passed ✅ | `0` differences |

### Physical Layout & STA

![Post-PnR STA Summary](docs/images/sta_summary.png)
![Detailed Routing](docs/images/detailed_routing.png)
![Final KLayout GDSII](docs/images/klayout_layout.png)

---

## How to Reproduce

### 1. RTL Simulation (Icarus Verilog + GTKWave)
```bash
iverilog -g2012 -o spi_rtl.vvp src/SPI.sv src/SPI_Controller.sv src/SPI_Periphery.sv verify/SPI_TB.sv
vvp spi_rtl.vvp
gtkwave spi_wave.vcd
```

### 2. Post-Layout Simulation
Ensure the Sky130A standard cell functional Verilog models (`primitives.v` and `sky130_fd_sc_hd.v`) are available from your PDK installation:
```bash
iverilog -g2012 -DFUNCTIONAL -DUNIT_DELAY="#1" -o spi_postlayout.vvp \
    "$PDK_ROOT/sky130A/libs.ref/sky130_fd_sc_hd/verilog/primitives.v" \
    "$PDK_ROOT/sky130A/libs.ref/sky130_fd_sc_hd/verilog/sky130_fd_sc_hd.v" \
    openlane/results/SPI.nl.v \
    verify/tb_SPI_postlayout.sv
vvp spi_postlayout.vvp
gtkwave spi_postlayout_wave.vcd
```

### 3. OpenLane 2 Flow
`openlane/config.json` uses `"dir::src/..."` relative to the project root as originally executed. To re-run OpenLane 2 from the repository root:
```bash
cp openlane/config.json ./config.json
openlane config.json
```

---

## Documents

- **Project Report (PDF):** [`docs/Bao_cao_SPI_Nhom5.pdf`](docs/Bao_cao_SPI_Nhom5.pdf)
- **Presentation Slides (PDF):** [`docs/Slide_SPI_Nhom5.pdf`](docs/Slide_SPI_Nhom5.pdf)
