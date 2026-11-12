# Simulation Environment

## World

The simulation world is an infinite 2D plane with pan/zoom. Place any objects anywhere — the robot world boundary is effectively unlimited. The default view fits a ~400×200px area, but robots can navigate far beyond.

---

## Object Types

### Walls ⬛ / ⭕
- **Rectangular walls**: drag to draw; set width, height, label
- **Circular obstacles**: drag from centre; set radius
- Both are physical — robots cannot pass through; `Navigate To` avoids them
- Set **hidden** in properties to make a wall appear mid-run (Schedule tab)

### Dynamic Obstacles 🔄
Bouncing rectangular objects with configurable velocity (`Vx`, `Vy` px/tick). They are physical obstacles for navigation and sensor detection. Click properties to toggle on/off and set velocity.

### Waypoints 📍
Named positions (ID required, e.g. `A`, `Base`, `EX1`). Not physical obstacles — robots pass through them. Used as `Navigate To` targets and by `Waypoint Near?` sensor.

**Standard IDs used in challenges:** `Base`, `A`, `B`, `C`, `EX1`, `EX2`, `EX3`, `D`

### Charging Stations 🔌
Physical docking locations for the `Charge` action. Each station has an **ID**, **charge rate** (%/tick), and position. Robots navigate to them and recharge.

### Packages 📦
Items that can be picked up (`Pick Up`) and delivered (`Drop Off`). Properties:
- **Label** — displayed name and used by `pkg:nearest`, `pkg:LABEL` nav targets
- **Dynamic** — checkbox to make it move with Vx/Vy velocity
- **Vx/Vy** — velocity for dynamic mode

When dropped inside a **Collection Zone**, the package is counted as delivered (zone counter increments). When dropped elsewhere, a new uncollected package appears at the drop location.

### Collection Zones 🏁
Rectangular delivery areas. Each zone tracks `collected` count. Robots auto-deliver when entering while carrying (even without a `Drop Off` node). Configure label, color, and capacity.

### Light Sources 💡
Point light emitters with configurable intensity, radius, and color. The light sensor (`Light Level?`) reads additive intensity from all sources using inverse-square falloff. Useful for gradient-following challenges.

### Victims 🧍
Animated human figures. Each has an ID, label, color, optional dynamic movement. Detected by `Victim Near?`, rescued by `Rescue Victim`. Once rescued, the figure disappears and `bb.victims_found` increments.

Right-click to configure; enable **Dynamic** + set Vx/Vy for moving victims.

### Floor Dirt 🟫
Non-physical dirt patches scattered on the floor. Click the **🟫 Dirt** sim toolbar button, then click anywhere to scatter a cluster (3–6 patches). Detected by `Dirt Nearby?`, cleaned by `Vacuum`. Eraser mode removes them.

---

## Object Properties

**Right-click** any object in the simulator to open its property panel. Most objects support:
- Position (X, Y)
- Label / ID
- Size (walls, zones)
- Dynamic mode (packages, victims, obstacles)
- Velocity (Vx, Vy)
- Schedule (appear/disappear at tick ranges)

---

## Schedules

In the right-click property panel, the **Schedule** tab lets you define timed events:
- **Wait ticks** — object appears after N ticks from run start
- **Timeout ticks** — object disappears after N more ticks

This enables time-varying environments (a wall that appears after 20 ticks, a package that disappears after 15 ticks).

---

## Sim Toolbar Reference

| Button | Mode | Action |
|---|---|---|
| 👁 View | Pan/zoom | Right-click objects for properties; drag robots to reposition |
| ⬛ Wall | Draw | Drag to define rect wall |
| ⭕ Circle | Draw | Drag from centre to edge for circular obstacle |
| 🔄 Dyn | Place | Click to place dynamic obstacle |
| 📍 WP | Place | Click to place waypoint; dialog prompts for ID |
| 🔌 CS | Place | Click to place charging station |
| 💡 LS | Place | Click to place light source |
| 🏁 CZ | Draw | Drag to define collection zone |
| 📦 Pkg | Place | Click to place package |
| 🧍 Victim | Place | Click to place victim |
| 🟫 Dirt | Scatter | Click to scatter dirt cluster |
| ✕ Erase | Erase | Click any object to delete it |

---

## Robot Visuals

Each robot is rendered with:
- 4 corner wheels (spin animation while moving)
- Body gradient + status light (color-coded by BT result)
- Direction arrow
- FOV cone (sensor range)
- Dashed trail (last 500 positions, sampled every 3 ticks)
- Carrying animation (bobbing package above robot when `bb.carrying = true`)
- Glow effect (`Light Up` action)
- Vacuum swirl animation

