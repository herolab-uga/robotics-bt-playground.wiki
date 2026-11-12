# Utility Behavior Trees

## Overview

BT Playground Pro supports **Utility BTs** — an extension to classical BTs where nodes carry numeric scores that influence execution order and can be computed dynamically.

---

## Utility Scores

Every node has a **utility score** (visible in the node properties panel, range −9999 to +9999). The score is used by `Utility Selector` and `Utility Sequence` to pick execution order.

**Negative values** act as penalties — a branch that is costly or risky can be scored below zero, making it less likely to be selected.

---

## Utility Selector U?

Ticks children in **descending utility score order** each tick. The highest-scoring child is ticked first. If it succeeds, the selector succeeds. If it fails or is running, the next-highest is tried.

**Use:** when you have multiple competing behaviors and want the robot to always try the most valuable option first.

```
Utility Selector
├── [score: 90] Charge branch      ← always tried first when battery low
├── [score: 70] Deliver package    ← second if battery OK
└── [score: 55] Explore            ← fallback
```

---

## Set Utility U=

An action node that sets the **runtime utility score** for use by the parent Utility Selector. Placed as the first child of a Sequence:

```
Utility Selector
├── Sequence
│   ├── Set Utility: 90
│   └── Charge
├── Sequence
│   ├── Set Utility: 70
│   └── Navigate To: pkg:nearest
```

---

## Utility Change ⚡

Modifies another node's utility score dynamically during execution.

| Param | Meaning |
|---|---|
| P1 | Target node label (exact match, e.g. "Navigate To 1") |
| P2 | Operation: `set`, `add`, `sub`, `mul`, `div` |
| P3 | Value (number) or `bb:key` (read from blackboard) |

```
# Increase "Rescue" branch score when victim detected:
Utility Change  P1="Rescue Sequence"  P2=add  P3=50

# Set to a computed value from BB:
Utility Change  P1="Explore Sequence"  P2=set  P3=bb:explore_score
```

---

## Custom Process for Dynamic Scores

Use `Custom Process` to compute scores based on sensor data before the selector runs:

```
Root
└── Sequence
    ├── Custom Process:
    │     bb.u_charge  = bb.battery < 30 ? 90 : bb.battery < 60 ? 40 : 10;
    │     bb.u_deliver = bb.package_found ? 70 : 20;
    │     bb.u_explore = !bb.package_found && bb.battery > 50 ? 55 : 15;
    └── Utility Selector
        ├── Sequence [Set Utility: bb.u_charge]
        │   └── Charge
        ├── Sequence [Set Utility: bb.u_deliver]
        │   └── ...deliver...
        └── Sequence [Set Utility: bb.u_explore]
            └── Explore Frontier
```

---

## Cumulative Utility Display

During execution, the **status badge** on each node shows its cumulative utility score:

```
✓ SUCCESS [+70]
⏳ RUNNING [+45]
✗ FAILURE
```

The score propagates from leaves upward: a composite node's displayed score is `ownScore + sum(active children's scores)`. The Root node's badge shows the **total utility of the entire active subtree** for that tick.

This lets you see at a glance whether the robot is in a high-value or low-value execution state.

