# GenesisOS: Delta Dynamic UI System Documentation

This document serves as the official technical manual and implementation documentation for **Genesis Delta (The Dynamic UI Module)**. It details the modular architecture, register-based GDK linkage, visual identity parameters, ROM-to-SD auto-extraction, and interactive shell/console input sandboxing.

---

## 1. Architectural Architecture & Decoupling

To enforce partition safety, keep the primary kernel lightweight, and ensure crash isolation, the primary graphical system shell runs as a dynamic, relocatable ELF binary (`genesis-delta`) in a FreeRTOS sandbox on **Core 1**.

```mermaid
sequenceDiagram
    participant K as Genesis Core (Core 0)
    participant L as ELF Loader (Core 1)
    participant D as Genesis Delta (Core 1)
    
    K->>L: Request execution of /sdfs/sys/delta_ui.elf
    L->>L: Map segments in spiral SPIRAM heap
    L->>D: Jump to Entry Point: main(GDK_Ptr, NULL)
    Note over D: GDK table pointer extracted from argc (Register A2)
    D->>K: Calls GDK->get_lvgl_screen_context()
    K-->>D: Returns active screen pointer (lv_obj_t*)
    Note over D: Clears screen & builds glassmorphic UI programmatically
```

### Jump Table Syscall Passing
1. **Register Passing**: The kernel's `elf_loader.c` maps ELF segments, resolves relocation entries, and passes the absolute address of the `GDK` jump table inside the `A2` register (argument 1) to the entry vector:
   ```c
   void (*entry)(const void*) = (void (*)(const void*))ehdr.e_entry;
   entry(GDK);
   ```
2. **C Main Signature Compatibility**: The dynamic ELF entry point uses standard main parameters to bypass `-Werror=main` compiler checks:
   ```c
   int main(int argc, char** argv) {
       GDK = (const genesis_kernel_api_t*)argc;
       if (!GDK) return -1;
       ...
   }
   ```

---

## 2. Integrated Flash Packaging & Self-Healing

The dynamic UI binary is compiled, linked, and bundled directly inside the kernel, creating an unbrickable, self-healing user environment.

```
+-------------------------------------------------------+
|                 16MB Monolithic Flash                  |
+-------------------------------------------------------+
|  Bootloader  |  Part Table  |  Core (Embedding)  | ... |
|   (0x0)      |   (0x8000)   |   (delta_ui.elf)   |     |
+-------------------------------------------------------+
                                  |
                                  v Auto-Extracts on Boot
                         +-----------------+
                         | microSD (/sdfs) |
                         |   delta_ui.elf  |
                         +-----------------+
```

### Self-Healing Extraction Flow
* **embedding**: `genesis-delta/build/genesis-delta.elf` is copied to the kernel component tree and registered in `main/CMakeLists.txt` via `EMBED_FILES "delta_ui.elf"`.
* **boot verification**: Right after mounting the SD card fatfs partition at `/sdfs`, `main.c` executes `check_and_extract_gui_binary()`.
* **size checking**: It checks if `/sdfs/sys/delta_ui.elf` is present. If it is **missing** or **outdated** (size mismatch vs the embedded sector bounds), the kernel automatically extracts the fresh image.
* **unbrickable**: Even if the SD card is formatted or replaced, the operating system regenerates the graphical environment on the very next boot!

---

## 3. Premium Visual Identity & Screen Layout

The user interface implements a stunning dark cosmic glassmorphism aesthetic built entirely programmatically with zero image asset bloat.

```
+-------------------------------------------------------+
|  GenesisOS                   12:15:30            84%🔋 | <-- Glassmorphic Status Bar
+-------------------------------------------------------+
|                                                       |
|                     +-----------+                     |
|                     |  🏠 HOME  |                     |
|                     |           |                     |
|                     |  Welcome  |                     |
|                     |           |                     |
|                     | Uptime:45s|                     |
|                     +-----------+                     |
|                                                       |
+-------------------------------------------------------+
|   [🏠 HOME]    [📂 FILES]   [⚙️ SETTINGS]   [🛸 TERM]  | <-- Touch-Interactive Nav Bar
+-------------------------------------------------------+
```

### Layout Subsystems
1. **Glassmorphic Status Bar (Top)**: Height ~36px. Left-aligned bold brand label. Centered digital clock querying hardware RTC high-res struct via `GDK->rtc_get_time()`. Right-aligned power status checking `GDK->battery_get_status()` to display active voltage, charging symbol `⚡`, or discharging battery state `🔋`.
2. **Bottom Nav Bar (Bottom)**: Height ~54px. Flex layout hosting 4 horizontal buttons (`🏠 HOME`, `📂 FILES`, `⚙️ SETTINGS`, `🛸 TERM`).
3. **Workspace Card (Center)**: Translucent dark dashboard. Tapping any button in the Bottom Nav Bar triggers a smooth transition that changes the border color to match the selected tab's accent color (Neon Cyan, Sleek Gold, Emerald Green, or Hot Pink) and loads the corresponding system module text.

---

## 4. Quiet Touch & Terminal Input Sandboxing

To provide a quiet, responsive developer experience, touch interrupts and character echoing follow strict filtering parameters.

### Silent Touch Panel Drivers
To prevent serial log bloating during scroll and swipe inputs on the capacitive screen, high-frequency touch coordinate print logs are commented out inside `bsp_display.c` (`bsp_touch_read_cb`). Coordinative input passes to LVGL silently.

### On-Screen Keyboard Commit Hook
Clicking the checkmark button on the LVGL On-Screen Keyboard fires an `LV_EVENT_READY` event. The system maps this directly in `bsp_gui.c` to send a newline character `\n` to the input buffer, triggering instant execution of typed commands!

### Selective Echoing Backspace Sandbox
Blind character echoing is disabled in the `vKernelConsoleInterpreterTask` console handler:
* **Selective Echo**: Characters are only echoed back to stdout/terminal output if they are printable keys successfully appended to the active command buffer.
* **Destructive Backspace Constraints**: Pressing backspace (`0x08` or `0x7F`) checks if `buffer_index > 0`. Only then does it decrement the index and print exactly one destructive sequence (`\b \b`).
* **Prompt Protection**: It is **physically impossible** for the user to delete prompt markers `# `, boot logs, or past commands. Backspacing stops exactly at the current cursor start!
* **Workspace Clean**: Erasing the workspace is exclusively triggered by the shell's `clear` command, calling `bsp_gui_terminal_clear()` to restore a clean canvas.