# AI & Contributor Coding Guidelines

This file serves as the strict architectural specification for human contributors and AI coding agents (Claude, GPT, Cursor, Windsurf, Copilot) working on **PLC Studio AI**.

## 1. Core Philosophy: "Make Software Fast Again"

* **Zero Bloat:** No external runtimes (.NET, JVM, Electron, Node.js) in the main application.
* **20+ Years Longevity:** Write clean, explicit code that compiles without modification for decades.
* **Data-Oriented Design:** Separate flat data structures (`Records`) from procedural transformations and UI rendering.

---

## 2. Free Pascal / Lazarus Rules (`src/core/`)

### Why a Minimalist Pascal Subset? (Future-Proof AI Portability)
All units inside `src/core/` **must strictly adhere to a minimal, deterministic, C-like subset of Free Pascal**.  
**Reason:** This architecture ensures that the entire core engine remains trivial for AI agents to analyze, verify, and **port 1:1 to other modern, lightweight, runtime-free languages (such as C11, Odin, Zig, or Rust)** in the future without having to untangle complex OOP hierarchies or compiler-specific magic. Do **not** introduce advanced Pascal language features for convenience.

1. **Compiler Directive:** Every `.pas` file must start with:
   ```pascal
   {\(mode objfpc}{\)H+}
   ```
2. **Flat Records over Deep Class Hierarchies:**
   * Do **not** use OOP inheritance, interfaces, or abstract base classes in `src/core/`.
   * Represent AST nodes, networks, blocks, and tags using plain `record` types and dynamic arrays (`array of ...`) that map 1:1 to C structs.
3. **Procedural Transformations:**
   * Write stateless functions/procedures operating on records (e.g., `function ParseStlNetwork(const ASource: string; out ANet: TNetworkRec): Boolean;`).
4. **Forbidden Language Features in `src/core/`:**
   * No Generics (`specialize TList<...>`). Use typed `array of TMyRec`.
   * No Operator Overloading.
   * No Nested Procedures/Functions.
   * No RTTI magic or Exceptions for normal control flow (return `Boolean` or an error enum/code instead).
5. **Strict Dependency Isolation:**
   * `src/core/` must **never** import LCL GUI units (`Forms`, `Controls`, `Graphics`, `Dialogs`) or OS-specific units (`Windows`, `ShellApi`, `Unix`).
   * Allowed units in `src/core/`: `SysUtils`, `Classes`, `laz2_DOM`, `laz2_XMLRead`, `laz2_XMLWrite`.
6. **Naming Conventions:**
   * Types start with `T`, records end with `Rec` (e.g., `TNetworkRec`, `TInstructionRec`).
   * Function/procedure parameters start with `A` (e.g., `ANetwork`, `AFileName`).
   * Enum values use a short prefix (e.g., `opAnd`, `opOr`, `opAssign`).

---

## 3. C Driver & ABI Rules (`drivers/` & `src/wrappers/`)

* All protocol drivers (such as `s7commplus`) should/must be written in standard **C11**.
* Exported functions must use the **`cdecl`** calling convention.
* Never pass Pascal `string` types or dynamic arrays across DLL/SO boundaries. Use `PAnsiChar`, `Int32`, `UInt32`, `Double`, and pointers to `packed record` structs.

---

## 4. GUI Rules (`src/gui/`)

* Keep `src/gui/` as thin as possible. All parsing, validation, and XML generation must live in `src/core/`.
* Use standard Lazarus LCL components and `SynEdit` so the application compiles natively on both **Windows** and **Linux (GTK2/GTK3/Qt5/Qt6)**.
