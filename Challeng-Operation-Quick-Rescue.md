# Challenge: Operation Quick Rescue

> **Difficulty:** ⭐⭐⭐⭐⭐ (Tier 5 — Advanced Multi-Robot)  
> **Estimated time:** 3–4 hours  
> **Robots:** 3 (Scout R1, Medic R2, Guard R3)  
> **BT Tabs:** 3 separate BTs (one per robot)

---

## Mission Brief

Three autonomous robots must collectively retrieve three victims (packages **V0**, **V1**, **V2**) from a partially blocked facility. The environment evolves over time: a central corridor is blocked by an *aftershock wall* from tick 15–40, and the most critical victim **V2** is time-sensitive — it appears at tick 20 and permanently disappears at tick 35 if not collected.

Each robot has a distinct role, and the team succeeds only through coordination over topics and the global blackboard.

---

## Environment Setup

Load the scene preset **"Operation Quick Rescue"** from the Scenes menu, or build it manually:

### Waypoints

| ID | Position | Description |
|---|---|---|
| `Base` | (35, 150) | Start position, charging |
| `SZ` | (80, 65) | Safe Zone — deliver victims here |
| `RV` | (190, 95) | Rendezvous point — corridor watch post |
| `EX1` | (150, 50) | Exploration zone 1 (left of corridor) |
| `EX2` | (300, 80) | Exploration zone 2 (right of corridor) |

### Walls

| ID | Position | Size | Timing |
|---|---|---|---|
| W1 | (130, 40) | 8 × 70 | Always present |
| W2 | (200, 80) | 70 × 8 | Always present |
| W3 | (270, 80) | 8 × 60 | Always present |
| **W4** | (160, 105) | 8 × 35 | **Hidden → appears tick 15 → hides tick 40** |

> W4 configuration: `waitTicks = 15`, `timeoutTicks = 25` (right-click wall → Schedule tab).

### Packages (Victims)

| Label | Position | Timing |
|---|---|---|
| V0 | (100, 100) | Always present |
| V1 | (220, 55) | Always present |
| **V2** | (290, 90) | **waitTicks = 20, timeoutTicks = 15** (appears tick 20, gone tick 35) |

> V2 configuration: right-click package → Schedule tab → `waitTicks = 20`, `timeoutTicks = 15`.

### Charging Station

| ID | Position | Rate |
|---|---|---|
| `Base` | (35, 150) | 20%/tick |

---

## Robot Roles and BT Design Brief

### R1 — Scout

**Objective:** Systematically explore the facility, detect victims, and publish their locations so R2 can respond.

**Required behaviors:**
1. Navigate to EX1 and scan
2. Navigate to EX2 and scan
3. When a package is detected (`Package Near?`), publish to `/victim_found` topic
4. React to `/corridor_blocked` topic — if corridor is blocked, prefer EX1 (left side); if clear, also cover EX2 (right side)
5. Battery guard: recharge at Base if battery < 25%

**Key nodes to use:** `Explore Frontier` or `Navigate To: EX1/EX2`, `Scan`, `Package Near?`, `Publish Topic`, `Topic Has?: /corridor_blocked`, `Selector` for rerouting, `Check BB: "battery < 25"` → `Charge`

---

### R2 — Medic

**Objective:** Respond to victim location broadcasts, prioritise the time-critical V2, and deliver all collected victims to the Safe Zone.

**Required behaviors:**
1. Wait for `/victim_found` topic (use `Topic Has?`)
2. **Priority 1:** Use `Timeout(14)` to guard a V2 rescue attempt — if V2 isn't collected within 14 ticks of the topic appearing, abandon and collect what's reachable
3. Navigate to nearest package → Pick Up → Navigate to SZ → Drop Off
4. Use a `Utility Selector` to choose between SZ (Safe Zone) and Base as the drop target — score SZ higher when `/corridor_blocked` is not set
5. Battery guard: recharge at Base if battery < 20%

**Key nodes to use:** `c_topic: /victim_found`, `Timeout(14)`, `Navigate To: pkg:nearest`, `Pick Up`, `Utility Selector` with `Set Utility`, `Navigate To: SZ`, `Drop Off`, `Charge`

**Design challenge:** How does R2 know V2's location? Options:
- Use `Navigate To: pkg:nearest` (simplest — goes to whatever is closest)
- R1 publishes `x:NNN,y:NNN` as the topic value; R2 reads it with `Read Topic` into `bb.target_x` then uses a `Custom Process` to set `bb.my_target`
- Navigate to `V2` by label (works if V2 label is known and package is not yet collected)

---

### R3 — Guard

**Objective:** Station near waypoint `RV`, monitor the central corridor for W4 appearing, and broadcast corridor status so R1 and R2 can reroute.

**Required behaviors:**
1. Navigate to `RV` and stay there (use `Navigate To: RV` in a Repeat loop)
2. Every few ticks, check for an obstacle in the corridor direction using `Obstacle?` with a narrow FoV (e.g., P1=30, P2=60° facing corridor)
3. If obstacle detected → publish `/corridor_blocked = true` (rate-limited by `Cooldown(5)`)
4. If no obstacle → publish `/corridor_clear = true` (rate-limited by `Cooldown(5)`)
5. Battery guard: recharge if battery < 20%

