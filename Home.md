# BT Playground Pro — Wiki

Welcome to the BT Playground Pro wiki. Developed at the **[HeRo Lab](https://herolab.uga.edu)**, University of Georgia.

## Pages

| Page | Description |
|---|---|
| [Getting Started](Getting-Started) | Installation, layout, first run, keyboard shortcuts |
| [BT Node Reference](BT-Node-Reference) | All 70+ node types with full parameter documentation |
| [Simulation Environment](Simulation-Environment) | World editor: walls, waypoints, packages, victims, dirt, schedules |
| [Sensors](Sensors) | Customisable range & FoV, TOF, light, victim, dirt detection |
| [Navigation](Navigation) | VFH nav, direct move, wander, patrol, dock, control gains |
| [Blackboard & Variables](Blackboard) | Local vs global scope, Set/Get/Check BB, back-chaining pattern |
| [Multi-Robot Coordination](Multi-Robot-Coordination) | Per-robot BT tabs, messaging, topics, global BB, Swarm protocol |
| [Utility BTs](Utility-BTs) | Utility scores, Utility Selector, Utility Change, cumulative display |
| [Validation](Validation) | Structural checks, error messages, common fixes |
| [Replay and Export](Replay-and-Export) | Scrubber, JSON formats, test harness API |
| [Challenges](Challenges) | All 18 built-in scenes + 20 open-ended design challenges |
| [**Challenge — Operation Quick Rescue**](Challenge-Operation-Quick-Rescue) | ⭐⭐⭐⭐⭐ Full graduate lab specification |

## Quick Links

- [70+ Node Types at a Glance →](BT-Node-Reference#node-quick-reference)
- [Back-chaining with Check BB →](Blackboard#back-chaining-pattern)
- [Per-robot BT tabs →](Multi-Robot-Coordination#per-robot-bt-tabs)
- [Sensor FoV customisation →](Sensors#custom-range-and-fov)
- [Global Search (Ctrl+F) →](Getting-Started#search)
- [Open-ended Design Challenges →](Challenges#open-ended-design-challenges)
- [Operation Quick Rescue spec →](Challenge-Operation-Quick-Rescue)

## Scene Curriculum at a Glance

| Tier | Scenes | Key concepts |
|---|---|---|
| ⭐ Beginner | Hello World, Sequence, Selector, Inverter, Obstacle Reaction | Single-node concepts, tick lifecycle |
| ⭐⭐ Intermediate | Patrol, Delivery, Multi-Delivery, Light Follow, Vacuum, Explore, Parallel | Pipelines, sensors, memory |
| ⭐⭐⭐ Advanced | Dynamic Maze, Timed Corridor, Priority Rescue, Utility Demo, Leader-Follower, Task Alloc, Coverage | Timing, utility, multi-robot |
| ⭐⭐⭐⭐ Expert | Swarm, Rescue, Foraging, Ordered Delivery, Pursuit | Full coordination protocols |
| ⭐⭐⭐⭐⭐ Graduate | Operation Quick Rescue (empty BTs) | Open-ended design |

## Design Challenges (Open-Ended)

20 open-ended problems across 5 levels — no pre-built BTs provided:

| Level | Problems | Focus |
|---|---|---|
| 1 — Concepts | D1–D4 | Recovery, smart charging, conditional steps, sensor fusion |
| 2 — Architecture | D5–D8 | Constraints, memory vs reactivity, goal hierarchy, self-modifying utility |
| 3 — Multi-robot | D9–D12 | Handoff, fault tolerance, competition, convoy |
| 4 — Dynamic envs | D13–D15 | Moving targets, event detection, triage under time pressure |
| 5 — Research | D16–D20 | BT vs FSM, stability, emergence, composability, formal verification |
