# Genesis OS: Master Design Architecture

## System Philosophy
Genesis OS is a **C-primary, dual-architecture microkernel** explicitly engineered for the ESP32-S3 (Xtensa LX7). It completely rethinks embedded design by treating an MCU like a desktop PC. It prioritizes hardware-level performance, strict memory isolation via multi-core split tasks, and dynamic execution of native Xtensa binaries directly from the SD card.

## The Genesis Ecosystem
The master project is divided into five perfectly aligned sub-projects:

1. **`genesis-core` (The Kernel)**: The heart of the OS. Manages raw hardware orchestration, mounts the `/sdfs` virtual drive, manages the GDK Jump Table, and provides a dual-core isolation architecture (Core 0 for System/UI, Core 1 for the Application Sandbox).
2. **`genesis-boot` (The Root of Trust)**: A custom 2nd-stage ESP-IDF bootloader hook. It secures the boot sequence, injects core branding into the serial line instantly, and hands off execution to the OTA partitions or recovery factory partition based on system state.
3. **`genesis-recovery` (The Safety Net)**: A highly compact, fallback operating system (flashed to the 2MB `factory` partition) designed to execute repairs and install OTA updates without needing a host PC.
4. **`genesis-delta` (The Visual Identity)**: A completely decoupled UI layer. Compiled as a PIE ELF binary and loaded at runtime by `genesis-core`. This allows dynamic theming and UI overhauls by simply replacing a file on the SD card.
5. **`genesis-moons` (The App Ecosystem)**: A dual-pipeline build environment for internal utilities and 3rd-party user applications. "Moons" orbit the core and are pinned to the Core 1 Sandbox to prevent system halts.

## Core Design Patterns
- **Asymmetric Multiprocessing Isolation**: The UI Engine, OS Shell, and IPC Management run securely on Core 0. Apps and utilities as well as 3rd-party binaries including the micropython vm and the C-to-ELF compiler run exclusively on Core 1 in an isolated environment.
- **Dynamic Linkage (GDK)**: A DLL-style Jump Table allows user-space binaries to execute kernel syscalls (like `yield_task`, `file_open`, and `get_lvgl_screen_context`) without static linking.
- **Native Toolchain**: The `xcc700` compiler is embedded directly inside the kernel, allowing true on-device C-to-ELF compilation, finalizing the "Mini-PC" vision.
[]