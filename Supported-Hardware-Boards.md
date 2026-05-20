# 📟 GenesisOS Hardware Specification & Pinout Map

## Supported Board/s at time of release: 
                                          

# ### * Waveshare ESP32-S3-Touch-AMOLED-1.8



This document serves as the master source of truth for the physical pinouts, bus architectures, and power sequencing parameters for all GenesisOS kernel subsystems and applications running on the physical **Waveshare ESP32-S3-Touch-AMOLED-1.8** platform.

---

## 1. Core System Bus Layout

The ESP32-S3 LX7 dual-core microcontroller is configured with a unified hardware allocation scheme to prevent any pin collisions between standard peripherals (display, touch, audio, SD card, and serial consoles).

```mermaid
graph TD
    S3[ESP32-S3 CPU]
    S3 -->|QSPI Bus| SH8601[SH8601 1.8" AMOLED]
    S3 -->|Shared I2C Bus| TCA9554[TCA9554 IO Expander]
    S3 -->|Shared I2C Bus| FT5x06[FT5x06 Touch Controller]
    S3 -->|Shared I2C Bus| ES8311[ES8311 Audio Codec]
    S3 -->|I2S Bus| ES8311
    S3 -->|SDIO 1-Bit| SD[MicroSD Card Slot]
    TCA9554 -->|EXIO1| DSI[DSI AMOLED Power Enable]
    TCA9554 -->|EXIO0| LCDR[LCD Reset Pin]
    TCA9554 -->|EXIO2| TPR[Touch Reset Pin]
```

---

## 2. Bus Configurations & Pins

### 🔌 Master I2C Bus (Port 0)
* **SDA (Data)**: `GPIO 15` (Internal Pull-Up enabled)
* **SCL (Clock)**: `GPIO 14` (Internal Pull-Up enabled)
* **Speed**: `100 kHz` (Standard mode)
* **Devices Shared on Bus**:
  * `0x20` - TCA9554 IO Expander (used for power rails and resets)
  * `0x18` - ES8311 Audio Codec 
  * `0x38` or `0x3D` - FT5x06 capacitive touch controller
  * `0x51` - **PCF85063ATL Real-Time Clock (RTC)** (Powers system clock and persists time)
  * `0x6B` - **QMI8658C 6-Axis Inertial Measurement Unit (IMU)** (Reads Accel & Gyroscope data)
  * `0x34` - **AXP2101 PMIC** (Controls power rails, PEKEY power button presses, and battery/VBUS monitoring)

### 📺 QSPI Display Interface (SPI2 Host)
* **CS (Chip Select)**: `GPIO 12`
* **PCLK (Clock)**: `GPIO 11`
* **DATA0 (D0)**: `GPIO 4`
* **DATA1 (D1)**: `GPIO 5`
* **DATA2 (D2)**: `GPIO 6`
* **DATA3 (D3)**: `GPIO 7`
* **Resolution**: `368 x 448`
* **Display Controller IC**: `SH8601` AMOLED

### 🎵 I2S Audio Bus (Duplex Mono Mode)
* **SCLK (Bit Clock)**: `GPIO 9`
* **MCLK (Master Clock)**: `GPIO 16`
* **LCLK (Word Select / WS)**: `GPIO 45`
* **DOUT (DAC Playback)**: `GPIO 8`
* **DSIN (ADC Recording)**: `GPIO 10`
* **PA_EN (Power Amplifier Enable)**: `GPIO 46`
* **Audio Codec IC**: `ES8311`

### 💾 MicroSD Card Slot (SDMMC Host / 1-Bit mode)
* **CLK (Clock)**: `GPIO 2`
* **CMD (Command)**: `GPIO 1`
* **D0 (Data 0)**: `GPIO 3`

### ⌨️ Early Bootstrap Strap (Force Recovery Input)
* **BOOT Button**: `GPIO 0` (Active Low)

### 🔋 Power Management Unit (AXP2101 PMIC)
* **I2C Address**: `0x34` (Shared on Master I2C bus)
* **Configured Voltage Rails**:
  * `DC1` (External 3.3V VDD - Powers external components and serial console): `3300` mV (Enabled)
  * `DC3` (Main VCC3V3 Rail - Powers ESP32-S3 core, touch panel, and expander): `3300` mV (Enabled)
  * `ALDO3` (Audio Power Amplifier VDD): `3300` mV (Enabled)
  * `BLDO1` (OLED / LCD Panel VDD): `3300` mV (Enabled)
  * `BLDO2` (Audio Codec ES8311 VDD & Mic): `3300` mV (Enabled)
  * `DC2`, `DC4`, `DC5`, `ALDO1`, `ALDO2`, `ALDO4`, `DLDO1`, `DLDO2`, `CPUSLDO`: Disabled (Saves battery power! Unused on this board).

