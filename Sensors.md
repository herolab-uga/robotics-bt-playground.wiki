# Sensors

## Overview

All sensor condition nodes now support **custom range** and **field of view (FoV)**:

| Parameter | Meaning | Default |
|---|---|---|
| P1 = Range | Maximum detection distance in px (0 = use robot's global sensor range) | 0 |
| P2 = FoV° | Detection cone in degrees centred on robot heading (0 = 360° omnidirectional) | 0 |

The global sensor range per robot is configured in the **Sensor** tab (bottom panel). Default: 80px.

---

## Custom Range and FoV

### Examples

```
Obstacle?   P1=0    P2=0     → omnidirectional, full sensor range
Obstacle?   P1=40   P2=90   → 40px range, 90° front cone
Package Near? P1=60  P2=180  → 60px, front half-plane
Victim Near?  P1=100 P2=0    → 100px, all directions
Waypoint Near? P1=A  P2=20  P3=0 → WP "A" within 20px, any direction
```

FoV is measured as a **half-angle** on each side of the robot's heading vector:
- FoV=90° → robot detects objects within ±45° of its forward direction
- FoV=180° → front half-circle
- FoV=360° (or 0) → all directions

---

## Obstacle? ⚠

Detects walls and dynamic obstacles.

| Param | Default | Meaning |
|---|---|---|
| P1 | 0 (sensor range) | Detection radius px |
| P2 | 0 (360°) | FoV cone degrees |

Updates `bb.obstacle = true/false`.

---

## Package Near? 📦

Detects the nearest uncollected package.

| Param | Default | Meaning |
|---|---|---|
| P1 | 0 | Range px |
| P2 | 0 | FoV° |

Writes `bb.package_found`, `bb.pkg_x`, `bb.pkg_y` on SUCCESS.

---

## Waypoint Near? 📍

| Param | Default | Meaning |
|---|---|---|
| P1 | `A` | Waypoint ID |
| P2 | 0 | Range px |
| P3 | 0 | FoV° |

---

## Victim Near? 🧍

| Param | Default | Meaning |
|---|---|---|
| P1 | 0 | Range px |
| P2 | 0 | FoV° |
| P3 | (empty) | ID filter (empty = any victim) |

Writes `bb.victim_id`, `bb.victim_x`, `bb.victim_y` on SUCCESS.

---

## Dirt Nearby? 🟫

| Param | Default | Meaning |
|---|---|---|
| P1 | 20 | Radius px |

No FoV — dirt detection is always omnidirectional (dirt is on the floor, not directional).

---

## TOF Sensor? 📏

Time-of-Flight distance sensor with four directional modes.

| Param | Meaning |
|---|---|
| P1 | Direction: `F` (forward), `B` (back), `L` (left), `R` (right) |
| P2 | Distance threshold px — SUCCESS if object detected within this distance |

---

## Light Level? 🔆

| Param | Meaning |
|---|---|
| P1 | Minimum lux (0 = no lower bound) |
| P2 | Maximum lux (0 = no upper bound) |

SUCCESS when `rob.lightReading` is within [P1, P2]. The light reading is updated every tick from all `Light Source` objects in the world using inverse-square falloff.

Noise is configurable per robot in the **Sensor** tab (0–50%, default 5%).

---

## Scan 📡

A full 360° sensor sweep that updates multiple BB keys at once:

| BB Key | Contents |
|---|---|
| `bb.obstacle` | Obstacle in FOV |
| `bb.package_found` | Uncollected package in FOV |
| `bb.at_goal` | Near current `target_wp` |
| `bb.allies_nearby` | Another robot in comm range |
| `bb.packages_visible` | Count of packages in FOV |
| `bb.obstacle_dist` | Distance to nearest obstacle |

Always returns SUCCESS.

---

## Sensor Tab (Bottom Panel)

The **Sensor** tab shows live readings per robot:
- Battery level
- Sensor range (adjustable slider)
- Comm range (adjustable slider)
- Light noise (adjustable slider)
- Light intensity reading

Changes take effect immediately on the next tick.

