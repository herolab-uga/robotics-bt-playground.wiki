# Replay, Export, and Test Harness

## Replay

BT Playground Pro saves a full snapshot every tick (up to 300 ticks). Click **⏮ Replay** to enter replay mode:

| Control | Action |
|---|---|
| ⏮ | Jump to tick 0 |
| ◀◀ | Step back 10 ticks |
| ◀ | Step back 1 tick |
| Scrubber | Drag to any tick |
| ▶ | Step forward 1 tick |
| ▶▶ | Step forward 10 ticks |
| Exit Replay | Click ⏮ Replay again (or press ▶ Run) |

During replay, the status badge on each node shows the status at that tick. The BB pane shows the robot states at that tick. The sim shows robot positions at that tick.

A purple **⏮ t:N** badge on the simulator indicates replay mode is active.

---

## Export

Click **⬇ Export ▾** in the topbar:

| Format | Contents |
|---|---|
| `bt_tree.json` | BT nodes, edges, library tabs, robot assignments, global params |
| `bt_sim_config.json` | Environment: walls, waypoints, packages, victims, dirt, charging stations, light sources, collection zones, robot positions |
| `bt_log.json` | Full execution log + all 300 snapshots (enables replay on import) |
| Export All | All three files simultaneously |

---

## Import

Click **⬆ Import**. Drag-drop files or paste JSON. The importer auto-detects type by the `_type` field:

| `_type` | Loaded as |
|---|---|
| `bt_tree` | BT canvas (clears and rebuilds) |
| `bt_sim_config` | Simulation environment |
| `bt_log` | Execution log + snapshots (enables replay) |

Multiple files can be staged and applied in order: sim → bt → log.

---

## Test Harness

Click **🧪 Test** (topbar) to open the scripted test runner.

### APIs

```js
// sim API — control the simulation
sim.placeRobot(idx, x, y, angleDeg);  // teleport robot
sim.robot(idx);                        // snapshot: {x,y,battery,carrying,status,...}
sim.addWaypoint(id, x, y);
sim.addPackage(x, y, label);
sim.clearPackages();
sim.waypointPos(id);                   // {x, y}
await sim.runTicks(n, delayMs);        // run N ticks (async)
sim.reset();

// bt API — control and inspect the BT
bt.loadChallenge(key);                 // 'patrol','delivery','swarm','rescue','utility_demo'
bt.nodeStatuses();                     // {label: status, ...}
bt.nodeStatus(labelOrId);
bt.rootStatus();                       // 'success'|'failure'|'running'|'idle'
bt.step();                             // single tick + log
await bt.run(n, delayMs);

// assert and log
assert(condition, message);            // ✅ or ❌ in output
log(...args);                          // print to harness console
```

### Example script

```js
// Test: robot reaches waypoint A within 25 ticks
bt.loadChallenge('patrol');
await new Promise(r=>setTimeout(r,100)); // wait for load
sim.placeRobot(0, 35, 140, 0);           // start at Base
await sim.runTicks(25);
const r = sim.robot(0);
const dist = Math.hypot(r.x-80, r.y-70);
assert(dist < 15, `Reached A: dist=${dist.toFixed(1)}px`);
log(r);
```

### Built-in Test Suite

Click **▶ Built-in Tests** to run 9 automated tests:
1. Patrol & Recharge loads and validates
2. Root node has exactly 1 child
3. BT reports RUNNING/SUCCESS after 5 ticks (not failure)
4. No stale RUNNING nodes after a tick
5. Robot approaches waypoint A within 15 ticks
6. Battery drains
7. Delivery challenge loads and validates
8. `sim.placeRobot()` API works
9. Dynamic waypoint placement