---

## 3. Power-On & Reset Sequencing

Because the AMOLED display panel, backlight drivers, and touch layers are powered via expander-controlled LDOs, the platform **MUST** follow a strict initialization protocol to prevent voltage sags or lockouts:

1. **PMU Setup**: Initialize Master I2C Bus Port 0 (`SDA=15`, `SCL=14`). Probe and configure the **AXP2101 PMIC** at address `0x34` to enable and stabilize all system power rails.
2. **Expander Setup**: Bind the **TCA9554** expander at address `0x20`.
3. **State Clearing**: Clear `EXIO1` (`DSI_PWR_EN`), `EXIO0` (`LCD_RESET`), and `EXIO2` (`TP_RESET`) to `0`. Hold for `100 ms`.
4. **Power-Up**: Drive `EXIO1` (`DSI_PWR_EN`) to `1` (enabling the AMOLED internal power rail). Delay `200 ms` to let the voltage stabilize.
5. **Display Reset Release**: Drive `EXIO0` (`LCD_RESET`) to `1`. Delay `150 ms` to allow the display driver IC startup code to execute.
6. **Touch Reset Release**: Drive `EXIO2` (`TP_RESET`) to `1`. Delay `10 ms`.

All components (kernel splash, recovery interface, settings pane, display, touch panel) are now ready to communicate.

---

## 4. Hardware Sensor & PMU Fuel Gauge Specifications

### 🔋 Battery Charge & Gas Gauge (AXP2101)
* **Battery SoC (State of Charge)**: Read from Register `0xA4` (returns raw percentage `0 - 100`).
* **Battery Voltage**: Read 16-bit word from Registers `0x34` (MSB) and `0x35` (LSB). Scale: `1 mV / LSB`.
* **VBUS / Charging Status**: Read from Power Status Register `0x01` (mask `0x07`).
  * States `0x01` (Pre-charging), `0x02` (Constant Current), and `0x03` (Constant Voltage) indicate active battery charging.

### 🔘 PEKEY Power Button Detection (AXP2101)
* The physical PEKEY on the device operates as a configurable system power button.
* **Interrupt Detection**: Checked by polling IRQ Status Register 2 (`0x41`).
  * **Short Press (Short Click)**: Triggered when Bit 1 is high.
  * **Long Press (Hold)**: Triggered when Bit 0 is high.
  * **IRQ Clearance**: Write a `1` back to the corresponding bit in Register `0x41` (e.g., `0x02` for short press, `0x01` for long press) to clear the active interrupt state.

### ⏰ Real-Time Clock (PCF85063ATL)
* **Register Base**: `0x03` (Seconds register) through `0x09` (Years register).
* **Format**: Binary-Coded Decimal (BCD).
* **Address Map**:
  * `0x03`: Seconds (`00 - 59`) - Bit 7 is the stop flag.
  * `0x04`: Minutes (`00 - 59`)
  * `0x05`: Hours (`00 - 23`)
  * `0x06`: Days (`01 - 31`)
  * `0x07`: Weekdays (`0 - 6`)
  * `0x08`: Months (`01 - 12`)
  * `0x09`: Years (`00 - 99` since 2000)

### 🏃 6-Axis Motion Sensor (QMI8658C)
* **Register Map**:
  * `0x00` - WHO_AM_I (Always returns `0x05`)
  * `0x08` - CTRL7 (Sensor Enable: `0x03` activates both Accel and Gyroscope)
  * `0x35 - 0x3A` - Accelerometer X/Y/Z data registers (16-bit signed, scaled at +/-2g: `16384 LSB/g`)
  * `0x3B - 0x40` - Gyroscope X/Y/Z data registers (16-bit signed, scaled at +/-128dps: `262 LSB/dps`)

### 📟 Capacitive Touch Panel (FT5x06)
* **I2C Address**: `0x38` (Shared on Master I2C bus)
* **Controller Type**: `FT5x06`
* **Resolution**: Bounded and mapped to standard screen coordinates (`368 x 448`)
* **Driver Logic**:
  * Registers `0x02` through `0x06` are read in a single transaction over I2C.
  * `TD_STATUS` (Register `0x02`, mask `0x0F`) yields the active touch point count.
  * Coordinates are parsed from `TOUCH1_XH`/`TOUCH1_XL` and `TOUCH1_YH`/`TOUCH1_YL`.
  * Bounded to standard `368 x 448` layout to ensure perfect interactive keyboard mapping.
  * Registered natively as a standard `LV_INDEV_TYPE_POINTER` pointer device inside the thread-safe LVGL stack.