# Multi-Robot Coordination

## Per-Robot BT Tabs

Each robot can be assigned its own independent BT. When a multi-robot challenge is loaded (Swarm, Search & Rescue), separate BT tabs appear automatically:

```
BT 1  |  R1: Scout  |  R2: Medic  |  + 
```

- Each tab has its own canvas, its own root node, and its own BT structure
- All robots tick simultaneously every tick cycle — viewing R2's tab does not pause R1
- Status badges show on whichever tab is currently displayed

### Assigning robots to BTs manually
In the **Robot** dropdown of the sim toolbar (or via the right panel's Robot selector on each node), assign robot indices to BT tabs. Any unassigned robot uses `BT 1`.

### Single shared BT with per-node assignment
Alternatively, in a single BT canvas you can set **Robot** on individual nodes. Set `robotAs=0` on some branches and `robotAs=1` on others. The BT is ticked for all robots but each robot only executes nodes assigned to it (or nodes with `All Robots`).

---

## Messaging

### Send Message ✉
Three delivery modes:

| P1 mode | Reaches |
|---|---|
| `broadcast` | All robots within comm range |
| `range` | Same as broadcast |
| `peer:N` | Specific robot index N only |

`P2` = message content. Use `key=value` format for structured data:
```
P1=broadcast  P2=claim=R1:EX1
P1=peer:1     P2=help=needed
```

### Msg Received? 📨
`SUCCESS` if the robot's inbox contains a message matching `P1`. Inbox is flushed at the end of each tick after all robots have ticked. This guarantees that a message sent in tick T is receivable in tick T+1.

### Wait for coordination
Use `Wait` (P1=2 ticks) after broadcasting to allow messages to arrive before checking for conflicts:

```
Mem. Sequence
├── Set BB: my_zone = EX1
├── Send Message: broadcast claim=R1:EX1
├── Wait: 2                              ← let others' claims arrive
├── Check BB: "claim != R2:EX1"          ← is my zone taken?
└── Navigate To: EX1
```

---

## ROS-style Topics

Topics provide persistent key-value channels:

- **Publish Topic** — writes a value to `/topic_name`; visible to all robots
- **Read Topic** — reads `/topic_name` → `bb[P2]`; `Topic Has?` condition checks existence

Topics persist until overwritten. Useful for status announcements that need to be readable at any future tick.

---

## Global Blackboard

Prefix any key with `/` to use the shared `GLOBAL_PARAMS` store:

```
Set BB  P1=/found_victim  P2=true   # Robot 1 writes
Check BB P1="/found_victim == true"  # Robot 2 reads
```

Both robots access the same `/found_victim` variable. Changes are visible immediately on the same tick (not tick-delayed like messages).

---

## Swarm Conflict Avoidance Protocol

The built-in Swarm challenge demonstrates conflict-free zone assignment:

1. **Claim**: each robot sets its intended zone in a local BB key and broadcasts the claim
2. **Wait**: 2-tick wait allows all broadcasts to arrive
3. **Check**: compare inbox against own claim — if conflict, pick fallback zone
4. **Navigate**: go to confirmed zone

```
# R1 Scout BT (abbreviated):
Mem. Sequence
├── Set BB: my_zone = EX1
├── Send Message: broadcast  claim=R1:EX1
├── Wait: 2
├── Selector
│   ├── Check BB: "claim != R2:EX1 AND claim != R3:EX1"
│   └── Set BB: my_zone = EX3    ← fallback
├── Navigate To: EX1
├── Scan
└── Send Message: broadcast  done=R1:EX1
```

Robot 2 and Robot 3 have symmetric BTs targeting EX2 and EX3 with different fallbacks, ensuring no two robots ever navigate to the same zone simultaneously.

---

## Communication Range

Comm range is configurable per-robot in the **Sensor** tab (bottom panel). The default is 120px world units. Robots outside this range cannot receive each other's broadcasts.

