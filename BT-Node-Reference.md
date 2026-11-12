# BT Node Reference

All node types available in the palette. P1/P2/P3 refer to the parameter fields in the properties panel.

---

## Node Quick Reference

| Icon | Node | Category | P1 | P2 | P3 |
|---|---|---|---|---|---|
| 🌳 | Root | Logic | — | — | — |
| → | Sequence | Logic | — | — | — |
| ? | Selector | Logic | — | — | — |
| ∥ | Parallel | Logic | Threshold (default ⌈N/2⌉) | — | — |
| M→ | Mem. Sequence | Logic | — | — | — |
| M? | Mem. Selector | Logic | — | — | — |
| U? | Utility Selector | Logic | — | — | — |
| U→ | Utility Sequence | Logic | — | — | — |
| ¬ | Inverter | Logic | — | — | — |
| ↺N | Repeat N | Logic | Count | — | — |
| ⟳ | Retry N | Logic | Max retries | — | — |
| ⏱ | Timeout | Logic | Tick limit | — | — |
| ❄ | Cooldown | Logic | Skip ticks | — | — |
| ✓! | Force Success | Logic | — | — | — |
| U= | Set Utility | Logic | Score value | — | — |
| ✅ | TRUE (always) | Condition | — | — | — |
| ❌ | FALSE (always) | Condition | — | — | — |
| 🔢 | Number Literal | Condition | Value | Write to BB key | — |
| ⚡ | Battery OK? | Condition | Threshold % | — | — |
| ◎ | At Goal? | Condition | — | — | — |
| 🆔 | My ID is? | Condition | Robot index | — | — |
| ⚠ | Obstacle? | Condition | Range px | FoV ° | — |
| 📦 | Package Near? | Condition | Range px | FoV ° | — |
| 📍 | Waypoint Near? | Condition | WP ID | Range px | FoV ° |
| 🛣 | Path Clear? | Condition | — | — | — |
| 📏 | TOF Sensor? | Condition | Direction (F/B/L/R) | Threshold px | — |
| 🔆 | Light Level? | Condition | Min lux | Max lux | — |
| 🟫 | Dirt Nearby? | Condition | Radius px | — | — |
| 🧍 | Victim Near? | Condition | Range px | FoV ° | ID filter |
| 🤝 | Ally Near? | Condition | — | — | — |
| 📨 | Msg Received? | Condition | Topic/key | — | — |
| 🔍 | Check BB | Condition | Expression | Scope (local/global) | — |
| 🧮 | BB Expression | Condition | AND/OR expression | — | — |
| 🧭 | Navigate To | Action | Target / X coord | Y coord (if P1 is number) | — |
| ➤ | Move To (direct) | Action | Target / X coord | Y coord | — |
| 🔄 | Patrol Route | Action | WP list (A,B,C) | — | — |
| 🔭 | Explore Frontier | Action | — | — | — |
| 🌀 | Wander | Action | Speed mult | Dir change interval (ticks) | — |
| 🛑 | Collision Avoid | Action | — | — | — |
| ⚓ | Dock | Action | Station/WP ID | — | — |
| ⬆ | Move Forward | Action | — | — | — |
| ⬇ | Move Backward | Action | — | — | — |
| ↕ | Move By N | Action | Steps | — | — |
| ↺ | Turn Left 90° | Action | — | — | — |
| ↻ | Turn Right 90° | Action | — | — | — |
| ↩ | Turn Back 180° | Action | — | — | — |
| 🔄 | Rotate By° | Action | Degrees (+ CW, – CCW) | — | — |
| 📡 | Scan | Action | — | — | — |
| ✋ | Pick Up | Action | — | — | — |
| 📥 | Drop Off | Action | — | — | — |
| 🚑 | Rescue Victim | Action | Range px | — | — |
| 🧹 | Vacuum | Action | Radius px | — | — |
| ⏳ | Wait | Action | Ticks | — | — |
| 🔌 | Charge | Action | Station/WP ID | — | — |
| 💡 | Light Up | Action | Color (#hex) | Intensity | — |
| ✉ | Send Message | Action | Mode (broadcast/range/peer:N) | key=value | — |
| 📤 | Publish Topic | Action | Topic name | Value | — |
| 📥 | Read Topic | Action | Topic name | BB output key | — |
| ✏ | Set BB | Action | Key | Value | Scope (local/global) |
| ➕ | Increment BB | Action | Key | Amount (default 1) | — |
| ✅ | Set True | Action | Key | — | — |
| ❌ | Set False | Action | Key | — | — |
| 🔢 | Set Number | Action | Key | Value | — |
| 🔤 | Set String | Action | Key | Value | — |
| ⚡ | Utility Change | Action | Node label | Op (set/add/sub/mul/div) | Value or bb:key |
| 🐍 | Custom Process | Action | JS expression | — | — |
| ƒ | Function | Action | Function name | Output BB key | — |

---

## Logic — Composites

### Root 🌳
Every BT must have exactly one Root node as its entry point. No `robotAs` needed in per-robot BT tabs.

**Returns:** whatever its single child returns.

---

### Sequence →
Ticks children **left-to-right** (by x-position on canvas). Returns `RUNNING` or `FAILURE` on first non-SUCCESS child. Returns `SUCCESS` only when all children succeed.

**Classic use:** AND-logic — do A, then B, then C.

---

### Selector ?
Ticks children left-to-right. Returns `RUNNING` or `SUCCESS` on first non-FAILURE child. Returns `FAILURE` only when all children fail.

**Classic use:** OR-logic / priority fallback — try A, else try B, else try C.

---

### Parallel ∥
Ticks **all** children every tick. `P1` = required successes (default `⌈N/2⌉`). Returns `SUCCESS` when ≥P1 succeed; `FAILURE` when it's impossible to reach P1.

---

### Mem. Sequence M→
Like Sequence but **remembers** which children already returned SUCCESS. On the next tick it resumes from the last RUNNING child, skipping already-succeeded ones. Resets on FAILURE or final SUCCESS.

**Use:** long multi-step tasks that survive interruptions (battery guard, obstacle response).

---

### Mem. Selector M?
Like Selector but skips already-failed children. Resumes from last RUNNING child. Resets on SUCCESS or final FAILURE.

---

### Utility Selector U?
Ticks children in **descending utility score order** each tick. Returns SUCCESS on first success, RUNNING if running. Use `Set Utility` or the node's utility field to assign scores.

---

### Utility Sequence U→
Like Utility Selector but requires all selected children to succeed (highest score first).

---

## Logic — Decorators

### Inverter ¬
Flips SUCCESS ↔ FAILURE. RUNNING passes through unchanged.

**Classic use:** `Inverter → Battery OK?` = "battery is LOW".

---

### Repeat N ↺N
Counts child SUCCESSes. Returns RUNNING until N successes; FAILURE on child FAILURE. `P1` = count (default 3). Use `P1=999` for near-infinite loops.

---

### Retry N ⟳
Retries child on FAILURE up to N times. Returns SUCCESS immediately on child success; FAILURE after N retries.

---

### Timeout ⏱
Returns FAILURE if child hasn't succeeded within `P1` ticks. RUNNING/SUCCESS pass through. Resets on terminal result.

---

### Cooldown ❄
After child returns SUCCESS, returns SUCCESS and skips child for `P1` ticks (rate-limiting).

---

### Force Success ✓!
Always returns SUCCESS regardless of child result.

---

### Set Utility U=
Sets this node's utility score visible to parent Utility Selector. `P1` = score (can be negative = penalty).

---

## Conditions

### TRUE / FALSE Literals
`TRUE (always)` → always `SUCCESS`. `FALSE (always)` → always `FAILURE`. Useful for testing, forcing branch direction, or as placeholder leaves.

### Number Literal 🔢
Returns `SUCCESS` if P1 ≠ 0, `FAILURE` if 0. Optionally writes the value to `bb[P2]`.

---

### Battery OK? ⚡
`SUCCESS` if `bb.battery > P1` (%). Default threshold: 25.

---

### Obstacle? ⚠
`SUCCESS` if any wall or dynamic obstacle is within range. `P1` = range px (0 = robot's sensor range). `P2` = FoV in degrees (0 = 360°). Updates `bb.obstacle`.

---

### Package Near? 📦
`SUCCESS` if an uncollected package is within range/FoV. `P1` = range, `P2` = FoV°. Writes `bb.pkg_x`, `bb.pkg_y`, `bb.package_found`.

---

### Waypoint Near? 📍
`SUCCESS` if waypoint `P1` is within `P2` px and `P3`° FoV.

---

### Dirt Nearby? 🟫
`SUCCESS` if any floor dirt patch is within `P1` px. Use before Vacuum to decide whether to clean.

---

### Victim Near? 🧍
`SUCCESS` if any (non-rescued) victim is within `P1` px and `P2`° FoV. `P3` = ID filter (empty = any). Writes `bb.victim_id`, `bb.victim_x`, `bb.victim_y`.

---

### Check BB 🔍
Evaluates a **compound boolean expression** against the blackboard.

```
P1 = "victims_found >= 3"
P1 = "battery < 20 AND carrying == false"
P1 = "mode == patrol OR mode == explore"
P1 = "score >= 10 OR flag == null"
```

**Operators:** `>`, `<`, `>=`, `<=`, `==`, `!=`  
**Combinators:** `AND` (higher precedence), `OR`  
**Undefined keys** → treated as `null` (never crashes)  
**P2 = scope:** `local` (default) or `global`  
Prefix key with `/` to force global lookup.

**Back-chaining pattern:**
```
Selector
├── Check BB: "goal_met == true"   ← exit if already done
└── Sequence                        ← work toward goal
    ├── ...steps...
    └── Set BB: goal_met = true
```

---

## Actions

### Navigate To 🧭
Navigates to a target using **VFH (Vector Field Histogram)** obstacle avoidance.

**P1 target formats:**
| Format | Example |
|---|---|
| Waypoint ID | `A`, `Base`, `EX2` |
| Charging station ID | `CS1` |
| Package (nearest) | `pkg:nearest` |
| Package (by index) | `pkg:2` |
| Package (by label) | `pkg:V1` |
| Any object label | `W1`, `Victim_1`, `DropZone` |
| Explicit coords | `x:120,y:80` |
| Split coords | P1=`120`, P2=`80` |

**Config Params for tuning:**

| Param | Default | Effect |
|---|---|---|
| `kH` | 1.0 | Heading proportional gain |
| `look` | 36 | Look-ahead distance (px) |
| `avoid` | 1.2 | Obstacle avoidance weight |
| `N` | 36 | VFH scan directions |
| `arrivalDist` | 12 | Arrival radius (px) |

Returns `RUNNING` while moving, `SUCCESS` on arrival, `FAILURE` if target unresolvable.

---

### Move To (direct) ➤
Same target syntax as Navigate To but moves **straight-line** with no obstacle avoidance. Faster, but will not go around walls. Use when path is known clear.

---

### Patrol Route 🔄
Cycles through a comma-separated list of waypoint IDs indefinitely. `P1` = `"A,B,C"`. Always returns `RUNNING`.

---

### Explore Frontier 🔭
Navigates to the nearest unvisited waypoint. Returns `SUCCESS` when all waypoints visited, `RUNNING` otherwise.

---

### Wander 🌀
Random walk with obstacle avoidance. `P1` = speed multiplier (default 1.0). `P2` = direction-change interval in ticks (default 8). Always returns `RUNNING`.

---

### Scan 📡
360° sensor sweep updating: `bb.obstacle`, `bb.package_found`, `bb.at_goal`, `bb.allies_nearby`, `bb.packages_visible`, `bb.obstacle_dist`. Returns `SUCCESS`.

---

### Pick Up ✋
Finds the nearest uncollected package. If > 18px away, navigates toward it (`RUNNING`). Within 18px: picks up, sets `bb.carrying = true`, increments `bb.victims_found`. Shows bobbing package animation above robot.

**Config Param:** `pickupDist` (default 18px).

---

### Drop Off 📥
Drops carried package at robot's current location. If inside a **Collection Zone**, the zone's counter increments and the package stays collected. Outside a zone, a new uncollected package appears at the drop location. Always `SUCCESS`.

---

### Rescue Victim 🚑
Navigates toward `bb.victim_x/y` (set by `Victim Near?`). Within `P1` px (default 18): marks victim rescued, increments `bb.victims_found`. Returns `RUNNING` while approaching, `SUCCESS` on rescue.

---

### Vacuum 🧹
Cleans all floor dirt within `P1` radius (default 12px). Increments `bb.dirt_cleaned`. Shows swirl animation. Always returns `SUCCESS`. Use `Dirt Nearby?` before Vacuum if you want conditional cleaning.

---

### Charge 🔌
Navigates to charging station or waypoint `P1` (default `Base`). Charges battery at station's rate per tick. Returns `SUCCESS` when `bb.battery >= 95%`, `RUNNING` while charging.

---

### Send Message ✉
Sends a message via the robot comm system.

| P1 mode | Behaviour |
|---|---|
| `broadcast` | All robots within comm range |
| `range` | All within range |
| `peer:0` | Specific robot by index |

`P2` = message content (string or `key=value`). Received by `Msg Received?` nodes in other robots' BTs.

---

### Set BB ✏
Writes `P2` to `bb[P1]`. `P3` = scope (`local` default, `global`). Prefix P1 with `/` to force global.

Supported value types: `true`, `false`, numbers, strings, `null`.

---

### Utility Change ⚡
Modifies another node's utility score by label. `P1` = target node label (exact match). `P2` = operation (`set`, `add`, `sub`, `mul`, `div`). `P3` = value or `bb:key` (reads from blackboard).

---

### Custom Process 🐍
Executes a JS expression with access to `bb`, `GLOBAL_PARAMS`, `rob` (position, light), `ENV` (walls, waypoints, packages), `Math`, `tick`. Returns `SUCCESS` unless expression returns `'failure'`.

```js
// Example P1:
bb.score = bb.victims_found * 10 + (bb.battery / 10);
bb.urgent = bb.battery < 20;
```

---

### Function ƒ
Defines a named reusable computation. Configure via **Config Params**:

| Param | Purpose |
|---|---|
| `body` | JS function body with `return` statement |
| `args` | Comma-separated argument names (resolved from BB) |

P1 = function name (for log). P2 = output BB key.

```
Config Params:
  args: score, battery
  body: return Math.min(100, score * (battery/100));
```

Returns `SUCCESS` if result is truthy, `FAILURE` if `false`.

