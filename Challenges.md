# Scenes & Challenges

BT Playground Pro ships with **18 built-in scenes** organized into five tiers, plus a Graduate Lab challenge and a growing set of open-ended design exercises.

---

## How to Load a Scene

- **Dropdown** (topbar): select any scene from the tiered dropdown menu
- **Scenes panel** (right sidebar): click any button — scenes are grouped by tier with tier labels
- **API**: `bt.loadChallenge('key')` in the Test Harness

---

# Built-in Scenes (Pre-built BTs)

## ⭐ Beginner Tier

These scenes isolate a single BT concept. Run them, observe the status badges, then pause and modify the BT to build intuition.

### 👋 Hello World
**Key:** `hello_world` | **Robots:** 1

The simplest possible BT: Root → Navigate To A. Observe how status badges cycle through RUNNING → SUCCESS. Understand the tick loop — the BT is re-evaluated every tick, not once.

**What to try:** Add a second Navigate To (to Base) after the first. Connect them under a Sequence. Observe that now the Sequence only succeeds once both complete.

---

### → Sequence Basics
**Key:** `sequence_basics` | **Robots:** 1

R1 navigates A → B → C in order. If any step fails, the Sequence fails. Observe how RUNNING propagates from the active child up through the Sequence to the Root.

**What to try:** Disconnect waypoint B. Now the Sequence will fail mid-route. Add a Retry(3) decorator above the Sequence — the robot will retry the whole route up to 3 times before giving up.

---

### ? Selector Basics
**Key:** `selector_basics` | **Robots:** 1

A wall (W1) divides the world. The Selector tries Branch 1 first (Always True — currently a shortcut to "already there"). Replace Always True with a real condition to explore Selector semantics.

**What to try:** Replace `TRUE (always)` with `Waypoint Near? A range:20`. Now Branch 1 only succeeds when the robot is at A. When it isn't, the Selector falls through to navigating to B on the other side of the wall.

---

### ¬ Inverter Pattern
**Key:** `inverter_pattern` | **Robots:** 1

Demonstrates the canonical battery guard: `Inverter → Battery OK?` reads as "battery is LOW". This is used as a precondition inside a Sequence to trigger recharging.

**What to try:** Change the battery threshold (P1) from 40% to 70%. Now the guard fires more aggressively. Observe the robot spending more time charging and less time at the goal. Discuss: what's the tradeoff?

---

### ⚠ Obstacle Reaction
**Key:** `obstacle_react` | **Robots:** 1

A dynamic obstacle bounces through a narrow corridor. The Selector checks for obstacles first; if detected, Collision Avoid fires before the main Navigate To continues.

**What to try:** Remove the Collision Avoid branch entirely. Watch the robot push through the obstacle. Then try using `Navigate To` with VFH instead — the obstacle avoidance is built into nav. Discuss: when would you use reactive Collision Avoid vs trusting VFH?

---

## ⭐⭐ Intermediate Tier

### 🔄 Patrol & Recharge
**Key:** `patrol` | **Robots:** 1

R1 patrols A→B→C→Base in a Repeat(999) loop using a Mem.Sequence. When battery drops below 25%, the patrol is interrupted, recharge occurs at Base, then patrol resumes from where it left off.

**Key concepts:** Selector priority, `Inverter → Battery OK?`, Mem.Sequence resumption, Repeat.

---

### 📦 Package Delivery
**Key:** `delivery` | **Robots:** 1

Navigate to P1, pick it up, deliver to the Drop Zone (collection zone), return to Base. The Drop Zone is a designated area — packages dropped outside it do not count as delivered.

**Key concepts:** Mem.Sequence pipeline, `Navigate To: pkg:nearest`, Pick Up, Drop Off, collection zone.

---

### 📦📦 Multi-Package Delivery
**Key:** `multi_delivery` | **Robots:** 1

Three packages scattered around a walled world. R1 must collect and deliver all three using a `Repeat(3) → Mem.Sequence` loop. Battery guard included.

**What to try:** Change Repeat(3) to Repeat(999) and observe: does the robot try to pick up already-delivered packages? Why or why not?

---

### 💡 Light Following
**Key:** `light_follow` | **Robots:** 1

R1 navigates toward the brightest detectable light source. Uses `Light Level?` sensor (reports lux via inverse-square falloff) and a Selector to choose the lit zone. Falls back to Wander when no light is found.

