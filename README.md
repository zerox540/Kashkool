# Kashkool (كشكول)

**Kashkool (كشكول)** is a local-first digital copybook, infinite whiteboard, and AI study studio built with React, TypeScript, and a Rust/WebAssembly ink engine — available across Web, Linux (`.deb`), Windows (`.exe`), and Android (`.apk`).

> **كشكول (Kashkool)** — كشكول رقمي وسبورة ذكية محلية للمذاكرة والكتابة باليد، مزودة بأدوات هندسية تفاعلية، وتحويل خط اليد إلى نص، وبطاقات مراجعة ذكية، ومؤقت مذاكرة ومطبخ افتراضي، ومساعد ذكاء اصطناعي يعمل على الويب وويندوز ولينكس وأندرويد.

---

## Features

- **High-Precision Ink & Connected Dock**
  - Pressure-aware drawing powered by Rust/WASM (`Fountain`, `Ballpoint`, `Pencil`, `Brush`, `Technical`, and `Chisel Highlighter`).
  - Pen Quick Bar anchored directly to the Pen button on a freely draggable tool dock that snaps to any edge (`left`, `right`, `top`, `bottom`, or `floating`).
- **Hand Fix Mode**
  - Write naturally on the canvas and automatically convert handwritten strokes into crisp typed text in your chosen font while removing the original ink.
- **Interactive Geometry & STEM Kit**
  - Built-in **Ruler**, **180° Protractor**, **Mechanical Compass**, **Set Square**, and scientific calculator directly on the board.
- **Diagrams, Checklists & Quick Paste**
  - Add styled shapes and diagrams with one-click Fill controls (`Outline` / `Tint` / `Fill`) and a compact Style popover.
  - Paste images or links directly with `Ctrl+V`, connect canvas items with link lines using `Ctrl+L`, and pin interactive to-do checklists to the board.
- **Merged Study Hub**
  - Unified **Timer** (draggable Pomodoro clock), **Virtual Kitchen** (brew tea or coffee and float a live timed drink cup on your page), and **Study with Kashkool** companion.
- **Split-Screen & Teacher Present Mode**
  - Study alongside split-screen YouTube lectures or PDFs, or switch to Teacher Present Mode with a laser pointer, reveal curtain, answer-layer toggle, and board quizzes.
- **Flashcards, Notes & Page Templates**
  - 3D-flip **Flashcards Studio** with SM-2 spaced repetition, rich multi-paragraph **Notes Library**, interactive **Knowledge Graph**, and built-in paper templates (including Storyboard 6-Frame and Exam Formula Sheet).
- **Archive & Password Lock**
  - Organize copybooks and notes with **Active / Archived** views and protect private notebooks with local salted password locks and optional hints.
- **Kashkool AI & MCP Bridge Studio**
  - Solve, explain, quiz, and generate flashcards from canvas regions, or connect AI clients (`Antigravity`, `Claude Desktop`, `Cursor`, `HTTP / WS`) via the included MCP server (`mcp/inkspace-mcp-server.mjs`).

---

## Project Structure

```text
kashkool/
├── app/            # React + TypeScript + Vite frontend & Vitest unit tests
├── crates/         # Rust workspace (ink-core, ink-wasm, ink-storage)
├── mcp/            # Model Context Protocol (MCP) bridge server & tests
├── src-tauri/      # Tauri desktop wrapper & capabilities
├── android/        # Android Gradle project (signed APK packaging)
└── packaging/      # Linux (.deb) and Windows NSIS (.exe) packaging configs
```

---

## Getting Started

### Prerequisites
- **Node.js** (v20+ recommended) & **npm**
- **Rust toolchain** (optional, only needed to rebuild `ink_wasm.wasm`)

### Run Locally (Web)

```bash
cd app
npm install
npm run dev
```

### Typecheck, Unit Tests & Production Build

```bash
cd app
npm run typecheck
npm test
npm run build
```

*(Optional) Rebuild the WebAssembly ink engine from the Rust workspace:*

```bash
cd app
npm run build:wasm
```

---

## Packaging Targets

After building `app/dist/` (`npm run build` inside `app/`):

- **Linux (`.deb`)**: Copy `app/dist` into `packaging/deb/opt/inkspace/dist` and run:
  ```bash
  dpkg-deb --build packaging/deb Kashkool_0.1.0_amd64.deb
  ```
- **Windows (`.exe`)**: Copy `app/dist/*` into `packaging/win/web/` and run inside `packaging/win/`:
  ```bash
  npx electron-builder --win nsis --x64
  ```
- **Android (`.apk`)**: Copy `app/dist/*` into `android/app/src/main/assets/` and run inside `android/`:
  ```bash
  gradle assembleRelease
  ```

---

## License

Dual-licensed under `MIT` OR `Apache-2.0` (see `Cargo.toml`).
