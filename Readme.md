# PLC Studio AI - under construction!

> **Make software fast again.**  
> An ultra-fast, native engineering IDE & license-free HMI platform for industrial automation – built for 20+ years of longevity, vendor-independent extensibility, and seamless AI workflows.

See the discussion thread in the German PLC forum (SPS-Forum):  
https://www.sps-forum.de/threads/comunity-projekt-s7-programmier-tool.122234/

---

## 1. Vision & Core Principles

**PLC Studio AI** does not replace vendor-specific hardware configuration or firmware compilers. Instead, it provides a blazingly fast, version- and vendor-independent engineering, AI, and HMI layer on top:

* **AI-First Data Format:** Instead of bloated, proprietary XML files, **PLC Studio AI** manages all program code (`ST/SCL`, `DB`, `UDT`, and `LAD/FBD`) in a maximally compact, text-based format – optimized for low token costs, accurate AI code generation, and clean Git diffs.
* **Classic STL (AWL) as an Intermediate Layer:** Ladder (`LAD`) and Function Block Diagram (`FBD`) networks are internally translated into a compact text representation modeled 1:1 after **Step 7 Classic STL (AWL)** – immediately readable by PLC programmers and highly accurate for LLMs.
* **Pluggable Export & Sync Layer:** Interchangeable converter modules translate the Abstract Syntax Tree (AST) into the respective target system:
  * *Module 1 (Initial):* **SimaticML XML** (for Siemens TIA Portal V16–V21+, including an optional Openness CLI bridge).
  * *Outlook:* **PLCopen XML** (for Codesys-based controllers) as well as direct code generators for custom PLC manufacturers.
* **License-Free HMI & Online Diagnostics:** Building upon the architecture of **PascalSCADA** and interchangeable **C protocol drivers** (e.g., `S7commPlus`, `Modbus`, `OPC UA`), it provides a unified tag database for live debugging and custom HMI screens on Windows & Linux.
* **Native AI Integration (Cloud & Local):** A lightweight, open REST/JSON interface connects both cloud LLMs and local models (e.g., via *Ollama* or *llama.cpp* for offline commissioning and NDA/air-gapped projects) directly with automatic UDT/DB context injection.

---

## 2. Tech Stack & Architecture

The system follows the principles of **"Data-Oriented Design"** and strictly separates core logic, target exporters, communication drivers, AI integration, and the user interface:

1. **Main Application & GUI (`Lazarus / Free Pascal LCL`):**
   * Native compilation with zero external runtimes (.NET, JVM, Electron) for Windows and Linux.
   * Syntax close to **IEC 61131-3 ST / SCL** and **Delphi** – immediately readable by automation engineers.
2. **Protocol & Target Libraries (`C`):**
   * External drivers (e.g., `s7commplus.dll` / `.so`) and future target compilers are developed in pure C (C11) with a clean C-ABI (`cdecl`).
3. **Vendor Bridges (Optional, Isolated):**
   * If a vendor API enforces a specific runtime environment (such as .NET for TIA Openness), it is isolated into a tiny, replaceable CLI helper (`TiaBridge.exe`), keeping the core of **PLC Studio AI** completely free of runtime dependencies.

### Directory Structure

```text
plc-studio-ai/
├── src/
│   ├── core/                  # Vendor- & UI-free core logic (Pascal subset)
│   │   ├── uLogicAst.pas      # Flat data structures (Records) for networks
│   │   ├── uAwlParser.pas     # Parser: Classic STL (AWL) <-> AST
│   │   ├── uProjectModel.pas  # Management of ST/SCL, DBs, UDTs & tags
│   │   └── exporters/         # Target system exporters (AST -> target format)
│   │       └── uSimaticML.pas # Exporter for TIA Portal XML (V16–V21+)
│   ├── ai/                    # AI interface & context builder
│   │   └── uLlmClient.pas     # OpenAI-compatible REST API (Cloud & Ollama)
│   ├── gui/                   # Lazarus LCL UI & SynEdit
│   │   ├── fMain.pas/.lfm     # Main window, project tree, AI/Git panel
│   │   └── uLadRenderer.pas   # Fast LAD/FBD rendering on TCanvas
│   └── wrappers/              # C-ABI header translations
│       └── uDriverApi.pas     # Unified driver interface for C DLLs
├── drivers/                   # C source code for communication drivers
│   └── s7commplus/
├── bridges/                   # Optional external CLI helpers
│   └── TiaOpennessBridge/
├── docs/                      # Specifications & XML references
└── PlcStudioAi.lpi            # Lazarus project file
```

---

## 3. Coding Specification (For Developers & AI Agents)

To guarantee maximum speed, 20+ years of maintainability, and **1:1 portability by AI agents** (e.g., to C, Odin, or Rust), the entire core (`src/core/`) intentionally uses a **stripped-down, deterministic subset of Free Pascal**:

* **Compiler Mode:** Every unit starts with `{$mode objfpc}{$H+}`.
* **Flat Data Structures over Deep Inheritance:** Use `record` and dynamic arrays (`array of ...`) instead of complex class hierarchies or interfaces. Flat records map 1:1 to C structs.
* **Procedural Logic:** Implement transformations as clear, stateless functions operating on these records.
* **No Compiler Magic:** Avoid generics, operator overloading, nested procedures, RTTI, and exceptions for control flow in the core. Use explicit return values (`Boolean` / error codes).
* **Strict UI & OS Separation:** Inside `src/core/`, only `SysUtils`, `Classes`, and `laz2_DOM` / `laz2_XMLRead` / `laz2_XMLWrite` are permitted.
* **C-ABI at Driver Boundaries:** All external driver functions use `cdecl;` and primitive C types (`Int32`, `UInt32`, `Double`, `PAnsiChar`).

---

## 4. Roadmap

* [ ] **Phase 1 (Core, Classic STL & First Exporter):**
  * [ ] Specification of the Classic STL (AWL) dialect for LAD/FBD networks (`docs/AWL_SPEC.md`).
  * [ ] `uLogicAst.pas`, `uAwlParser.pas` & first exporter `uSimaticML.pas`.
  * [ ] Lazarus editor (`SynEdit`) for ST/SCL, DBs, UDTs, and Classic STL.
* [ ] **Phase 2 (Driver API & License-Free HMI):**
  * [ ] Unified C driver API (`uDriverApi.pas`) + first driver (`s7commplus`).
  * [ ] Integration of the tag engine & HMI components (inspired by PascalSCADA).
* [ ] **Phase 3 (Native AI & Multi-Target):**
  * [ ] Integrated AI assistant (`uLlmClient.pas` for local models via Ollama & cloud APIs) with automatic syntax validation via `uAwlParser`.
  * [ ] Expansion to **PLCopen XML** (Codesys ecosystem) and additional drivers (Modbus TCP, OPC UA).

---

## 5. Contributing

Contributions from the community (Lazarus/Delphi, C protocols, XML testing, AI workflows) are warmly welcome!  
When submitting Pull Requests inside the `src/core/` directory, please adhere strictly to the **Coding Specification** above so the codebase remains lean, fast, and easily analyzable by AI tools.