**Key nodes to use:** `Navigate To: RV`, `Obstacle? P1=30 P2=60`, `Selector`, `Cooldown(5) → Publish Topic: /corridor_blocked`, `Cooldown(5) → Publish Topic: /corridor_clear`

**Design challenge — detecting W4 specifically:**

`Obstacle?` detects *any* obstacle in range, not a named wall. Two approaches:

**Option A — Sensor proxy (recommended for realism):**
```
Obstacle? P1=30 P2=60   ← detects W4 when it appears in the corridor
```
R3 is positioned at RV pointing toward the corridor. W4 at (160,105) is ~30px away and in the ±30° cone. This is the realistic approach — real robots don't know wall names.

**Option B — Custom Process (precise, for verification):**
```
Custom Process:
  bb.w4_active = !ENV.walls.find(w=>w.label==='W4')?.hidden;
```
Then `Check BB: "w4_active == true"` gates the blocked broadcast. Use this to verify your sensor-based approach is working.

---

## Coordination Protocol

```
Tick 0–14:  W4 hidden. R1 explores freely. R3 broadcasts /corridor_clear.
Tick 15:    W4 appears. R3 detects obstacle → broadcasts /corridor_blocked.
Tick 15–19: R1 reroutes to EX1 only. R2 avoids EX2 route.
Tick 20:    V2 appears near EX2. R2's Timeout(14) clock starts.
Tick 20–34: R2 must reach V2 within 14 ticks while navigating around W4.
Tick 34:    Latest tick R2 can still collect V2.
Tick 35:    V2 disappears permanently if not collected.
Tick 40:    W4 disappears. /corridor_clear broadcast resumes.
```

---

## Success Criteria

| Criterion | Required |
|---|---|
| V0 delivered to SZ | ✅ |
| V1 delivered to SZ | ✅ |
| V2 delivered to SZ | ✅ (time-critical: must be collected before tick 35) |
| R1 publishes to `/victim_found` at least once | ✅ |
| R3 broadcasts `/corridor_blocked` during ticks 15–40 | ✅ |
| R2 uses `Timeout(14)` guard on V2 rescue branch | ✅ (required node) |
| R2 uses `Utility Selector` for drop-point choice | ✅ (required node) |
| All robots battery > 0% at end | ✅ |

---

## Hints and Common Mistakes

**Hint 1 — Tick timing:** At 2Hz (default), tick 15 is 7.5 seconds in. Use the speed slider (up to 10Hz) during design but test at 2Hz for the final demo.

**Hint 2 — V2 window is tight:** With W4 blocking the corridor from tick 15 and V2 appearing at tick 20, R2 has only 14 ticks to navigate around W4 to EX2. If the route to EX2 adds ~8 ticks, the Timeout must start the moment the topic fires, not after R2 finishes current actions. Mem.Sequence (not plain Sequence) is recommended so the timeout guard resumes correctly after any interruption.

**Hint 3 — /corridor_blocked doesn't mean "can't go there":** R1 and R2 should reroute, not freeze. A `Selector[Topic Has?: /corridor_blocked → Navigate To: EX1 (bypass route), Navigate To: EX2 (direct)]` lets them prefer the bypass when blocked.

**Hint 4 — Cooldown on R3:** Without a cooldown, R3 would publish `/corridor_blocked` every single tick, flooding the topic bus. `Cooldown(5)` means R3 publishes once every 5 ticks — enough for R1/R2 to notice without overwhelming the log.

**Hint 5 — Utility scoring for R2:** A simple scoring scheme: SZ scores 60 always. Base scores `10 + battery` (more valuable when battery is high, as a detour to Base makes sense). Use a `Custom Process` node to compute `bb.szdrop_score` and `bb.basedrop_score` before the Utility Selector.

---

## Extensions (Bonus)

1. **V3 red herring:** Add a 4th package V3 at a dead-end with `waitTicks=0, timeoutTicks=5` — it disappears before any robot can reach it. R2's BT should not freeze waiting for a package that's gone.

2. **R1 battery emergency:** Set R1's battery drain to 2×. R1 must recharge mid-exploration and resume without restarting from scratch (requires Mem.Sequence).

3. **Dynamic victim V4:** Add a package with `dynamic=true, vx=0.4, vy=0.2` — it moves around the map. R2 must track it using `Navigate To: pkg:nearest` and may need multiple attempts.

4. **Role swap on failure:** If R2's battery dies, R1 should detect (via absence of `/victim_found` acknowledgement) and switch to Medic role. Implement using global BB flag `/r2_active`.

---

## Submission Checklist

- [ ] Three separate BT tabs created and assigned to R1, R2, R3
- [ ] Environment matches spec (5 waypoints, 4 walls with W4 scheduled, 3 packages with V2 scheduled)
- [ ] R1 BT publishes to `/victim_found`
- [ ] R2 BT contains `Timeout(14)` decorator on V2 rescue branch
- [ ] R2 BT contains `Utility Selector` for drop-point selection
- [ ] R3 BT contains `Cooldown`-gated `Publish Topic` for both states
- [ ] R1 or R2 BT reads `/corridor_blocked` and reroutes
- [ ] All 3 victims delivered to SZ in a single run
- [ ] Export `bt_log.json` as proof of successful execution

