# Navigation

## Navigate To 🧭

The primary navigation action. Uses **VFH (Vector Field Histogram)** to steer around obstacles while heading toward a goal.

### Target Formats

| P1 value | Navigates to |
|---|---|
| `A`, `Base`, `EX2` | Named waypoint |
| `CS1` | Charging station with matching ID |
| `pkg:nearest` | Nearest uncollected package |
| `pkg:2` | Package at array index 2 |
| `pkg:V1` | Package with label "V1" |
| `Wall_1`, `Victim_A` | Any sim object by label |
| `x:120,y:80` | Explicit world coordinates |
| `120` (P1) + `80` (P2) | Split coordinate entry |

Returns `RUNNING` while moving, `SUCCESS` on arrival (within `arrivalDist` px), `FAILURE` if target cannot be resolved.

### How VFH Works

Each tick:
1. Cast 36 rays evenly around the full circle
2. Score each direction: `(clearance/LOOK) − AVOID*(deviation/π) + 0.25*(hysteresis)`
3. Turn proportionally toward best direction (gain `kH`, capped at 50°/tick)
4. Move at `min(speed, clearance−1, dist_to_goal)` — never penetrates walls
5. If stuck > 5 ticks: wall-following escape (try perpendicular directions)
6. If stuck > 15 ticks: reverse and try again

### Control Gains (Config Params)

Add these as Config Params on the Navigate To node:

| Param | Default | Effect |
|---|---|---|
| `kH` | 1.0 | Heading proportional gain. Higher = faster correction but can overshoot. |
| `look` | 36 | Look-ahead distance (px). Higher = sees obstacles sooner. |
| `avoid` | 1.2 | Obstacle avoidance weight. Higher = wider berth around obstacles. |
| `N` | 36 | Number of VFH scan directions. Higher = smoother paths. |
| `arrivalDist` | 12 | Arrival radius (px). Smaller = more precise stopping. |

---

## Move To (direct) ➤

Straight-line movement with no obstacle consideration. The robot sets its heading toward the target every tick and moves at full speed. Will collide with walls if the path is not clear.

**Use when:** path is known clear, or for fast demos, or when obstacle avoidance is handled by a parent Selector.

Same target syntax as Navigate To. Same `arrivalDist` Config Param (default 12px).

---

## Patrol Route 🔄

Cycles continuously through a comma-separated list of waypoint IDs.

```
P1 = "A,B,C"       → A → B → C → A → B → ...
P1 = "Base,EX1,EX2" → loops indefinitely
```

Uses VFH navigation between waypoints. Always returns `RUNNING`.

---

## Explore Frontier 🔭

Navigates to the nearest unvisited waypoint. "Visited" means the robot came within 14px of the waypoint at any point during this run.

Returns `SUCCESS` when all waypoints have been visited, `RUNNING` otherwise.

---

## Wander 🌀

Pseudo-random walk with obstacle avoidance:
- `P1` = speed multiplier (default 1.0)
- `P2` = direction-change interval in ticks (default 8)

Each tick, the robot continues in its current direction. Every P2 ticks (or when ahead is blocked), it samples 16 random directions and picks the clearest. Always returns `RUNNING`.

---

## Collision Avoid 🛑

Emergency escape maneuver. Scans for the clearest direction, reverses slightly, and turns toward it. Returns `SUCCESS` after one tick.

**Classic use:**
```
Selector
├── Sequence                     ← avoid first
│   ├── Obstacle?
│   └── Collision Avoid
└── ...main task...              ← then continue
```

---

## Dock ⚓

Precise slow approach to a charging station or waypoint. `P1` = ID (default `Base`). Moves at 40% speed with tighter heading gain for accurate docking. Returns `SUCCESS` when within 3px of target.

---

## Movement Primitives

For step-based or primitive movement (useful in tight spaces or teaching basic motion):

| Node | Behaviour |
|---|---|
| Move Forward | 1 step forward (ROB_SPEED × speedMult) |
| Move Backward | 1 step backward |
| Move By N | P1 steps (positive = fwd, negative = bwd) |
| Turn Left 90° | Rotate anticlockwise 90° |
| Turn Right 90° | Rotate clockwise 90° |
| Turn Back 180° | Reverse heading |
| Rotate By° | P1 degrees (positive = CW, negative = CCW) |

All primitives return `SUCCESS` immediately (single-tick actions).

