# 📟 GenesisOS

[![Build Status](https://img.shields.io/badge/Build-b16_Stable-cyan.svg?style=for-the-badge&logo=github)](https://github.com/)
[![Platform](https://img.shields.io/badge/Platform-ESP32--S3-orange.svg?style=for-the-badge&logo=espressif)](https://www.espressif.com/)
[![Language](https://img.shields.io/badge/Language-C99-blue.svg?style=for-the-badge&logo=c)](https://en.wikipedia.org/wiki/C99)
[![UI Engine](https://img.shields.io/badge/UI_Engine-LVGL_v8-purple.svg?style=for-the-badge&logo=lvgl)](https://lvgl.io/)

**GenesisOS** is a C-primary, dual-architecture microkernel explicitly engineered for the **ESP32-S3** (Waveshare 1.Touch-AMOLED-1.8). It completely rethinks embedded design by treating an MCU like a desktop PC, prioritizing hardware-level performance, strict memory isolation via multi-core split tasks, and dynamic execution of native Xtensa binaries directly from the SD card.

---

## 📟 1. Core Design Philosophy & Patterns

GenesisOS is structured around three foundational architectural design patterns:

* **⚡ Asymmetric Multiprocessing (AMP) Isolation**: To ensure complete system stability, the scheduler pins critical kernel services—the thread-safe **LVGL UI Stack**, System Shell, and I2C Power Management—strictly to **Core 0**. 3rd-party user applications run exclusively on **Core 1** inside an isolated sandbox, preventing user-space crashes from hanging the core OS.
* **🪐 Dynamic Linkage (GDK Jump Table)**: Dynamic binaries loaded at runtime execute system-level operations via the **Genesis Developer Kit (GDK) Jump Table**. This is a DLL-style interface mapping kernel functions dynamically at run-time, allowing lightweight user-space apps to make kernel calls (like `yield_task`, `file_open`, `log_message`, and direct screen/touch pointer mapping) without being statically compiled against the kernel.
* **🛠️ Native Toolchain (`xcc700`)**: Features the fully embedded `xcc700` C compiler directly inside the kernel, allowing true on-device C-to-ELF compilation and completing the "Mini-PC" standalone development vision.

---

## 🪐 2. The Genesis Ecosystem (Subprojects)

The monolithic operating system is divided into five perfectly aligned subprojects:

```mermaid
graph TD
    Root[GenesisOS Root]
    Root -->|Kernel & Syscalls| Core[genesis-core]
    Root -->|2nd-Stage Bootloader| Boot[genesis-boot]
    Root -->|Factory OTA Fallback| Recovery[genesis-recovery]
    Root -->|Dynamic GUI Layer| Delta[genesis-delta]
    Root -->|Dynamic App Ecosystem| Moons[genesis-moons]
```

1. **[genesis-core](file:///home/d31337m3/kernel/genesis-core) (The Kernel)**: The heart of the OS. Manages raw hardware orchestration, mounts the `/sdfs` virtual FatFS microSD card, houses the GDK jump table, and establishes the dual-core task isolation boundary.
2. **[genesis-boot](file:///home/d31337m3/kernel/genesis-boot) (The Root of Trust)**: A custom 2nd-stage ESP-IDF bootloader hook. It secures the boot sequence, injects core branding into the serial line instantly upon hardware start, and routes control to either the active OTA partition or the recovery factory partition.
3. **[genesis-recovery](file:///home/d31337m3/kernel/genesis-recovery) (The Safety Net)**: A highly compact, fallback operating system flashed to a protected 2MB `factory` partition, designed to execute diagnostics, repairs, and install OTA updates without needing a host PC.
4. **[genesis-delta](file:///home/d31337m3/kernel/genesis-delta) (The Visual Identity)**: A completely decoupled graphical shell layer, compiled as a relocatable PIE ELF binary and loaded dynamically at runtime by the core, enabling on-the-fly theming updates directly from the SD card.
5. **[genesis-moons](file:///home/d31337m3/kernel/genesis-moons) (The App Ecosystem)**: A dual-pipeline build environment for internal system utilities and 3rd-party user applications orbiting the core.

---

## 🎬 3. System Boot Sequence

When the Waveshare ESP32-S3 touch hardware powers on, it follows a strict bootstrap pipeline:

1. **2nd-Stage Bootloader (`genesis-boot`)**: Sanity checks low-level hardware registers, prints the boot console banner over UART, scans partition tables, and yields control to the active OTA partition (`ota_0`).
2. **Kernel Power & Rail Setup (`genesis-core`)**: Establishes the Master I2C bus, initializes the AXP2101 PMIC voltage rails, binds the TCA9554 IO expander, releases hardware display and touch reset pins in a timed sequence, and mounts the `/sdfs` microSD card.
3. **Shell & Graphic Initialization**: Instantiates the thread-safe **LVGL UI Stack** and starts the **Kernel Console Interpreter Task** on Core 0, loading the custom Neon Cosmic Dark console and keyboard on the AMOLED screen.

---

## ⌨️ 4. Interactive Shell Commands

The system shell features a highly robust POSIX/FATFS-backed command interpreter:

| Command | Arguments | Description |
| --- | --- | --- |
| **`ls`** | `[path]` | List files and entry metadata in a directory (defaults to `/sdfs` root). |
| **`cat`** | `<file>` | Read and stream text file content to standard output. |
| **`echo`** | `<text> [> f]` | Display text or write/append (`>` or `>>`) directly to files. |
| **`touch`** | `<file>` | Create a new empty file. |
| **`mkdir`** | `<dir>` | Create a new subdirectory. |
| **`rm`** | `<file>` | Remove a target file or empty directory. |
| **`mv`** | `<src> <dest>` | Rename or move a file. |
| **`cp`** | `<src> <dest>` | Copy a file with efficient 512-byte buffered streaming. |
| **`ps`** | *None* | View active FreeRTOS task names, priorities, states, and stack watermarks. |
| **`uptime`** | *None* | Prints the duration since the CPU was powered on. |
| **`reboot`** | *None* | Triggers an immediate CPU soft reset (`esp_restart`). |
| **`uname`** | *None* | Print kernel version and platform metadata. |
| **`df`** | *None* | Show partition storage and system Heap memory (Internal vs PSRAM). |
| **`clear`** | *None* | Clears standard serial output and AMOLED display terminal. |
| **`gui`** | *None* | Exits command console and loads full graphical window manager. |
| **`xcc`** | `<src> <out>` | Invokes native compiler to build dynamic C source. |
| **`run`** | `<bin>` | Runs a dynamic relocatable ELF app in the Core 1 sandbox. |
| **`loadbin`** | `<bin>` | Legacy binary loader routing raw binaries to Core 1. |

---

## 🛠️ 5. Build Logistics & Installation

### Compilation Pipeline
The entire monolithic OS is managed by a top-level master build script. It sequentially compiles the bootloader, core, and recovery environments, manages incremental build numbers via a hidden `.build_number` register, and packages them into a single monolithic factory binary:
```bash
./master_build.sh
```
*Output image located at*: [genesis-binaries/](file:///home/d31337m3/kernel/genesis-binaries/) (e.g., `b16_factory_flash.bin`).

### Flashing the Target
Flash the packaged factory binary directly to your target board at offset `0x0` using `esptool.py`:
```bash
esptool.py --chip esp32s3 -p <PORT> -b 2000000 --before default_reset --after hard_reset write_flash 0x0 genesis-binaries/b16_factory_flash.bin
```

---

## 📟 6. Hardware Pin Mapping Matrix

| Subsystem | Peripheral | GPIO Allocation | Details |
| --- | --- | --- | --- |
| **I2C Bus 0** | TCA9554 / PMU / Touch / RTC | `SDA=15`, `SCL=14` | Shared Master I2C Bus @ 100kHz |
| **QSPI AMOLED**| SH8601 AMOLED Panel | `4`, `5`, `6`, `7`, `11`, `12` | QSPI SPI2 Host, 368 x 448 pixels |
| **Touchscreen**| FT5x06 Capacitive Touch | `INT=21` (I2C address `0x38`) | Auto-scaled pointer coordinates |
| **SDMMC VFS**  | MicroSD Card Slot | `CLK=2`, `CMD=1`, `D0=3` | Native FatFS mount point at `/sdfs` |
| **I2S Audio**  | ES8311 Codec / Amplifier | `8`, `9`, `10`, `16`, `45`, `46` | Full Duplex Mono playback & recording |

---

## 🎯 7. System Development Roadmap

* **Phase 6: Compiler Completion (ACTIVE)**: Full Lexer/Parser integration for `xcc700` and opcode generation for Xtensa LX7 assembly.
* **Phase 7: GUI & Window Manager (STABLE)**: Completed thread-safe LVGL graphical shell, FT5x06 capacitive touch, and AMOLED Neon Console in Build **b16**.
* **Phase 8: Multimedia & Connectivity**: Implementing onboard I2S audio amplifier playback and sandboxed WiFi/BLE network services.
