# PLC Studio AI

> **Make software fast again.**  
> Eine ultraschnelle, native Engineering-IDE & lizenzfreie HMI-Plattform für die Industrieautomatisierung – entwickelt für 20+ Jahre Langlebigkeit, herstellerunabhängige Erweiterbarkeit und nahtlose KI-Workflows.

Siehe Diskussions Thread dazu im deutschen SPS-Forum:
https://www.sps-forum.de/threads/comunity-projekt-s7-programmier-tool.122234/
---

## 1. Vision & Grundprinzipien

**PLC Studio AI** ersetzt nicht die herstellerspezifische Hardware-Konfiguration oder Firmware-Compiler, sondern bildet eine rasend schnelle, versions- und herstellerunabhängige Engineering-, KI- und HMI-Schicht davor:

* **AI-First Datenformat:** Statt aufgeblähter, proprietärer XML-Dateien verwaltet **PLC Studio AI** den gesamten Programmcode (`ST/SCL`, `DB`, `UDT` und `KOP/FUP`) in einem maximal kompakten, textbasierten Format – optimiert für geringe Token-Kosten, präzise KI-Codegenerierung und saubere Git-Diffs.
* **Classic-AWL als Zwischenschicht:** KOP- und FUP-Netzwerke werden intern in eine 1:1 an **Step-7-Classic-AWL** angelehnte Textform übersetzt (sofort lesbar für SPS-Programmierer und hochpräzise für LLMs).
* **Pluggable Export- & Sync-Layer:** Austauschbare Konverter-Module übersetzen den abstrakten Syntaxbaum (AST) in das jeweilige Zielsystem:
  * *Modul 1 (Start):* **SimaticML-XML** (für Siemens TIA Portal V16–V21+, inkl. optionaler Openness-CLI-Bridge).
  * *Ausblick:* **PLCopen XML** (für Codesys-basierte Steuerungen) sowie direkte Code-Generatoren für eigene Steuerungshersteller.
* **Lizenzfreie HMI & Online-Diagnose:** Auf Basis der Architektur von **PascalSCADA** und austauschbaren **C-Protokolltreibern** (z. B. `S7commPlus`, `Modbus`, `OPC UA`) entsteht ein gemeinsamer Variablenhaushalt für Live-Debugging und eigene HMI-Masken unter Windows & Linux.
* **Native KI-Integration (Cloud & Lokal):** Eine schlanke, offene REST/JSON-Schnittstelle bindet sowohl Cloud-LLMs als auch lokale Modelle (z. B. via *Ollama* oder *llama.cpp* für Offline-Inbetriebnahmen und Geheimschutz-Projekte) direkt mit automatischem UDT-/DB-Kontext ein.

---

## 2. Tech-Stack & Architektur

Das System folgt dem Prinzip **"Data-Oriented Design"** und trennt Kernlogik, Zielsystem-Exporter, Kommunikations-Treiber, KI-Anbindung und Oberfläche strikt voneinander:

1. **Hauptanwendung & GUI (`Lazarus / Free Pascal LCL`):**
   * Native Kompilierung ohne externe Runtimes (.NET, JVM, Electron) für Windows und Linux.
   * Syntax nahe an **IEC 61131-3 ST / SCL** und **Delphi** – sofort lesbar für Automatisierer.
2. **Protokoll- & Target-Bibliotheken (`C`):**
   * Externe Treiber (z. B. `s7commplus.dll` / `.so`) und zukünftige Target-Compiler werden in reinem C (C11) mit sauberer C-ABI (`cdecl`) entwickelt.
3. **Hersteller-Bridges (optional, isoliert):**
   * Falls eine Hersteller-API eine bestimmte Laufzeitumgebung erzwingt (wie .NET bei TIA Openness), wird diese in ein winziges, austauschbares CLI-Tool (`TiaBridge.exe`) ausgelagert, sodass der Kern von **PLC Studio AI** komplett frei von Runtime-Abhängigkeiten bleibt.

### Verzeichnisstruktur

