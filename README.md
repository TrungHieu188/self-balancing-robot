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
  <a href="https://youtu.be/AAjWNhPKE2E">
    <img src="docs/images/robot_prototype_1.jpg" alt="Self-Balancing Robot Demo Video" width="520"/>
  </a>
  <p><em>Click the image above to watch the stabilization demo on YouTube.</em></p>
</div>

<p align="center">
  <img src="docs/images/robot_prototype_2.jpg" alt="Hardware Prototype" width="46%"/>
  <img src="docs/images/cad_assembly.png" alt="SolidWorks 3D Assembly" width="46%"/>
</p>

---

## Key Engineering Highlights

*   **100% Bare-Metal Register-Level Firmware:** Built directly on CMSIS registers (no STM32 HAL / CubeMX code generation) for `RCC` (72 MHz PLL), `GPIO`, `I2C1`, `DMA1`, `EXTI`, `TIM1–TIM4`, `SysTick`, and `USART1`.
*   **Deterministic 200 Hz IMU Pipeline (Zero-Polling Read):** Uses the MPU-6050 internal **Hardware FIFO** and **Data-Ready Interrupt (EXTI14)** to trigger non-blocking **DMA1 Channel 7** bursts of 12 bytes over I2C1.
*   **Fault-Tolerant I2C Bus Recovery:** Detects locked I2C bus conditions (`SR2.BUSY`) on startup and executes a bit-banged 10-clock SCL recovery sequence + STOP condition (`I2C1_ResetCLK`).
*   **Silent 20 kHz Dual PWM & Quadrature Encoders:** Drives dual JGB37-520 DC geared motors at `20 kHz` (`TIM1` & `TIM4`, `ARR = 3599`) with motor deadband compensation, alongside hardware 4x quadrature encoder interfaces (`TIM2` & `TIM3`).
*   **Full Custom Hardware & Mechanics:** Multi-sheet hierarchical PCB (`STM32`, `L298N`, `LM2596`) designed in Altium Designer and a multi-tier mechanical structure modeled in SolidWorks.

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