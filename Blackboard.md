# Blackboard & Variables

## Overview

Each robot has its own **local blackboard** (`rob.bb`) — a key-value store that is private to that robot. All robots share a single **global params** store (`GLOBAL_PARAMS`), accessible with the `/` prefix on any key.

---

## Scoping

| Scope | Variable location | Access |
|---|---|---|
| Local | `rob.bb[key]` | Default for all BB nodes |
| Global | `GLOBAL_PARAMS['/key']` | Prefix key with `/`, or set P3=`global` |

**Examples:**
```
Set BB  P1=score      P2=10          P3=local   → rob.bb.score = 10
Set BB  P1=/score     P2=10                     → GLOBAL_PARAMS['/score'] = 10
Set BB  P1=score      P2=10          P3=global  → GLOBAL_PARAMS['/score'] = 10
Check BB P1="score >= 5"             P2=local   → reads rob.bb.score
Check BB P1="/score >= 5"                       → reads GLOBAL_PARAMS['/score']
```

---

## Blackboard Pane

The **BB** tab at the bottom shows all variables for the selected robot plus global params.

### Manually adding a variable
Click **+ Var** in the BB pane header:
1. Enter a **key name**
2. Enter a **value** (`true`, `false`, a number, or a string)
3. Choose **local** (this robot) or **global** (all robots)
4. Click **Set**

### Editing a variable
Click the value field next to any key — type a new value and press Enter.

### Deleting a variable
Click the **✕** button next to any key.

---

## Standard BB Keys

These keys are written automatically by built-in action/condition nodes:

| Key | Type | Written by |
|---|---|---|
| `battery` | number (0–100) | Tick drain, `Charge` |
| `obstacle` | boolean | `Obstacle?`, `Scan` |
| `package_found` | boolean | `Package Near?`, `Scan` |
| `pkg_x`, `pkg_y` | number | `Package Near?` |
| `carrying` | boolean | `Pick Up`, `Drop Off` |
| `at_goal` | boolean | `Move To`, `Scan` |
| `target_wp` | string | `Navigate To`, `Charge` |
| `victims_found` | number | `Pick Up`, `Rescue Victim` |
| `dirt_cleaned` | number | `Vacuum` |
| `collisions` | number | `Collision Avoid` |
| `victim_id` | string | `Victim Near?` |
| `victim_x`, `victim_y` | number | `Victim Near?` |
| `light_intensity` | number | Automatic per tick |

---

## Check BB — Full Syntax

```
key op value
key op value AND key2 op2 value2
expr1 AND expr2 OR expr3
```

**Precedence:** AND binds tighter than OR (standard logic).

**Value types:** `true`, `false`, `null`, numbers, strings.

**Undefined keys:** treated as `null` — never causes failure.

**Operators:** `>` `<` `>=` `<=` `==` `!=`

---

## Back-chaining Pattern

The standard BT back-chaining (goal-check-first) idiom:

```
Root
└── Selector
    ├── Check BB: "packages_delivered >= 5"   ← are we done?
    └── Sequence                               ← if not, work
        ├── Navigate To: pkg:nearest
        ├── Pick Up
        ├── Navigate To: C
        ├── Drop Off
        └── Increment BB: packages_delivered
```

On each tick, the goal is checked first. If already met, the Sequence is never entered. This is reactive: if something changes (a package is taken by another robot), the check fails and the Sequence re-runs.

---

## Global Variables for Coordination

Use global variables (`/` prefix) to share state across robots:

```
# Robot 1: claim a zone
Set BB  P1=/claim_EX1  P2=R1  P3=global

# Robot 2: check if zone is taken
Check BB  P1="/claim_EX1 == null OR /claim_EX1 == R2"
```

Global params persist for the full run. Reset by clicking **Clear** on the sim or reloading a challenge.