```text
plc-studio-ai/
├── src/
│   ├── core/                  # Hersteller- & UI-freie Kernlogik (Pascal-Subset)
│   │   ├── uLogicAst.pas      # Flache Datenstrukturen (Records) für Netzwerke
│   │   ├── uAwlParser.pas     # Parser: Classic-AWL <-> AST
│   │   ├── uProjectModel.pas  # Verwaltung von ST/SCL, DBs, UDTs & Tags
│   │   └── exporters/         # Zielsystem-Exporter (AST -> Zielformat)
│   │       └── uSimaticML.pas # Exporter für TIA Portal XML (V16–V21+)
│   ├── ai/                    # KI-Schnittstelle & Kontext-Builder
│   │   └── uLlmClient.pas     # OpenAI-kompatible REST-API (Cloud & Ollama)
│   ├── gui/                   # Lazarus LCL Oberfläche & SynEdit
│   │   ├── fMain.pas/.lfm     # Hauptfenster, Projektbaum, KI/Git-Panel
│   │   └── uLadRenderer.pas   # Schnelles KOP/FUP-Rendering auf TCanvas
│   └── wrappers/              # C-ABI Header-Übersetzungen
│       └── uDriverApi.pas     # Einheitliche Treiber-Schnittstelle für C-DLLs
├── drivers/                   # C-Quellcode für Kommunikations-Treiber
│   └── s7commplus/
├── bridges/                   # Optionale externe CLI-Helfer
│   └── TiaOpennessBridge/
├── docs/                      # Spezifikationen & XML-Referenzen
└── PlcStudioAi.lpi            # Lazarus Projektdatei
```

---

## 3. Coding-Spezifikation (Für Entwickler & KI-Agenten)

Um maximale Geschwindigkeit, 10+ Jahre Wartbarkeit und eine **1:1-Portierbarkeit durch KI-Agenten** zu gewährleisten, nutzt der gesamte Kern (`src/core/`) bewusst ein **abgespecktes, deterministisches Subset von Free Pascal**:

* **Compiler-Modus:** Jede Unit beginnt mit `{$mode objfpc}{$H+}`.
* **Flache Datenstrukturen statt tiefer Vererbung:** Nutze `record` und dynamische Arrays (`array of ...`) statt komplexer Klassenhierarchien oder Interfaces. Flache Records entsprechen 1:1 C-Structs.
* **Prozedurale Logik:** Implementiere Transformationen als klare, zustandslose Funktionen auf diesen Records.
* **Keine Compiler-Magie:** Verzichte im Kern auf Generics, Operator-Overloading, verschachtelte Prozeduren, RTTI und Exceptions zur Flusssteuerung. Nutze explizite Rückgabewerte (`Boolean` / Fehlercodes).
* **Strikte UI- & OS-Trennung:** In `src/core/` sind nur `SysUtils`, `Classes` und `laz2_DOM` / `laz2_XMLRead` / `laz2_XMLWrite` erlaubt.
* **C-ABI an Treibergrenzen:** Alle externen Treiber-Funktionen nutzen `cdecl;` und primitive C-Typen (`Int32`, `UInt32`, `Double`, `PAnsiChar`).

---

## 4. Roadmap

* [ ] **Phase 1 (Core, Classic-AWL & erster Exporter):**
  * [ ] Spezifikation des Classic-AWL-Dialekts für KOP/FUP-Netzwerke (`docs/AWL_SPEC.md`).
  * [ ] `uLogicAst.pas`, `uAwlParser.pas` & erster Exporter `uSimaticML.pas`.
  * [ ] Lazarus-Editor (`SynEdit`) für ST/SCL, DBs, UDTs und Classic-AWL.
* [ ] **Phase 2 (Treiber-API & Lizenzfreie HMI):**
  * [ ] Einheitliche C-Treiber-API (`uDriverApi.pas`) + erster Treiber (`s7commplus`).
  * [ ] Integration der Tag-Engine & HMI-Komponenten (angelehnt an PascalSCADA).
* [ ] **Phase 3 (Native AI & Multi-Target):**
  * [ ] Integrierter KI-Assistent (`uLlmClient.pas` für lokale Modelle via Ollama & Cloud-APIs) mit automatischer Syntax-Prüfung über `uAwlParser`.
  * [ ] Erweiterung um **PLCopen XML** (Codesys-Ökosystem) und weitere Treiber (Modbus TCP, OPC UA).

---

## 5. Mitmachen (Contributing)

Beiträge aus der Community (Lazarus/Delphi, C-Protokolle, XML-Testing, KI-Workflows) sind herzlich willkommen!  
Bitte halte dich bei Pull Requests im `src/core/`-Verzeichnis strikt an die oben genannte **Coding-Spezifikation**, damit die Codebasis schlank, schnell und für KI-Agenten leicht analysierbar bleibt.
