# Seal Pipeline Tools — Unified Brand Catalog & Documentation Hub

**Live Catalog Portal:** <https://richdaddycruise.github.io/seal-pipeline-tools/>

Pure **Editor-Only** static analysis studios, deterministic/undoable auto-fix engines, live PIE profilers, and headless **SARIF 2.1.0** CI/CD quality gates for **Unreal Engine 5.4 – 5.9** and **Unity 2021.3 LTS – Unity 6**.

- **Zero Runtime Footprint:** `0 Bytes` added to shipped player builds (`"Type": "Editor"` in UE5; `"includePlatforms": ["Editor"]` in Unity).
- **250 Production Static Audit Rules & 57 Safe Auto-Fixes** across 12 specialized tools.
- **366 / 366 Verified Automated Tests:**
  - **8 Unreal Engine 5 Plugins:** Compiled cleanly under official **UE 5.9.0 `RunUAT.bat BuildPlugin -StrictIncludes`** (`0` errors, `0` warnings) with **`199 / 199` passing UE Automation Tests**.
  - **4 Unity Editor Packages:** Compiled cleanly under **Microsoft Roslyn (`csc.exe -langversion:9.0 -warnaserror+`)** (`0` errors, `0` warnings, zero external DLLs) with **`167 / 167` passing executable unit tests**.

## Live Per-Product Documentation & Issue Trackers

### Unreal Engine 5 Suite (UE 5.4 – 5.9)
1. **Preflight Build & Asset Doctor** (`42` rules, `8` fixes, `20/20` tests) — [Docs](https://richdaddycruise.github.io/preflight-build-doctor-docs/) | [Issues](https://github.com/richdaddycruise/preflight-build-doctor-docs/issues)
2. **SchemaTable Pro (UE5)** (`16` rules, `4` fixes, `25/25` tests) — [Docs](https://richdaddycruise.github.io/schematable-pro-docs/) | [Issues](https://github.com/richdaddycruise/schematable-pro-docs/issues)
3. **GAS Inspector & Tag Audit Studio** (`20` rules, `4` fixes, `20/20` tests) — [Docs](https://richdaddycruise.github.io/gas-inspector-studio-docs/) | [Issues](https://github.com/richdaddycruise/gas-inspector-studio-docs/issues)
4. **CommonUI & Enhanced Input Doctor** (`18` rules, `4` fixes, `28/28` tests) — [Docs](https://richdaddycruise.github.io/commonui-input-doctor-docs/) | [Issues](https://github.com/richdaddycruise/commonui-input-doctor-docs/issues)
5. **NetRep & Bandwidth Auditor** (`20` rules, `4` fixes, `25/25` tests) — [Docs](https://richdaddycruise.github.io/netrep-bandwidth-auditor-docs/) | [Issues](https://github.com/richdaddycruise/netrep-bandwidth-auditor-docs/issues)
6. **StateTree & AI Inspector Pro** (`18` rules, `4` fixes, `27/27` tests) — [Docs](https://richdaddycruise.github.io/statetree-inspector-pro-docs/) | [Issues](https://github.com/richdaddycruise/statetree-inspector-pro-docs/issues)
7. **PCG & World Perf Guard** (`18` rules, `4` fixes, `26/26` tests) — [Docs](https://richdaddycruise.github.io/pcg-world-perf-guard-docs/) | [Issues](https://github.com/richdaddycruise/pcg-world-perf-guard-docs/issues)
8. **Polyglot Game Loc Studio (UE5)** (`18` rules, `4` fixes, `28/28` tests) — [Docs](https://richdaddycruise.github.io/polyglot-game-loc-studio-docs/) | [Issues](https://github.com/richdaddycruise/polyglot-game-loc-studio-docs/issues)

### Unity Suite (Unity 2021.3 LTS – Unity 6)
9. **Polyglot Game Loc Studio (Unity)** (`20` rules, `6` fixes, `44/44` tests) — [Docs](https://richdaddycruise.github.io/unity-polyglot-loc-studio-docs/) | [Issues](https://github.com/richdaddycruise/unity-polyglot-loc-studio-docs/issues)
10. **Preflight Build & Asset Doctor (Unity)** (`24` rules, `6` fixes, `44/44` tests) — [Docs](https://richdaddycruise.github.io/unity-preflight-build-doctor-docs/) | [Issues](https://github.com/richdaddycruise/unity-preflight-build-doctor-docs/issues)
11. **SchemaTable Pro (Unity)** (`18` rules, `4` fixes, `40/40` tests) — [Docs](https://richdaddycruise.github.io/unity-schematable-pro-docs/) | [Issues](https://github.com/richdaddycruise/unity-schematable-pro-docs/issues)
12. **Input System & UI Doctor (Unity)** (`18` rules, `5` fixes, `39/39` tests) — [Docs](https://richdaddycruise.github.io/unity-input-ui-doctor-docs/) | [Issues](https://github.com/richdaddycruise/unity-input-ui-doctor-docs/issues)

---
*Note: This public repository hosts only the static documentation catalog hub (`index.html`, `catalog.json`, `.nojekyll`, `README.md`) and contains zero commercial plugin source files.*