**What to try:** Click 💡 LS in the sim toolbar and place a third lamp on R1's side of the wall. Does the robot now prefer the closer lamp? Check the **Sensor pane** for live lux readings. Adjust P1 (minimum threshold) in `Light Level?` to understand the sensitivity.

---

### 🌀 Wander & Vacuum
**Key:** `wander_vacuum` | **Robots:** 1

R1 wanders the enclosed arena and reactively switches to Vacuum mode when dirt is detected nearby. Uses `Dirt Nearby?` → `Vacuum` with a wander fallback. Add more dirt while running using the 🟫 Dirt button.

**Key concepts:** Reactive behavior switching, Dirt Nearby? sensor, Vacuum action.

---

### 🔭 Systematic Exploration
**Key:** `sys_explore` | **Robots:** 1

R1 uses `Explore Frontier` to visit all six waypoints in a walled environment, then returns to Base. The Coverage metric climbs as new waypoints are visited.

**What to try:** Add a `Scan` action after each `Explore Frontier` tick. What information gets written to the blackboard?

---

### ∥ Parallel Patrol
**Key:** `parallel_patrol` | **Robots:** 1

Demonstrates the Parallel node: R1 navigates to Goal while Scan runs simultaneously every tick. With threshold P1=1, the Parallel succeeds as soon as either child succeeds.

**What to try:** Change P1 to 2 (require both children to succeed). What happens? Add a third parallel branch with `Battery OK?` — now all three must succeed simultaneously.

---

## ⭐⭐⭐ Advanced Tier

### 🌀 Dynamic Maze
**Key:** `dynamic_maze` | **Robots:** 1

A maze with two moving obstacles. VFH navigation handles moving blockages reactively. The robot sometimes oscillates — observe how the hysteresis parameter affects path stability.

---

### ⏱ Timed Corridor
**Key:** `timed_corridor` | **Robots:** 1

Wall W4 blocks the central corridor from tick 20 to tick 60. R1 must wait for the right window, navigate through, and reach EX2. Uses `Wait` to hold at EX1 until the wall opens.

**What to try:** Remove the Wait and try to navigate through immediately. What happens? Can you use `Obstacle?` with a narrow FoV to detect W4 and gate the navigation dynamically instead of using a fixed wait?

---

### 🚑 Priority Rescue
**Key:** `priority_rescue` | **Robots:** 1

Three victims with different urgency levels. A `Utility Selector` rescues the highest-priority victim first. Utility scores on each branch drive the selection order.

**What to try:** Change the utility scores at runtime using the properties panel while paused. Which victim does the robot now choose first?

---

### ⚖ Utility Demo
**Key:** `utility_demo` | **Robots:** 1

A `Custom Process` node computes utility scores each tick (based on battery, sensor data, and global state) and feeds a `Utility Selector`. The robot dynamically switches between charging, delivery, and exploration.

---

### 👥 Leader-Follower
**Key:** `leader_follower` | **Robots:** 2

R1 (Leader) patrols waypoints P1→P2→P3 and publishes its current position to `/leader_pos`. R2 (Follower) subscribes to that topic and navigates to R1's last known location.

**What to try:** Add a third robot that also subscribes to `/leader_pos` but stays one step behind — creating a convoy.

---

### 🗂 Task Allocation
**Key:** `task_alloc` | **Robots:** 3

Three robots bid for three zones using global BB variables (`/bid_R1`, `/bid_R2`, `/bid_R3`). Each robot sets its bid, waits 3 ticks, then checks for conflicts. If a conflict is detected, the conflicting robot falls through to its fallback zone.

**What to try:** Introduce a 4th robot without a 4th zone — two robots will conflict. How does the BT resolve it? What breaks? Redesign with messaging instead of global BB.

---

### 🗺 Multi-Robot Coverage
**Key:** `coverage` | **Robots:** 3

Three robots explore separate sectors of a partitioned world simultaneously. Each broadcasts a topic when its sector is complete. Demonstrates parallel autonomous execution without coordination overhead.

---

## ⭐⭐⭐⭐ Expert Tier

### 🐝 Swarm Coordination
**Key:** `swarm` | **Robots:** 3

Three robots coordinate zone assignment using broadcast messaging and conflict-aware fallback logic. Full protocol: claim → broadcast → wait → check → navigate → scan → report.

---

### 🚨 Search & Rescue
**Key:** `rescue` | **Robots:** 2

