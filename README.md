<div align="center">
  <img src="assets/logo_oisl.png" width="190" alt="RecreationalOISL Optical Inter-Satellite Link Terminal" />

  # RecreationalOISL

  <img src="assets/stack_badges.png" width="760" alt="RecreationalOISL Tech Stack" />

  Digital twin and benchtop 650 nm Free-Space Optical (FSO) Inter-Satellite Link terminal extending [6003Redemption](https://github.com/Reinathanajah/6003Redemption) into solderable hardware.
</div>

RecreationalOISL implements a 650 nm direct-detection optical link in both Python simulation and benchtop hardware. It connects spacecraft attitude dynamics, fine-steering mirror servo control, free-space optical link budgets, baseband optical modulation (OOK, Manchester, 4-PAM) with CRC-16 framing, and wideband transimpedance amplifier equalization into a two-phase hardware build.

## Stack

- **Simulation:** Python 3.11+, NumPy, SciPy, Matplotlib, pytest
- **Hardware:** KiCad 10 (2-layer guard-ring TIA and laser driver PCB)
- **Transmitter Firmware:** ESP32 DevKit V1 (C++20, PlatformIO)
- **Receiver DSP and Servo Firmware (Phase 2):** STM32 NUCLEO-G474RE (C++20, PlatformIO, CMSIS-DSP)

## Architecture

### System Overview

![RecreationalOISL system overview](assets/diagrams/fig_system_overview.png)

### Attitude Control and Fine-Steering Mirror Servo

![Attitude control and fine-steering mirror servo](assets/diagrams/fig_control_pointing.png)

### 650 nm Free-Space Optical Channel

![650 nm free-space optical channel](assets/diagrams/fig_optical_channel.png)

### Optical Baseband PHY, Miller TIA, and Equalizer

![Optical baseband PHY, Miller TIA, and equalizer](assets/diagrams/fig_phy_tia_equalizer.png)

## Hardware

![Two-phase benchtop hardware twin](assets/diagrams/fig_hardware_benchtop.png)

### Schematic Circuit Diagram

![RecreationalOISL complete KiCad 10 schematic circuit diagram](assets/diagrams/fig_scd_complete.png)

Source KiCad 10 schematic: [oisl_afe_tia.kicad_sch](hardware/kicad/oisl_afe_tia.kicad_sch) (verified with 0 ERC violations).

### Bill of Materials

Full itemized pricing is maintained in [bom_benchtop.csv](hardware/bom/bom_benchtop.csv).

**Phase 1: Core 650 nm Optical Link and Custom AFE PCB**

- ESP32 DevKit V1 (30-pin) x1
- 650 nm Focusable Laser Diode Module (5 mW, glass lens) x1
- SFH203 PIN Photodiode (5 ns, 11 pF, 5 mm through-hole) x2
- MCP6022-I/P (DIP-8) or OPA2350 (SOIC-8) Wideband Op-Amp x2
- BS170 N-Channel MOSFET laser driver stage
- 1% metal film resistors, NP0 compensation capacitors, decoupling capacitors, pin headers, and oscilloscope test points
- Custom 2-layer KiCad Guard-Ring TIA and TX Driver PCB (100 x 100 mm HASL)

**Phase 2: Closed-Loop Pointing Servo and Real-Time DSP**

- STM32 NUCLEO-G474RE (4 MSPS ADC, dual 12-bit DAC, FMAC/CORDIC, ST-Link V3) x1
- Optical Voice-Coil Galvo Scanner Mirror and ±15 V Driver Kit (15 to 20 kpps) x1
- SFH203 PIN Photodiode (4-Quadrant Quad-Cell Array) x4
- MPU-6050 IMU Breakout and Mini DC Vibration Motor with 2N2222 / 1N5819 driver x1

## Repository Layout

- [assets/](assets/) holds the terminal emblem, stack badges, architecture diagrams, and exported SCD renders.
- [sim/](sim/) contains the Python digital twin modules for attitude control, FSM servo, 650 nm FSO channel, baseband PHY, TIA equalizer, and plotting.
- [hardware/](hardware/) contains the phased BOM ([bom_benchtop.csv](hardware/bom/bom_benchtop.csv)) and KiCad 10 schematic project ([hardware/kicad/](hardware/kicad/)).
- [firmware/](firmware/) contains PlatformIO C++20 firmware workspaces for the ESP32 transmitter and STM32G474 receiver.
- [tests/](tests/), [results/](results/), and [captures/](captures/) store analytical checkpoint suites, generated plots, and oscilloscope/UART traces.
