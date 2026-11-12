# Getting Started

## Installation

BT Playground Pro is a single HTML file with zero dependencies.

```bash
git clone https://github.com/HeRoLab/bt-playground.git
cd bt-playground
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

Or simply download `index.html` and open it in your browser. Works in Chrome, Firefox, Edge, and Safari (Chrome recommended for best performance).

---

## Layout

```
┌─ Topbar ───────────────────────────────────────────────────────────────────┐
│  Speed  Robots  Scene  🔍 Search  ⬚ Select  Select All  ⎘ Copy  ⎙ Paste  │
│  ⬇ Export ▾   🧪 Test   ⬆ Import   ▶ Run                                  │
├── Palette ──────┬──── BT Editor (tabs) ──────────┬──── Simulator ─────────┤
│  🔀 Logic        │  BT 1 | R1: Scout | R2: Medic   │  🤖 🤖 🤖             │
│  🔎 Conditions   │                                  │                       │
│  ⚡ Actions       │  [Root]──[Selector]              │  World objects        │
│  🗄 Blackboard   │      ├──[Battery guard]           │  Walls/WPs/Packages   │
│                 │      └──[Navigate To: EX1]        │                       │
├─────────────────┴──────────────────────────────────┴───────────────────────┤
│  Log  │  Blackboard  │  Comms  │  Explain  │  Sensor  │  Metrics           │
└───────────────────────────────────────────────────────────────────────────┘
```

**Panels are drag-resizable.** Each boundary between panels can be dragged to redistribute space. The ⧉ button on BT Editor and Simulator panes floats them out as independent windows (click **⊡ Dock** to return them).

---

## Your First BT

### Step 1 — Load a challenge
Click **Scenes** in the topbar → select **Patrol & Recharge** → the BT canvas and simulator populate automatically.

### Step 2 — Run
Press **▶ Run**. The robot starts patrolling waypoints A→B→C, recharging at Base when battery drops below 25%.

### Step 3 — Observe
- **BT canvas**: nodes show `✓ SUCCESS`, `✗ FAILURE`, `⏳ RUNNING`, or `· idle` as badges. Priority numbers appear on edges (1 = highest priority, left-to-right).
- **Blackboard pane**: watch `battery`, `at_goal`, `target_wp` update live.
- **Explain pane**: each tick logs which nodes fired and why.

### Step 4 — Edit live
Pause (⏸). Double-click the **Navigate To** node. Change P1 from `A` to `B`. Resume. The robot now starts at B.

### Step 5 — Replay
Click **⏮ Replay** after a few seconds of running. Use the scrubber or ◀ / ▶ buttons to step through tick history.

---

## Palette

The left panel contains all available node types grouped into four colour-coded sections:

| Section | Colour | Contents |
|---|---|---|
| 🔀 Logic | Blue/Purple | Root, Composites, Decorators |
| 🔎 Conditions | Amber | Sensors, state checks, BB checks, literals |
| ⚡ Actions | Green | Navigation, manipulation, comms, system |
| 🗄 Blackboard | Purple | Set/Get/Increment BB, Utility Change, Custom Process |

**Drag** any node onto the BT canvas, or **click** to place it at the canvas centre.

---

## BT Canvas Controls

| Action | Input |
|---|---|
| Pan | Drag on empty canvas |
| Zoom | Ctrl+scroll or pinch |
| Lasso select | ⬚ Select button (or Shift+drag) |
| Select all | Select All button (or Ctrl+A) |
| Copy subtree | ⎘ Copy (or Ctrl+C) |
| Paste | ⎙ Paste (or Ctrl+V) |
| Delete node | Click node → ✕ button, or Delete key |
| Delete edge | Click edge → it highlights → Delete key |
| Move node | Drag node |
| Edit properties | Click node → right panel updates |
| Quick edit | Double-click node → jumps to label input |

---

## Node Properties Panel

Clicking any node opens its properties in the right panel:

- **Label** — human-readable name (shown on canvas and in search)
- **P1 / P2 / P3** — primary parameters (see [Node Reference](BT-Node-Reference) for meanings per type)
- **⚡ Utility Score** — this node's base utility score (used by Utility Selector)
- **Robot** — which robot this node is assigned to (`All Robots` = all)
- **Note** — optional annotation shown on canvas when "Show desc" is on
- **Config Params** — arbitrary key=value pairs (used by nav tuning, `a_function`, etc.)

---

## Sim Toolbar

| Button | Mode |
|---|---|
| 👁 View | Pan/zoom sim, right-click objects for properties |
| ⬛ Wall | Draw rectangular wall (drag) |
| ⭕ Circle | Draw circular obstacle (drag from centre) |
| 🔄 Dyn | Place bouncing dynamic obstacle |
| 📍 WP | Place waypoint (click sets ID in a dialog) |
| 🔌 CS | Place charging station |
| 💡 LS | Place light source |
| 🏁 CZ | Draw collection zone |
| 📦 Pkg | Place package |
| 🧍 Victim | Place victim (human figure) |
| 🟫 Dirt | Scatter floor dirt |
| ✕ Erase | Click objects to remove |

**Right-click** any sim object to edit its properties (position, label, speed, dynamic mode, etc.).

---

## Search

Press **🔍 Search** (or Ctrl+F) to open the global search overlay. Type any keyword to find:

- **Palette nodes** — all available node types (click result to add to canvas)
- **Canvas nodes** — placed nodes on the active BT
- **Other BT tabs** — nodes in off-canvas BTs (click to switch tab)
- **Simulation objects** — waypoints, packages, victims, walls
- **Blackboard** — variable names and values
- **Sensors** — live readings per robot
- **Log** — text search through execution log
- **Comms** — inbox messages

Use ↑↓ to navigate results, Enter to jump, Esc to close.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| Ctrl+F | Open search |
| Ctrl+A | Select all nodes |
| Ctrl+C | Copy selected nodes |
| Ctrl+V | Paste nodes |
| Delete | Delete selected node or edge |
| Esc | Close search / deselect |