Scout (R1) systematically explores and broadcasts when it finds a victim/package. Medic (R2) listens for the broadcast and responds. Each robot has its own BT tab.

---

### 🍃 Foraging
**Key:** `foraging` | **Robots:** 3

Three robots share one BT and compete to collect five packages scattered around a walled world with a dynamic obstacle. First-come-first-served using `pkg:nearest`.

---

### 📋 Ordered Delivery
**Key:** `ordered_delivery` | **Robots:** 3

Four packages must be delivered strictly in order (P1 → P2 → P3 → P4). A global counter `/next_to_deliver` gates each pickup. Order violations are tracked and displayed in the metrics bar.

---

### 🏃 Adversarial Pursuit
**Key:** `pursuit` | **Robots:** 2

Evader (R1) must reach the Safe Zone while Pursuer (R2) broadcasts its presence. R1 uses `Ally Near?` to detect the pursuer and rush to safety. Demonstrates reactive escape behavior.

---

## ⭐⭐⭐⭐⭐ Graduate Lab

### 🚨 Operation Quick Rescue
**Key:** `operationRescue` | **Robots:** 3 | **Empty BTs — design from scratch**

See the full specification: [Challenge — Operation Quick Rescue](Challenge-Operation-Quick-Rescue)

---

---

# Open-Ended Design Challenges

These challenges have no pre-built BTs. Load a blank canvas or the relevant base scene, then design your own behavior trees. Each is stated as an open problem.

---

## 🧩 Level 1 — Concept Exercises

**D1 — The Frozen Robot**
Your robot navigates to a goal but sometimes gets stuck in a rotation loop near a wall. Design a BT that detects when the robot has been RUNNING for too long without making progress (hint: use `Timeout` or a `Check BB` on a distance counter) and triggers a recovery escape maneuver. How do you define "stuck"? What's the minimum recovery sequence?

**D2 — Smart Charging**
The basic battery guard recharges whenever battery < 25%. Design a smarter policy: the robot should not interrupt a delivery mid-task unless battery is critically low (< 10%), but should proactively recharge between tasks when battery < 50%. How do you distinguish "mid-task" from "between tasks" in a BT?

**D3 — Conditional Patrol**
A robot patrols waypoints A→B→C, but should skip waypoint B if another robot is already there (detected via `Ally Near?`). How do you encode this optional step in a BT? What node types let you skip a step conditionally while still completing the rest?

**D4 — Sensor Fusion**
Design a BT where the robot approaches the light source OR the nearest package, whichever it detects first. If both are detected simultaneously, it should prefer the package. How do you express sensor fusion and priority in a BT? Implement it using only Selector, Sequence, and sensor condition nodes — no Utility Selector.

---

## 🧩 Level 2 — Architecture Challenges

**D5 — The Reluctant Deliverer**
Three packages are scattered in the world, but one of them (marked P_FRAGILE in its label) must never be picked up unless the robot is moving at reduced speed. Design a BT where picking up P_FRAGILE requires checking a BB variable `slow_mode` and setting speed accordingly before approach. How does this affect the structure of the pickup pipeline?

**D6 — Memory vs Reactivity Tradeoff**
Build two versions of a patrol-and-collect robot: (A) using `Mem.Sequence` for persistence, and (B) using plain `Sequence` with reactive replanning each tick. Run both on the same environment. Under what conditions does each perform better? When does Mem.Sequence work against you? Document your observations in BT node notes.

**D7 — Hierarchical Goals**
A robot has three goals: (1) keep battery above 20%, (2) explore all waypoints, (3) collect any visible packages. Design a BT with a strict goal hierarchy where lower-priority goals are only pursued when higher-priority ones are satisfied. How deep can you nest this before the BT becomes hard to read? Refactor using `Cooldown` decorators to reduce redundant checking.

**D8 — Self-Modifying Utility**
Design a BT where a robot starts with equal utility scores on three branches (Explore, Collect, Charge), but dynamically adjusts them using `Utility Change` nodes based on what it discovers. For example: discovering a package increases the Collect score; finding all waypoints decreases the Explore score. Run for 200 ticks and observe how the robot's behavior evolves.

---

## 🧩 Level 3 — Multi-Robot Coordination

**D9 — Handoff Protocol**
Two robots must transfer a package between them without a direct "throw" primitive. R1 picks up the package and carries it to a designated handoff waypoint `HO`. R2 waits at `HO`, picks up the package once R1 drops it, then delivers to the final destination. Design both BTs. How do you synchronize so R2 doesn't try to pick up before R1 drops? What global BB variables or messages do you need?

