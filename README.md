<div align="center">
  <img src="assets/logo_oisl.png" width="190" alt="RecreationalOISL Optical Inter-Satellite Link Terminal" />

  # RecreationalOISL

  <img src="assets/stack_badges.png" width="760" alt="RecreationalOISL Tech Stack" />

  Digital twin and benchtop 650 nm Free-Space Optical (FSO) Inter-Satellite Link terminal extending [6003Redemption](https://github.com/Reinathanajah/6003Redemption) into solderable hardware.
</div>

RecreationalOISL implements a 650 nm direct-detection optical link in both Python simulation and benchtop hardware. It connects spacecraft attitude dynamics, fine-steering mirror servo control, free-space optical link budgets, baseband optical modulation (OOK, Manchester, 4-PAM) with CRC-16 framing, and wideband transimpedance amplifier equalization into a complete hardware terminal.

## Stack

- **Simulation:** Python 3.11+, NumPy, SciPy, Matplotlib, pytest
- **Hardware:** KiCad 10 (2-layer guard-ring TIA, quad-cell, and laser driver PCB)
- **Transmitter Firmware:** ESP32 DevKit V1 (C++20, PlatformIO)
- **Receiver DSP and Servo Firmware:** STM32 NUCLEO-G474RE (C++20, PlatformIO, CMSIS-DSP)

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

![Benchtop hardware twin](assets/diagrams/fig_hardware_benchtop.png)

### Schematic Circuit Diagram

![RecreationalOISL complete KiCad 10 schematic circuit diagram](assets/diagrams/fig_scd_complete.png)

Source KiCad 10 schematic: [oisl_afe_tia.kicad_sch](hardware/kicad/oisl_afe_tia.kicad_sch) (verified with 0 ERC violations).

### Bill of Materials

Exact parts required to build [oisl_afe_tia.kicad_sch](hardware/kicad/oisl_afe_tia.kicad_sch):

**Modules and Actuators**

- 1x ESP32 DevKit V1 (30-pin) (U1)
- 1x STM32 NUCLEO-G474RE (4 MSPS ADC, dual 12-bit DAC, ST-Link V3) (U5)
- 1x Optical Voice-Coil Galvo Scanner Mirror and ±15 V Driver Kit (15 to 20 kpps)
- 1x 650 nm Focusable Laser Diode Module (5 mW, glass lens) (D1)
- 1x MPU-6050 IMU Breakout (U7)
- 1x Mini DC Vibration Motor (M1)

**ICs, Photodiodes, and Semiconductors**

- 4x MCP6022-I/P (DIP-8) or OPA2350 (SOIC-8) Dual Wideband Op-Amp (U2, U3, U4, U6)
- 5x SFH203 PIN Photodiode (5 ns, 11 pF, 5 mm through-hole) (D3 data RX; D4, D5, D6, D7 quad-cell)
- 1x BS170 N-Channel MOSFET (Q1)
- 1x 2N2222 / PN2222A NPN Transistor (Q2)
- 1x 1N5819 Schottky Flyback Diode (D2)

**Resistors (1% Metal Film, 1/4 W unless noted)**

- 1x 47 Ω (R7)
- 1x 68 Ω, 0.5 W (R3)
- 4x 100 Ω (R1, R4, R8, R9)
- 2x 1 kΩ (R5, R12)
- 1x 4.7 kΩ (R6)
- 5x 10 kΩ (R2, R10, R11, R13, Rf1)
- 4x 47 kΩ (Rf2, Rf3, Rf4, Rf5)

**Capacitors**

- 1x 3.3 pF NP0/C0G ceramic (Cf1)
- 4x 10 pF NP0/C0G ceramic (Cf2, Cf3, Cf4, Cf5)
- 1x 22 pF NP0/C0G ceramic (C5)
- 1x 47 pF NP0/C0G ceramic (C6)
- 2x 1 nF ceramic (C14, C15)
- 9x 100 nF ceramic decoupling (C1, C3, C8, C9, C10, C12, C13, C18, C19)
- 4x 10 µF electrolytic, 16 V (C2, C4, C7, C11)
- 2x 100 µF electrolytic, 25 V (C16, C17)

**Connectors, Test Points, and PCB**

- 1x 2-pin 2.54 mm header (J1 5 V power input)
- 3x 3-pin 2.54 mm header (J3 galvo control, J4 ±15 V galvo power, J5 UART telemetry)
- 5x Oscilloscope test point loops (TP1 TX, TP2 TIA1, TP3 TIA2, TP4 EQ, TP5 guard ring)
- 1x Custom 2-layer KiCad Guard-Ring TIA and TX Driver PCB (100 x 100 mm HASL)

## Repository Layout

- [assets/](assets/) holds the terminal emblem, stack badges, architecture diagrams, and exported SCD renders.
- [sim/](sim/) contains the Python digital twin modules for attitude control, FSM servo, 650 nm FSO channel, baseband PHY, TIA equalizer, and plotting.
- [hardware/kicad/](hardware/kicad/) contains the KiCad 10 schematic project, custom symbol library, and borderless SCD exports.
- [firmware/](firmware/) contains PlatformIO C++20 firmware workspaces for the ESP32 transmitter and STM32G474 receiver.
- [tests/](tests/), [results/](results/), and [captures/](captures/) store analytical checkpoint suites, generated plots, and oscilloscope/UART traces.
