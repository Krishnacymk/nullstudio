# NullStudio

An offline-first collaborative canvas and executable workflow studio built with TypeScript, HTML5 Canvas 2D (`SpatialGrid`), Yjs CRDTs, and Node.js WebSocket persistence.

[![CRDT Acceptance Tests](https://img.shields.io/badge/CRDT%20Tests-7%2F7%20Passed-brightgreen)](tests/crdt/acceptance.test.js)
[![Feature Tests](https://img.shields.io/badge/Feature%20Tests-6%2F6%20Passed-brightgreen)](tests/features_test.js)
[![Scale Benchmark](https://img.shields.io/badge/10%2C000%20Objects-0.10ms%20Query-blue)](tests/benchmark_scale.js)
[![PWA](https://img.shields.io/badge/PWA-Offline%20Ready-informational)](manifest.json)

---

## Core Capabilities

### 1. Real-Time Multiplayer & Offline CRDTs
- **Yjs Single Source of Truth**: Deterministic state convergence across `y-websocket` relay, optional `y-webrtc` P2P transport, and browser `y-indexeddb` offline storage.
- **Character-Level Text Merging**: Concurrent edits inside the same note merge character-by-character via `Y.Text`.
- **User-Isolated Undo/Redo**: `Ctrl+Z` and `Ctrl+Y` revert or reapply only your local transactions (`LOCAL_ORIGIN`) without affecting peer changes.
- **Interactive Conflict Badges**: Scalar collisions (`x`, `y`, `width`, `height`, `color`) surface winning vs. alternative values with one-click restore.
- **Collaboration & Simulation**: Live peer cursors, object-level comment threads, capped voting sessions with ranked leaderboards, task assignments, dual-client view (`Alice` & `Bob`), and a 1,000-worker concurrency simulation.

### 2. Visual Workflow Automation (DAG Engine)
- **Topological Execution**: Executes connected canvas nodes in topological order using Kahn's algorithm with cycle detection.
- **Dry-Run vs. Live HTTP**: Dry-run mode validates graph order and payloads locally; live mode dispatches HTTP/webhook steps.
- **Chaos Mode & Dead-Letter Queue (DLQ)**: Inject transient failures to test error handling, inspect failed payloads, and replay steps from the DLQ drawer.
- **Natural-Language Workflow Builder**: Generates connected multi-step pipelines from text prompts.

### 3. Canvas Synthesis (Local-First)
- **Board Summarizer**: Produces structured executive summaries, decisions, action items, risks, and next steps with Markdown export.
- **Mind Map Generator**: Creates radial mind maps with auto-positioned connectors.
- **Semantic Clustering & Duplicate Detection**: Groups related sticky notes by token similarity and flags near-duplicates for merge.
- **Task Extraction**: Converts board notes into assignable Kanban tasks after review.

### 4. Diagramming, Templates & Export
- **Canvas Tools**: Multi-select marquee, alignment & distribution, 8-point resize, rotation, snap-to-grid, smart alignment guides, and straight/elbow/curved connectors.
- **13 Built-In Templates**: Brainstorming, SWOT, Business Model Canvas, Kanban, User Journey, Mind Map, Decision Flowchart, System Architecture, Roadmap, Sprint Planning, Incident Response, Onboarding, and Payment Flow.
- **Presentation Mode**: Fullscreen slide framing with camera transitions, slide counter, and speaker notes.
- **6 Export Formats**: High-Res PNG, Vector SVG, Printable PDF, Markdown Notes, Schema v2 JSON (with import), and Tasks CSV.

### 5. Spatial Rendering & Server Persistence
- **2D Spatial Grid**: Viewport frustum culling (`SpatialGrid`) paired with an offscreen-cached dot grid, minimap, and a live telemetry HUD (frame rate, frame time, total/visible/culled counts).
- **Durable Server Backups**: Append-only `.bin` update journals with snapshot compaction in `./data/backups/` and query-token RBAC (`editor` vs. `viewer`).

---

## Quick Start

### Prerequisites
- Node.js v18+
- npm v9+

### 1. Clone and Install
```bash
git clone https://github.com/Krishnacymk/nullstudio.git
cd nullstudio
npm install
```

### 2. Configure Environment (Optional)
```bash
cp .env.example .env
# Optional: set GEMINI_API_KEY, PORT, DATA_DIR, or webhook URLs
```

### 3. Run Locally
```bash
# Development client (Vite, http://localhost:5173):
npm run dev

# Build production bundle and start the WebSocket relay + app server (http://localhost:3000):
npm run build
npm run start
```

---

## Automated Tests & Benchmarks

```bash
# CRDT 7-case acceptance suite
npm test

# Feature & integration suite (6 cases)
npm run test:features

# 10,000-object spatial grid & CRDT benchmark
npm run test:scale

# Additional suites
npm run test:fuzz
npm run test:load
npm run test:1000

# Run full test suite
npm run test:all
```

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `V` | Select & marquee tool |
| `N` | Sticky note |
| `R` | Box / rectangle |
| `C` | Circle |
| `T` | Text |
| `L` | Connector arrow |
| `F` | Presentation slide frame |
| `H` / `Space + Drag` | Pan camera |
| `0` | Fit content to screen |
| `Wheel` | Zoom in / out |
| `Ctrl+Z` / `Cmd+Z` | Isolated undo |
| `Ctrl+Y` / `Cmd+Y` | Redo |
| `Ctrl+D` / `Cmd+D` | Duplicate selected |
| `Ctrl+G` / `Ctrl+Shift+G` | Group / ungroup selected |
| `Ctrl+A` / `Cmd+A` | Select all |
| `Delete` / `Backspace` | Delete selected |
| `Escape` | Clear selection / exit presentation |

---

## Scale Benchmark (`npm run test:scale`)

Measured locally via `node tests/benchmark_scale.js`:

| Object Count | CRDT Insertion | Viewport Query Time | Serialized Update Size |
| :--- | :--- | :--- | :--- |
| **500** | 24 ms | 0.273 ms | 102.4 KB |
| **1,000** | 30 ms | 0.139 ms | 206.5 KB |
| **5,000** | 133 ms | 0.080 ms | 1,080.6 KB |
| **10,000** | 183 ms | **0.099 ms** | 2,177.6 KB |