**D10 — Fault Tolerance**
Three robots are exploring a building. At tick 30, R2's battery dies. Design the BTs so that R1 and R3 detect R2's absence (hint: R2 publishes a `/alive_R2` topic every 5 ticks; if it goes silent, the others notice) and redistribute R2's zone between them. What is the minimum message-passing protocol needed? What happens if R1 also dies?

**D11 — Competitive Foraging**
Four packages, two robots, one collection zone. Both robots compete to collect as many packages as possible. Neither robot knows what the other is doing — no shared BB, no messaging. Design the BTs to maximise individual deliveries while avoiding collisions. Run for 300 ticks. Does a simple `pkg:nearest` strategy beat a planned route? Under what conditions?

**D12 — Convoy Formation**
Three robots must travel from Base to Goal in convoy formation: R1 leads, R2 follows 30px behind R1, R3 follows 30px behind R2. If the leader stops (e.g. obstacle), all followers must wait. If a follower falls more than 60px behind, it must rush to catch up. Design all three BTs. How do you encode distance-keeping without a continuous controller? Use `Ally Near?`, topics, and BB variables.

---

## 🧩 Level 4 — Dynamic Environments

**D13 — The Moving Target**
Place a package with `Dynamic = true, Vx=0.5, Vy=0.3`. The package moves continuously. Design a BT that tracks and intercepts the package — not just navigates to its last known position. How do you handle the case where the package moves out of sensor range mid-approach? Use `Package Near?` sensor readings written to `bb.pkg_x/pkg_y` and `Navigate To: x:...,y:...` to implement pursuit.

**D14 — Doorbell Protocol**
Wall W4 starts hidden and appears at tick 25. Before W4 appears, the fastest route to Goal goes through the corridor. After it appears, the robot must take a detour. Design a BT that uses `Obstacle?` with a narrow forward FoV to detect W4's appearance in real time and seamlessly switch routing — without knowing in advance when the wall will appear. No hard-coded tick numbers allowed.

**D15 — Triage Under Time Pressure**
Three victims appear at ticks 0, 15, and 30 respectively. Each has a timeout: they disappear 25 ticks after appearing if not rescued. One robot must rescue all three. Design a BT that prioritises rescuing the victim closest to expiry, not the closest in distance. How do you encode "urgency" in a BT? Can you do it without `Custom Process`?

---

## 🧩 Level 5 — Graduate Research Questions

**D16 — BT vs FSM**
Implement the same robot behavior (patrol, collect, recharge, rescue) first as a BT in BT Playground, then describe the equivalent Finite State Machine (draw it on paper or use the note fields). Compare: Which is easier to modify? Which handles unexpected events (new obstacle, battery spike) more gracefully? Under what conditions would you choose an FSM over a BT?

**D17 — Utility BT Stability**
Design a Utility BT where the scores are computed from live sensor data each tick. Run it for 300 ticks and observe whether the robot commits to a task or oscillates between tasks. What minimum "commitment hysteresis" is needed to prevent oscillation? Implement it (hint: use a `Cooldown` on the utility-update `Custom Process` node).

**D18 — Emergent Swarm Behavior**
Three robots each run the same simple BT: wander, scan on collision, broadcast location if a package is found, navigate to any broadcast location. No explicit coordination, no shared plan. Run for 500 ticks on a large map with 8 packages. Do the robots cover the map efficiently? What global behavior emerges? Modify the BT minimally to improve coverage — but all three robots must still run the same BT.

**D19 — Composability**
You have three tested sub-BTs: (A) Battery Guard, (B) Package Delivery Pipeline, (C) Zone Exploration. Design a system where any robot can be assigned any combination of these sub-behaviors by setting a global BB variable (`/robot_role = "deliver" | "explore" | "both"`) without modifying the BT itself. How do you use `Check BB` and `Selector` to route between sub-BTs dynamically? What are the limits of this approach?

**D20 — Verifiable BT**
Design a BT for the Patrol & Recharge scenario such that you can formally state and verify (by observation over 200+ ticks) the following property: "The robot always recharges before battery reaches 0%." What conditions on the environment (map size, charging rate, patrol length) guarantee this? Under what environmental parameters does your BT fail to maintain this invariant? Use the BT Success Rate metric and Export Log to collect evidence.

