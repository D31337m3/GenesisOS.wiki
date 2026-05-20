# 🛸 GenesisOS: Intelligent Multi-Stage OTA Upgrade Blueprint

This document establishes the architecture for an **Intelligent, Deterministic, and Fail-Safe OTA Upgrade Orchestration Engine** for GenesisOS. 

Instead of monolithic flashing or naive binary updates, this engine uses a **Dependency-Linked Manifest Handshake** to dynamically determine which components need updates, stage them safely, and eliminate intermediate bricking risks.

---

## 📐 1. Architecture Overview

To achieve absolute determinism and fail-safety, the components operate under a mutual verification system:

```mermaid
graph TD
    Server[Update Server] -->|Hosts| Manifest[ota_manifest.json]
    Server -->|Hosts| Binaries[bootloader.bin / core.bin / recovery.bin]
    
    Device[GenesisOS Device] -->|1. Fetch Handshake| Manifest
    Device -->|2. Query Local Versions| Versions[ESP-IDF App Headers / Flash Digests]
    
    Versions -->|Compare & Resolve| Engine[Deterministic Dependency Engine]
    
    Engine -->|Core Update| OTA0[Flash directly to ota_0]
    Engine -->|Recovery Update| SDStage[Stage recovery.bin to SD /sdfs]
    Engine -->|Bootloader Update| FlashBL[Flash to 0x0 with strict verification]
    
    SDStage -->|Next Boot| CoreFlash[Core OS Flashes recovery partition]
```

### The "Dynamic Update Handshake" Rules:
1. **Core OS** can update **Core** (via Recovery handoff) and **Recovery** (safely, since Core runs from `ota_0` and recovery is inactive at `0xC20000`).
2. **Recovery OS** can update **Core** (safely, since Recovery runs from `0xC20000` and Core is inactive at `ota_0`) and the **Bootloader** (safely, since the bootloader is only executed at cold startup).
3. **Mutual Handoff (The Staging Rule)**: Recovery *cannot* safely flash its own active partition (`recovery` at `0xC20000`). If a Recovery update is needed, Recovery stages `recovery_pending.bin` on the SD card (`/sdfs`). On the next boot, **Core OS** flashes it to `0xC20000` and clears the staging file.

---

## 📋 2. The Cloud Manifest Schema (`ota_manifest.json`)

The update server hosts a single lightweight, cryptographically signed JSON file containing the component versions, sizes, hashes, and minimum compatibility requirements:

```json
{
  "build_number": 48,
  "timestamp": "2026-05-18T12:00:00Z",
  "components": {
    "bootloader": {
      "version": 3,
      "sha256": "bf4c9d72a...",
      "size": 21088,
      "url": "https://github.com/d31337m3/kernel/ota/bootloader.bin"
    },
    "core": {
      "version": 48,
      "sha256": "3a910ec88...",
      "size": 1500288,
      "url": "https://github.com/d31337m3/kernel/ota/core.bin",
      "min_recovery_version": 16
    },
    "recovery": {
      "version": 16,
      "sha256": "7c8e9d0a1...",
      "size": 1204288,
      "url": "https://github.com/d31337m3/kernel/ota/recovery.bin",
      "min_bootloader_version": 2
    }
  }
}
```

---

## ⚙️ 3. Execution Pipeline (The Deterministic Engine)

The resolution logic runs inside the recovery task on boot:

### Step 1: Query Local Versions
1. **Core OS Version**: Read using `esp_ota_get_partition_description()` on the `ota_0` partition to extract the standard `esp_app_desc_t` header (which includes the project version).
2. **Recovery OS Version**: Read directly using `esp_app_get_description()` on the currently executing recovery partition.
3. **Bootloader Version**: Read from a dedicated NVS variable (e.g. `sys.bl_ver`) or calculated by generating a SHA-256 digest of the flash region `0x0` to `0x8000` and comparing it to the known manifest digest.

### Step 2: Resolve Dependencies
The upgrade solver processes dependencies in order of execution priority:

```c
typedef struct {
    bool update_bootloader;
    bool update_recovery;
    bool update_core;
    char bl_url[128];
    char rec_url[128];
    char core_url[128];
} ota_plan_t;

ota_plan_t resolve_ota_dependencies(manifest_t server, local_versions_t local) {
    ota_plan_t plan = {0};

    // 1. Core upgrade check
    if (server.core.version > local.core.version) {
        plan.update_core = true;
        strcpy(plan.core_url, server.core.url);
        
        // Dependency Check: Core requires a minimum Recovery version!
        if (server.core.min_recovery_version > local.recovery.version) {
            plan.update_recovery = true;
            strcpy(plan.rec_url, server.recovery.url);
        }
    }

    // 2. Recovery upgrade check
    if (server.recovery.version > local.recovery.version) {
        plan.update_recovery = true;
        strcpy(plan.rec_url, server.recovery.url);
        
        // Dependency Check: Recovery requires a minimum Bootloader version!
        if (server.recovery.min_bootloader_version > local.bootloader.version) {
            plan.update_bootloader = true;
            strcpy(plan.bl_url, server.bootloader.url);
        }
    }

    // 3. Direct Bootloader upgrade check
    if (server.bootloader.version > local.bootloader.version) {
        plan.update_bootloader = true;
        strcpy(plan.bl_url, server.bootloader.url);
    }

    return plan;
}
```

---

## 🛡️ 4. Safe Component Flashing Procedures

### A. Core OTA Flashing (Fast & Safe)
* **API**: `esp_ota_begin()`, `esp_ota_write()`, `esp_ota_end()`
* **Slot**: Programmed directly to `ota_0` or `ota_1`.
* **Fail-safe**: Fully isolated; does not affect the active running recovery console.

### B. Recovery Partition Upgrade (Staged Handoff)
1. **Download & Stage**: Recovery downloads `recovery.bin` from `rec_url` and saves it to `/sdfs/recovery_pending.bin` on the microSD card.
2. **Register Flag**: Recovery sets a boolean flag in NVS (`sys.update_rec = 1`).
3. **Core Handoff Execution**: Upon reboot into **Core OS**, the core boot routine detects the NVS flag, mounts the SD card, reads `/sdfs/recovery_pending.bin`, erases the inactive `recovery` partition (`0xC20000`), streams the binary into the partition, clears the NVS flag, and deletes the staged file.
4. **Resiliency**: The recovery app remains fully untouched until the Core OS successfully flashes and verifies it!

### C. Bootloader Partition Upgrade (Extreme Case)
* **Sector**: Physical sector `0x0` to `0x8000`.
* **API**: Bypasses the OTA API, calling the SPI Flash Controller directly via `esp_flash_erase()` and `esp_flash_write()`.
* **Verification Block**: 
  1. Write the bootloader to a temporary flash block or keep it fully buffered in PSRAM.
  2. Perform a sector erase of `0x0` to `0x8000` under disabled interrupts (`taskENTER_CRITICAL()`) to prevent instruction bus clashes.
  3. Write the new binary.
  4. Perform an instant hardware SHA-256 digest validation over the written area before completing.

---

## 🌟 5. Benefits of this Blueprint

* **Minimum Network Payload**: If only Core is updated, only the ~1.5MB core file is downloaded. The ~1.2MB recovery and ~25KB bootloader are skipped, saving power, time, and server bandwidth.
* **Deterministic Compatibility**: Solves the risk of a new Core OS crashing because of an outdated, incompatible recovery version, or an outdated bootloader failing to initialize custom clock/PSRAM setups.
* **Unbrickable Design**: Eliminates all physical recursive self-erasing crash vectors by implementing the **SD-Card Staging Handoff** mechanism.