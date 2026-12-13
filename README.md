# SEPSim for Windows (Accumulator Architecture)
<img width="1536" height="915" alt="Screenshot 2026-12-13 152321" src="https://github.com/user-attachments/assets/e7f9e6f1-7e52-442f-ac54-918e43344278" />

A native Windows 10 / 11 (.NET 8 WPF) re-implementation of **SEPSim** (*Simulator for Students' Experimental Processor*, originally from The Open University of Sri Lanka) — no VirtualBox, Windows XP, or ModelSim required.

---

## 🚀 Download

Download the latest portable release executable (`SEPSim.exe`):
* **Latest Release**: [Download Latest Release](https://github.com/mtm-zakir/SEP-Simulator-Releases/releases/latest)
* **All Releases**: [GitHub Releases Page](https://github.com/mtm-zakir/SEP-Simulator-Releases/releases)

---

## ✨ Key Features

- **Interactive Animated Datapath** (based on `SEPSimBe/Accumulator.jpg`):
  - **Red** highlight when a register or memory location changes in the current clock cycle.
  - **Amber** highlight for components participating in the current cycle.
  - **Animated orange** data paths showing values moving across the bus and between units.
  - **Green** asserted control lines with live `1` / `ALU_op` badges.
  - Hover tooltips on every component showing its role and current binary value.
- **Workflow & Micro-Operation Guide**:
  - Live phase chips (`1 Fetch` → `2 Decode` → `3 Get operand` → `4 Execute` → `5 Write back`).
  - Large RTL statement (e.g. `MAR ← PC`, `ACC ← ACC + B`), plain-English explanation, and full step list for the current instruction.
- **Simulation Modes**:
  - `RTL (1 clock)` — single-step one clock cycle at a time (`F10`).
  - `IL (instruction)` — single-step one complete instruction.
  - `IL - Slow Motion` — animate an instruction clock-by-clock at the chosen speed.
  - `Run (F5)` / `Pause (F6)` with adjustable speed slider.
- **Program Editor & Assembler**:
  - 6 built-in sample programs (addition, `looz` loop, status flags tour, `call`/`ret` subroutines, addressing modes, `mul`/`div`).
  - Supports labels, `.org`, `.data`/`.word`, `.equ`, `//` comments, and `.prg` / `.mem` files.
  - **Check** syntax and **Build & Load (`F7`)** with clickable error list and live **Listing** view.
- **Inspect & Edit State**:
  - **Registers**, **Memory**, **Buses**, and **Custom** tabs with live change highlights.
  - Click any editable register, flag, bus, or memory word to modify it in Hex (16), Decimal (10), or Binary (2).
- **Portable Single-File Executable**: Self-contained `SEPSim.exe` for Windows 10/11 — no `.dll` files or `.NET` runtime installation required on student PCs.

---

## 📝 Changelog

### v1.0
- Initial public release of SEPSim for Windows (Accumulator Architecture).
- Cycle-accurate Accumulator processor with interactive animated datapath and hover tooltips.
- Live Workflow & Micro-Operation Guide with phase chips and RTL explanations.
- `RTL (1 clock)`, `IL (instruction)`, `IL - Slow Motion`, and `Run`/`Pause` simulation modes.
- Built-in two-pass assembler, `.prg`/`.mem` support, live listing view, and 6 sample programs.
- Live state inspection and inline editing for Registers, Memory, Buses, and Custom views in Hex, Decimal, and Binary.

---

## 🛡️ Windows Defender SmartScreen Note

If Windows displays the blue **"Windows protected your PC"** popup when launching the executable:

### Option 1: Right-Click Properties (Easiest)
1. Right-click `SEPSim.exe` and select **Properties**.
2. At the bottom of the **General** tab, check the **Unblock** box.
3. Click **Apply** & **OK**, then run the application.

### Option 2: PowerShell Unblock
Open PowerShell in the folder where the `.exe` is located and run:
```powershell
Unblock-File .\SEPSim.exe
```

### Option 3: Run Anyway
Click **More info** on the SmartScreen dialog, then click **Run anyway**.

---

## 🖥️ System Requirements

- **Operating System**: Windows 10 / Windows 11 (64-bit)
- **Architecture**: x64
- **Runtime**: None required for the standalone portable `SEPSim.exe`

---

## 👤 Developer

Developed with ❤️ by **M.T.M. Zakir** — Software Engineering Student, The Open University of Sri Lanka (OUSL).  
LinkedIn: [mtm-zakir](https://www.linkedin.com/in/mtm-zakir)

Copyright © 2026 M.T.M. Zakir
