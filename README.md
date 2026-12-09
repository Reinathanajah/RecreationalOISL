<div align="center">
  <img src="assets/logo_oisl.png" width="200" alt="RecreationalOISL Optical Inter-Satellite Link Terminal" />

  # RecreationalOISL

  <img src="assets/stack_badges.png" width="760" alt="RecreationalOISL Tech Stack" />

  Physics-to-hardware digital twin and solderable benchtop optical terminal extending [6003Redemption](https://github.com/Reinathanajah/6003Redemption) into a real Free-Space Optical (FSO) Inter-Satellite Link.
</div>

`RecreationalOISL` is the companion hardware-and-simulation repository to **6003Redemption** (MIT 6.003 Signals and Systems: Orbital Optical Inter-Satellite Link Terminal). It turns the three analytical control, electro-mechanical, and analog receiver problems into an executable **650 nm optical link** covering **baseband optical modulation (`OOK`, `Manchester`, `4-PAM`)**, **lightweight binary framing with `CRC-16`**, **Miller TIA modeling and non-causal ISI equalization**, **Nyquist/Shannon baseband bounds and Eye/BER measurement**, and a **two-phase benchtop hardware build** designed to learn real PCB layout and soldering (`KiCad 10` 2-layer Guard-Ring TIA + `SFH203` + `MCP6022`/`OPA2350`, `ESP32 DevKit V1`, and Phase 2 closed-loop pointing with `STM32 NUCLEO-G474RE`, 4-quadrant Quad-Cell, and a voice-coil galvo mirror).

## Stack

- **Python 3.11+ (`NumPy`, `SciPy`, `Matplotlib`, `pytest`)**: numerical digital twin verifying every analytical checkpoint from `6003Redemption`, plus 650 nm FSO link budgets, Eye diagrams, pre/post-equalizer BER curves, and Nyquist/Shannon baseband bounds.
- **KiCad 10 (Hardware Phase 1 — Soldering Core)**: beginner-solderable 2-layer PCB (through-hole + 0805 SMD, breadboard-prototypable first) combining the fast 650 nm laser driver (`BS170`), `SFH203` + `MCP6022`/`OPA2350` 2-stage guard-ring TIA front-end with oscilloscope test points (`TP_TX`, `TP_GRD`, `TP_TIA1`, `TP_TIA2`, `TP_EQ`), and Phase 2 4-quadrant `SFH203` Quad-Cell array.
- **ESP32 DevKit V1 (`C++20 / PlatformIO`)**: hardware RMT/timer `OOK`/`Manchester` pulse generator with `CRC-16` binary framing driving the 650 nm laser diode.
- **STM32 NUCLEO-G474RE (`C++20 / PlatformIO` — Phase 2)**: 4 MSPS ADC, dual 12-bit DAC, and FMAC/CORDIC DSP executing real-time waveform capture, digital FIR equalization, and kHz closed-loop PD control of an optical voice-coil galvo mirror.

## System Overview

![RecreationalOISL system architecture](assets/diagrams/fig_system_overview.png)

## Subsystem Architecture

### 1. Attitude Control & Fine-Steering Mirror Servo

![Attitude bus and fine-steering mirror servo](assets/diagrams/fig_control_pointing.png)

*`attitude_bus.py` simulates the discrete Hybrid Euler spacecraft bus $H_d(\mathcal{R}) = \frac{0.25\mathcal{R}}{(1-0.5\mathcal{R})(1-0.8\mathcal{R})}$, comparing Deadbeat $(5.2, -1.6, 4)$ against Critically Damped $(1.2, -0.6, 1)$ ($-19.08\,\text{dB}$ solar-array attenuation at $\pi$, thruster burst peak $1.1241\,\text{rad/s}$). `fsm_servo.py` couples residual torque $d(t)$ and Stirling cryocooler jitter ($2|c_1| = 0.50\,\mu\text{rad}$) into the 3-4-5 PD mirror servo ($K_p = 1.75$, $K_d = 1/12$, poles $-3 \pm j4\,\text{ms}^{-1}$, Parseval error $E_\theta = 0.48$, 3rd-order RL stability guard $K_{\max} = 650$), outputting `PointingTrace`.*

### 2. 650 nm Free-Space Optical (FSO) Channel

![650 nm free-space optical channel](assets/diagrams/fig_optical_channel.png)

*`fso_link.py` maps residual pointing error $\theta_{\text{err}}(t)$ into Gaussian beam pointing loss and free-space path loss (orbital LEO `2,000 km` mode and scaled `0.5-3 m` benchtop mode), plus parasitic AM/FM intensity ripple verified via `8192`-point FFT ($\Delta f = 125\text{ Hz}$ spectral leakage analysis) and shot/thermal/ambient noise feeding the `SFH203` PIN photodiode model.*

### 3. Optical Baseband PHY, Framing, Miller TIA & Non-Causal Equalizer

![Optical baseband PHY, Miller TIA, and non-causal equalizer](assets/diagrams/fig_phy_tia_equalizer.png)

*`modulation.py` implements direct-detection optical baseband modulation (`OOK`, `Manchester`, `4-PAM`) with lightweight binary framing (preamble sync + length + payload + `CRC-16`). `tia_equalizer.py` passes waveforms through the two-stage CMOS Miller TIA ($H_{\min}(s) = \frac{4}{s+1}$, all-pass RHP zero $H_{\text{ap}}(s) = \frac{5-s}{5+s}$ producing step undershoot $y_{\min} \approx -0.2245\,\text{V}$, Bilinear $H_d(z)$ poles $9/11, 1/3$) and cancels ISI via the truncated two-sided BIBO-stable equalizer ($0.5 < |z| < 3$, $\|e_{\text{stable}}\|_1 = 2$). `metrics.py` plots Eye Diagrams, pre/post-equalizer BER vs. $E_b/N_0$, frame error rate (FER), and baseband Nyquist ($2B\log_2 M$) vs. Shannon ($B\log_2(1+\text{SNR})$) limits.*

### 4. Two-Phase Benchtop Hardware Build

![Two-phase benchtop hardware twin](assets/diagrams/fig_hardware_benchtop.png)

Designed for incremental bring-up and beginner-friendly soldering (through-hole DIP-8/5 mm optics + 0805 passives) without upfront scope overload:

- **Phase 1 — 650 nm Optical Link & Custom Soldered PCB (~Rp 170k parts + Rp 160k PCB fab):**
  - **TX:** `ESP32 DevKit V1` (already owned) driving a `650 nm` focusable laser diode (`D1`) via a fast `BS170` MOSFET stage (`Q1`, `R1–R3`, `TP_TX`) generating `OOK`/`Manchester` + `CRC-16` pulses.
  - **RX AFE (`hardware/kicad/`):** 2-layer KiCad PCB hosting a reverse-biased `SFH203` (`D3`, 5 ns / 11 pF) photodiode, `VREF_1V65` buffered virtual ground (`U6`), filtered `PD_BIAS`, and 2-stage `MCP6022`/`OPA2350` guard-ring TIA (`U2A`/`U2B`) with oscilloscope test points (`TP_GRD`, `TP_TIA1`, `TP_TIA2`, `TP_EQ`).
  - **Phase 1 Deliverable:** Real soldered PCB, oscilloscope captures of raw TIA waveform & Eye diagram across `0.5-3 m`, and measured BER/FER under ambient light or beam obstruction.
- **Phase 2 — Closed-Loop Pointing Servo & Real-Time DSP (~Rp 715k add-on, after Phase 1 works):**
  - `STM32 NUCLEO-G474RE` (`U5`: 4 MSPS ADC, dual 12-bit DAC, FMAC DSP, ST-Link VCP) executing real-time digital equalization and kHz closed-loop PD current control.
  - `4× SFH203` Quad-Cell position sensor array (`D4–D7`, `U3–U4`) + optical voice-coil galvo scanner mirror interface (`J3`, `J4 ±15V`) + `MPU-6050` (`U7`) & mini DC vibration motor (`M1`, `Q2`, `D2`) injecting physical baseplate disturbance $d(t)$.

### Complete Schematic Circuit Diagram (SCD)

![RecreationalOISL complete KiCad 10 schematic circuit diagram](assets/diagrams/fig_scd_complete.png)

*Full KiCad 10 project in [`hardware/kicad/oisl_afe_tia.kicad_sch`](hardware/kicad/oisl_afe_tia.kicad_sch) (verified with `kicad-cli sch erc`: **0 errors, 0 warnings**).*

| Subsystem | Key Reference Designators | Nets & Interfaces |
|---|---|---|
| Power & Virtual Ground | `J1`, `R10–R11`, `C7–C9`, `U6A–U6C`, `R4`, `C3–C4` | `+5V`, `+3V3`, `GND`, buffered `VREF_1V65`, filtered `PD_BIAS` |
| Phase 1 TX Laser Driver | `U1` (`ESP32`), `R1–R3`, `Q1` (`BS170`), `D1` (`LD_650nm_5mW`), `C1–C2`, `TP1` | `D18 → TX_RMT_DATA`, `TP_TX` |
| Phase 1 Guard-Ring TIA | `D3` (`SFH203`), `U2A–U2C` (`MCP6022`), `Rf1/Cf1`, `R5–R7`, `C5–C6`, `TP2–TP5` | `PD_BIAS`, `VREF_1V65`, `TP_GRD`, `TP_TIA1`, `TP_TIA2`, `TP_EQ → ADC_DATA_IN` |
| Phase 2 Quad-Cell Array | `D4–D7` (`4× SFH203`), `U3–U4` (`2× MCP6022`), `Rf2–Rf5`, `Cf2–Cf5`, `C12–C13` | `QUAD_A`, `QUAD_B`, `QUAD_C`, `QUAD_D` |
| Phase 2 STM32 & Galvo IF | `U5` (`NUCLEO-G474RE`), `R8–R9`, `C14–C17`, `J3` (`GALVO_CTRL_IF`), `J4` (`±15V`), `J5` | `PA0` (`ADC_DATA_IN`), `PA1/PB0/PB1/PC0` (`QUAD_A..D`), `PA4/PA5` (DAC → Galvo), `PA2/PA3` (UART) |
| Phase 2 Disturbance Injector | `U7` (`MPU-6050`), `C18`, `R12–R13`, `Q2` (`2N2222`), `M1`, `D2` (`1N5819`), `C19` | `D21/D22 → I2C_SDA/SCL`, `D19 → MOT_PWM` |

## Implementation Roadmap

```mermaid
gantt
  title RecreationalOISL Implementation Roadmap
  dateFormat X
  axisFormat ·
  todayMarker off

  section Digital Twin
  Attitude Bus & FSM 3-4-5 PD Control Engine            :d1, 0, 2
  650 nm FSO Link Budget & AM/FM FFT Analysis           :d2, after d1, 2
  OOK/Manchester/4-PAM, CRC-16, Miller TIA & Equalizer  :d3, after d2, 3
  Analytical Checkpoint Suite & Eye/BER Plots           :d4, after d3, 2

  section Phase 1 Hardware (Core Soldering)
  Breadboard TX Laser Driver + SFH203/MCP6022 TIA       :h1, 0, 2
  KiCad 2-Layer Guard-Ring TIA PCB Layout & Fabrication :h2, after h1, 2
  PCB Soldering, ESP32 OOK/CRC TX & Scope Eye Captures  :h3, after h2, 2

  section Phase 2 Hardware (Pointing Servo - Deferred)
  4x SFH203 Quad-Cell PCB + Galvo Mirror Integration    :h4, after h3, 3
  STM32G474 4 MSPS DMA Equalizer & kHz PD Servo Loop    :h5, after h4, 3
```

## Repository Blueprint

```text
RecreationalOISL/
├── README.md
├── .gitignore
├── pyproject.toml                      # Python 3.11+ deps (numpy, scipy, matplotlib, pyserial, pytest)
├── assets/
│   ├── logo_oisl.png                   # Photorealistic 3D optical gimbal & 650 nm laser emblem
│   ├── stack_badges.png                # Tech stack icon row
│   ├── oisl_banner.png                 # Combined 3D logo + tech stack banner
│   └── diagrams/
│       ├── fig_system_overview.png     # End-to-end RecreationalOISL architecture
│       ├── fig_control_pointing.png    # Attitude Bus & 3-4-5 PD FSM servo
│       ├── fig_optical_channel.png     # 650 nm FSO link budget, AM/FM FFT & direct detection
│       ├── fig_phy_tia_equalizer.png   # OOK/Manch/4-PAM, CRC-16, Miller TIA & Equalizer
│       ├── fig_hardware_benchtop.png   # Two-phase benchtop hardware twin overview
│       └── fig_scd_complete.png        # Complete borderless KiCad 10 SCD (0 ERC violations)
├── sim/
│   ├── __init__.py
│   ├── cli.py                          # Unified CLI (run-twin, sweep-ber, bench-capture, verify)
│   ├── config.py                       # Exact 6003Redemption constants & orbital/benchtop profiles
│   ├── control/
│   │   ├── __init__.py
│   │   ├── attitude_bus.py             # Hybrid Euler H_d(R), Deadbeat vs Damped, thruster burst
│   │   └── fsm_servo.py                # 3-4-5 PD servo, Bode compliance, RL K_max, cryo jitter
│   ├── channel/
│   │   ├── __init__.py
│   │   └── fso_link.py                 # 650 nm LEO/bench FSPL, Gaussian pointing loss, AM/FM FFT
│   ├── phy/
│   │   ├── __init__.py
│   │   ├── modulation.py               # OOK / Manchester / 4-PAM + lightweight CRC-16 framing
│   │   ├── tia_equalizer.py            # Miller TIA (RHP zero), Bilinear H_d(z), 2-sided Equalizer
│   │   └── metrics.py                  # Eye diagram, pre/post-Eq BER & FER, Nyquist vs Shannon
│   └── plotting/
│       ├── __init__.py
│       └── make_figures.py             # Generates simulation figures (Bode, Eye, BER)
├── hardware/
│   ├── bom/
│   │   └── bom_benchtop.csv            # Phased BOM (Phase 1 soldering core vs Phase 2 pointing)
│   └── kicad/
│       ├── oisl_afe_tia.kicad_pro      # KiCad 10 project (blank.kicad_wks borderless sheet)
│       ├── oisl_afe_tia.kicad_sch      # Complete Phase 1 + Phase 2 schematic (0 ERC violations)
│       ├── oisl_afe_tia_scd.svg        # Native KiCad 10 borderless SVG export
│       ├── oisl_afe_tia_scd.png        # High-DPI borderless SCD PNG
│       ├── blank.kicad_wks             # Empty drawing sheet (no outer frame or title block)
│       ├── sym-lib-table               # Local project symbol table
│       └── symbols/
│           └── OISL.kicad_sym          # Custom & self-contained project schematic symbols
├── firmware/
│   ├── tx_esp32/
│   │   ├── platformio.ini              # ESP32 DevKit V1 C++20 config
│   │   └── src/
│   │       ├── main.cpp                # RMT OOK/Manchester 650 nm TX (+ Phase 2 IMU jitter trigger)
│   │       └── optical_framer.hpp      # Zero-allocation binary frame + CRC-16 encoder
│   └── rx_stm32g4/
│       ├── platformio.ini              # STM32 NUCLEO-G474RE C++20 + CMSIS-DSP config (Phase 2)
│       └── src/
│           ├── main.cpp                # 4 MSPS DMA ADC, FMAC equalizer, kHz PD Galvo DAC loop
│           ├── pd_galvo.hpp            # Discrete PD servo + anti-windup current limiter
│           └── link_telemetry.hpp      # Live BER, CRC-16 FER, and UART waveform streamer
├── results/                            # Generated simulation plots (Bode, Eye, BER)
├── captures/                           # Benchtop oscilloscope screenshots & UART CSV traces
└── tests/
    ├── test_attitude_checkpoints.py    # Verifies Attitude Bus checkpoints (DC gain, peak, -19.08 dB)
    ├── test_fsm_checkpoints.py         # Verifies FSM checkpoints (3-4-5 PD, E_theta=0.48, K_max=650)
    ├── test_tia_equalizer.py           # Verifies RHP undershoot (-0.2245 V), ||e||_1=2, FFT k_p=800
    └── test_phy_capacity_bounds.py     # Verifies OOK/Manch/4-PAM, CRC-16, Nyquist/Shannon & BER gain
```
