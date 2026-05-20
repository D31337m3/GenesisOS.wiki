# Genesis Moons: Technical Specifications

## Dual Compiler Pipeline Architecture
The Moon ecosystem strictly supports two distinct build tracks for applications:

1. **IDF-Compiled Pipeline (Heavyweight)**
   - **Target**: Internally developed Genesis OS apps and heavy system utilities.
   - **Mechanism**: Compiled using the full `ESP-IDF` toolchain, allowing developers to pull in complex IDF components.
   - **Output**: Positionless, relocatable `.elf` binaries (`-fPIE`).

2. **xcc700-Compiled Pipeline (Lightweight)**
   - **Target**: 3rd-party user apps and rapid internal testing scripts.
   - **Mechanism**: Compiled using the standalone `xtensa-esp32s3-elf-gcc` (`xcc700`) cross-compiler without the overhead of the IDF build system.
   - **Output**: Bare-metal PIE ELF binaries relying entirely on the Kernel API Jump Table.

## Execution Environment
- **Core Affinity**: Hard-pinned to Core 1 (Sandbox).
- **Loader Interface**: Loaded via `genesis-core`'s `ipc_get_pending_request()` IPC manager loop.

## Storage & File Systems
- Binaries are loaded exclusively from the Extended SD Card Storage (`/sdfs/apps/` or `/sdfs/sys/`).
- Moons must rely on the kernel's `storage_sdmmc` virtualized APIs.

## API Boundaries
- Direct peripheral access is hardware-faulted. 
- LVGL UI manipulation must be requested via IPC to `genesis-delta`, ensuring Core 1 apps do not corrupt Core 0's display frame buffer.