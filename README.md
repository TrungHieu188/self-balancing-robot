<div align="center">

# Two-Wheeled Self-Balancing Robot

**End-to-end mechatronic design featuring bare-metal STM32F103C8T6 firmware (register-level C), custom hierarchical PCB in Altium Designer, and 3D mechanical chassis in SolidWorks.**

![MCU](https://img.shields.io/badge/MCU-STM32F103C8T6-03234B?style=flat-square&logo=stmicroelectronics)
![Language](https://img.shields.io/badge/Firmware-Bare--Metal%20C99%20(CMSIS)-00599C?style=flat-square)
![IDE](https://img.shields.io/badge/Toolchain-Keil%20MDK--ARM%20(ARMCLANG)-blue?style=flat-square)
![PCB](https://img.shields.io/badge/PCB-Altium%20Designer-A5915F?style=flat-square)
![CAD](https://img.shields.io/badge/CAD-SolidWorks-DA291C?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

</div>

---

## Demo & Prototype

<div align="center">
  <img src="docs/images/demo.gif" alt="Self-Balancing Robot Live Demo" width="540"/>
  <p><em>Real-time vertical stabilization at 200 Hz — <a href="[https://youtu.be/AAjWNhPKE2E](https://youtu.be/AAjWNhPKE2E)">Watch Full Video on YouTube</a></em></p>
</div>

<p align="center">
  <img src="docs/images/robot_prototype_1.jpg" alt="Hardware Prototype Front" width="31%"/>
  <img src="docs/images/robot_prototype_2.jpg" alt="Hardware Prototype Side" width="31%"/>
  <img src="docs/images/cad_assembly.png" alt="SolidWorks 3D Assembly" width="31%"/>
</p>

---

## Key Engineering Highlights

* **100% Bare-Metal Register-Level Firmware:** Built directly on CMSIS registers (no STM32 HAL / CubeMX code generation) for `RCC` (72 MHz PLL), `GPIO`, `I2C1`, `DMA1`, `EXTI`, `TIM1–TIM4`, `SysTick`, and `USART1`.
* **Deterministic 200 Hz IMU Pipeline (Zero-Polling Read):** Uses the MPU-6050 internal **Hardware FIFO** and **Data-Ready Interrupt (EXTI14)** to trigger non-blocking **DMA1 Channel 7** bursts of 12 bytes over I2C1.
* **Fault-Tolerant I2C Bus Recovery:** Detects locked I2C bus conditions (`SR2.BUSY`) on startup and executes a bit-banged 10-clock SCL recovery sequence + STOP condition (`I2C1_ResetCLK`).
* **Silent 20 kHz Dual PWM & Quadrature Encoders:** Drives dual JGB37-520 DC geared motors at `20 kHz` (`TIM1` & `TIM4`, `ARR = 3599`) with motor deadband compensation, alongside hardware 4x quadrature encoder interfaces (`TIM2` & `TIM3`).
* **Full Custom Hardware & Mechanics:** Multi-sheet hierarchical PCB (`STM32`, `L298N`, `LM2596`) designed in Altium Designer and a multi-tier mechanical structure modeled in SolidWorks.

---

## System Architecture & Control Design

### Real-Time Data & Control Pipeline

```text
MPU-6050 (200 Hz, DLPF ~44 Hz)
   │  INT pin (PB14 - EXTI14 Rising Edge)
   ▼
EXTI15_10_IRQHandler ──► Triggers I2C1 RX via DMA1_Channel7 (12 bytes from FIFO 0x74)
   │  Transfer Complete IRQ
   ▼
DMA1_Channel7_IRQHandler ──► I2C STOP + Clear MPU INT (0x3A) + Sets flag_dma = 1
   │
   ▼
Main Loop (5 ms / 200 Hz)
   ├── Data_MPU(): Convert raw int16 (±4g accel, ±500 °/s gyro)
   ├── Angle(): Complementary Filter (α = 0.98, dt = 0.005 s)
   ├── PID(): Balance loop with anti-windup & output clamping (±3600)
   └── Deadband Compensation (±1000) ──► 20 kHz PWM (TIM1/TIM4) ──► L298N ──► JGB37-520 Motors
```

### Attitude Estimation (Complementary Filter)
Pitch angle $\theta$ is computed by fusing accelerometer inclination with bias-compensated gyroscope angular rate (`GX_OFFSET = -1.663918 °/s`, calibrated over 65,535 samples):

$$\theta_{acc} = \operatorname{atan2}(a_y, a_z) \cdot \frac{180}{\pi}$$

$$\theta_k = \alpha \left(\theta_{k-1} + (\dot{\theta}_{gyro} - b_g)\Delta t\right) + (1 - \alpha)\theta_{acc}, \quad \alpha = 0.98,\ \Delta t = 0.005\text{ s}$$

### Stabilization Control Law
The balance controller computes motor PWM commands using angle error $e_k = \theta_k - \theta_{sp}$ and direct gyroscope rate for the derivative term (avoiding derivative kick from noisy angle differentiation):

$$u_k = K_p e_k + K_i \sum e_k \Delta t + K_d \dot{\theta}_{gyro}$$

| Parameter | Value | Description |
| :--- | :--- | :--- |
| Sampling Frequency | `200 Hz` (`DT = 0.005 s`) | Driven by MPU-6050 `SMPLRT_DIV = 4` & `DLPF = 3` |
| Balance Gains | `Kp = 2000.0`, `Ki = 0.0`, `Kd = 100.0` | Tuned in `firmware/KeilC/Inc/PID.h` |
| Target Setpoint | `0.1°` | Mechanical center-of-gravity trim |
| Integral / Output Clamps | `±1800` / `±3600` | Anti-windup & PWM saturation (`ARR = 3599`) |
| Deadband Offset | `±1000` (~27.8% duty) | Compensates L298N drop & gearbox static friction |

---

## Hardware & PCB Design

The electronics are integrated onto a custom PCB designed in **Altium Designer** (`PCB/xe2banhfix.PrjPcb`) using a modular **hierarchical schematic** architecture:
* `main.SchDoc` — Top-level interconnect sheet
* `stm32.SchDoc` — STM32F103C8T6 core, clock, SWD, MPU-6050 & UART headers
* `L298N.SchDoc` — Dual H-Bridge motor driver stage
* `LM2596.SchDoc` — Step-down buck converter power regulation stage

> **Full Schematic PDF:** [View / Download Hierarchical Schematics (`docs/schematic.pdf`)](docs/schematic.pdf)

<p align="center">
  <img src="docs/images/pcb_3d_top.png" alt="Altium 3D PCB Top View" width="46%"/>
  <img src="docs/images/pcb_3d_bottom.png" alt="Altium 3D PCB Bottom View" width="46%"/>
</p>

<div align="center">
  <img src="docs/images/pcb_layout.png" alt="Altium 2D PCB Routing" width="560"/>
  <p><em>3D renders (top/bottom) and 2D copper routing designed in Altium Designer.</em></p>
</div>

### Key Components (BOM)

| Subsystem | Component | Specification / Notes |
| :--- | :--- | :--- |
| Microcontroller | **STM32F103C8T6** | ARM Cortex-M3 @ 72 MHz (HSE + PLL ×9) |
| IMU Sensor | **MPU-6050** | 6-DOF Accel (±4g) & Gyro (±500 °/s), I2C @ 100 kHz |
| Motor Driver | **L298N** | Dual H-Bridge driven by 20 kHz PWM |
| Actuators | **2× JGB37-520** | DC Geared Motors with Quadrature Hall Encoders |
| Power Regulation | **LM2596** | Buck DC-DC converter for logic power rail |
| Telemetry / Debug | **USB-to-TTL** | `USART1` @ 115200 bps (`CSV` output for serial plotting) |

### STM32F103C8T6 Pinout Mapping

| Peripheral | Signal | Pin | Configuration |
| :--- | :--- | :--- | :--- |
| **IMU (I2C1)** | `SCL` / `SDA` | `PB6` / `PB7` | AF Open-Drain, 100 kHz Standard Mode |
| **IMU Control** | `INT` / `AD0` | `PB14` / `PB15` | `PB14`: EXTI14 Rising Edge; `PB15`: Low (`0x68`) |
| **Motor 1 (Right/Left)** | `PWM` (`TIM4_CH4`) | `PB9` | 20 kHz PWM (`PSC=0`, `ARR=3599`) |
| **Motor 1 Direction** | `IN1` / `IN2` | `PB8` / `PB5` | Output Push-Pull 50 MHz |
| **Motor 2 (Right/Left)** | `PWM` (`TIM1_CH1`) | `PA8` | 20 kHz PWM (`PSC=0`, `ARR=3599`, `MOE` enabled) |
| **Motor 2 Direction** | `IN3` / `IN4` | `PA11` / `PA12` | Output Push-Pull 50 MHz |
| **Encoder 1 (`TIM3`)** | `CH1` / `CH2` | `PA6` / `PA7` | Hardware Quadrature Mode (`SMS=3`), Pull-Up |
| **Encoder 2 (`TIM2`)** | `CH1` / `CH2` | `PA0` / `PA1` | Hardware Quadrature Mode (`SMS=3`), Pull-Up |
| **Debug (`USART1`)** | `TX` / `RX` | `PA9` / `PA10` | 115200 bps (`BRR = 0x271`), 8N1 |
| **Status LEDs** | `SYS` / `DIAG` | `PC13` / `PB1` | Power-on & I2C recovery / calibration indicators |

---

## Mechanical Design (SolidWorks)

The multi-tier chassis (`solidwork/Board.SLDASM`) was modeled in **SolidWorks** to ensure rigid mounting and vertical center-of-gravity alignment:
* Upper, lower, and side structural plates (`tren1.SLDPRT`, `duoi.SLDPRT`, `hong.SLDPRT`) joined with brass standoffs (`tru dong.SLDPRT`).
* Custom L-brackets and motor mounts (`padchuL.SLDPRT`, `gadongco.SLDPRT`) tailored for **JGB37-520** motors and shaft couplers.
* Direct PCB mechanical integration (`pcb1.SLDASM`) to verify clearance and fastener alignment before fabrication.

---

## Repository Structure

```text
self-balancing-robot/
├── firmware/
│   └── KeilC/
│       ├── Inc/               # Bare-metal driver headers (PID, mpu6050, motor, gpio, usbttl, SysClock)
│       ├── Src/               # Register-level C implementation & Keil uVision project (xe2banh.uvprojx)
│       └── Startup/           # STM32F10x Medium-Density startup assembly
├── PCB/                       # Altium Designer project (hierarchical schematics, PCB layout, Gerbers)
├── solidwork/                 # SolidWorks 3D parts (.SLDPRT) & full assemblies (.SLDASM)
├── docs/
│   ├── schematic.pdf          # Exported hierarchical schematics (Altium SmartPDF)
│   └── images/                # Demo GIF, prototype photos, CAD renders, and PCB views
└── README.md
```

---

## Getting Started

### Prerequisites
* **IDE / Compiler:** Keil uVision 5 (MDK-ARM) with ARM Compiler v6 (`ARMCLANG`) & `Keil.STM32F1xx_DFP`
* **Debugger:** ST-Link V2 (SWD interface)
* **Hardware Tools (Optional):** Altium Designer (PCB), SolidWorks (3D CAD)

### Build & Flash
1. Clone the repository:
   ```bash
   git clone https://github.com/TrungHieu188/self-balancing-robot.git
   ```
2. Open `firmware/KeilC/Src/xe2banh.uvprojx` in Keil uVision 5.
3. Verify target device is set to **STM32F103C8** (`STM32F10X_MD` macro defined).
4. Press **F7** to build and **F8** to flash via ST-Link V2.
5. *(Optional)* Connect a USB-to-TTL adapter to `PA9`/`PA10` at **115200 bps** to monitor real-time angle and PID telemetry.

---

## Future Improvements

- [ ] Close the outer **velocity & position cascade loop** using the already-initialized `TIM2`/`TIM3` quadrature encoders to prevent position drift.
- [ ] Add safety tilt cutoff (disable motors when $|\theta| > 45^\circ$) to prevent runaway wheel spin on fall.
- [ ] Upgrade control law from PID to full-state feedback **LQR** with a Kalman filter for state estimation.
- [ ] Add wireless telemetry (Bluetooth/UART) for live gain tuning and remote steering.

---

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.