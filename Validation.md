# Validation

BT Playground Pro validates the BT structure before every run and after every structural edit (edge add/delete, node delete). Validation errors block execution; warnings are logged but do not block.

---

## Structural Checks

| Check | Error condition |
|---|---|
| **Empty BT** | No nodes on canvas |
| **No Root** | No node of type `root` exists |
| **Multiple Roots (single-robot)** | >1 root with no distinct `robotAs` assignments |
| **Root is a child** | A root node is connected as a child of another node |
| **Root arity** | Root has 0 or >1 children |
| **Loose nodes** | A node is unreachable from every root |
| **Empty composite** | Sequence/Selector/Parallel/etc. has no children |
| **Decorator arity** | Decorator has 0 or >1 children |
| **Cycle** | A directed cycle exists in the tree |
| **Duplicate node IDs** | Two nodes share the same internal ID |

---

## Multi-Robot BTs

For BTs with multiple robots:
- Each root must have a distinct `robotAs` value, **or**
- The challenge uses separate BT tabs (one root per tab, no `robotAs` needed)

If multiple roots have no `robotAs` or share the same value, an error fires.

---

## Live Validation

After any structural edit during a run:
1. Validation re-runs immediately
2. If the tree becomes invalid, the run **halts** with an error message in the log
3. Loose nodes are highlighted with a **pulsing red dashed outline** (`node-loose` CSS class)

---

## Validation Warnings (non-fatal)

- Action node with children (only composites/decorators should have children)
- Condition node with children

Warnings are logged in the console and execution log but do not block the run.

---

## Fixing Common Errors

### "No Root node found"
Drag a `Root` node from the palette → Logic section. Connect it to your top-level composite.

### "Root has no child"
Connect the Root node to a Sequence, Selector, or other composite. Root must have exactly one child.

### "Loose node: X is unreachable"
Node X is not connected to the Root. Either connect it or delete it (click the node → ✕ button).

### "Mem.Sequence has 4 children — decorators take exactly 1"
`Mem.Sequence` and `Mem.Selector` are **composites**, not decorators — they can have any number of children. If this error appears, it means the node was placed when it still had `cat:'decorator'` (a previous version bug now fixed).

### "Duplicate node ID"
Two nodes share an ID. This can happen when copy-pasting from another BT. Delete one and recreate it.

