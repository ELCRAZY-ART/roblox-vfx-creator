# Place1 • proposed arrangement only

Place 78302726338561, universe 10797400421. Revised-rows.csv supersedes the old proposed coordinates in Groups.csv. Nothing in Studio has moved. All positions are world-axis bounds centers in studs. XYZ deltas apply to pivots by addition in world space. Never substitute the center for the pivot. Each root keeps its original orientation. The bottom of each physical bounds box sits at Y = 5. This is an Edit-mode display proposal. Unanchored geometry may fall in simulation.

| Row | Z | X in order |
|---|---:|---|
| N | −740 | G133 at 690 |
| W1 | −455 | G007 at −640 |
| A | 195 | G008 −785, G010 −365, G009 −20, G011 145, G012 205, G014 265, G131 410, G132 550, G134 640, G135 770 |
| B1 | 345 | G006, G013, G015–G069 from −372 to 985 |
| B2 | 490 | G070–G126 from −295 to 956 |
| W2 | 715 | G136 at −855 |
| D | 795 | G129 −98, G130 375, G127 716, G128 913 |

B1 and B2 use variable spacing. The CSV gives every target center and translation at calculation precision. All 131 roots and 7,197 physical parts are included. No names, parenting, anchors, constraints, attachments, script properties, or content references would change.

## Geometry and particle estimates

Minimum XZ bounds gap 8.44 studs, edge inset 23.51, origin clearance 188.91, G133 clearance from other geometry 675.78. These are BasePart boxes, not rendered mesh or particle extents. The proposed geometry leaves the central practice area clear.

Row-warnings.csv applies the same broad disk calculation as Coverage.md to the new centers. An enabled positive-rate estimate flags 130 root pairs. Each involves G133/5/2/6. Omitting only that disk in a sensitivity check leaves zero flagged pairs. It stays in the plan. Its 2,428-stud disk ignores positive drag of 100. It alone comes within 25 studs of the origin. Forty-nine estimated disks cross a Baseplate edge, two in G007, sixteen in G133 and thirty-one in G136. No simulated collisions or visibility claims. The previous Particle-spread.csv coordinates and flags apply only to the old plan.

## Later move and recovery procedure

1. Require the same place, universe and Edit mode. Protect G001–G005, including the baseplate, terrain, spawn and FireBurst. Protect PurpleCast, PurpleServer and PurpleVisual. Restrict changes to the explicitly matched collection. Recheck the live plate, protected transforms, new roots, links and full hierarchy against the audit. Resolve each root by the recorded session instance ID, then verify its name, class, parent, descendant count, original bounds, and transform. G numbers are snapshot indices only. Debug IDs expire on reopen. If any identity or geometry changes, stop and re-inventory. Never guess by name, duplicate content or child order.
2. Pre-move.json contains 543 identity records including six nonspatial Folder roots and 537 disjoint pivot targets. Every physical part belongs to exactly one target. No complete joint endpoint pair in the existing link audit spans targets. Before any later movement, recheck endpoint identity, including incomplete joints, and take a fresh exact backup of all part CFrames, model pivots, pivot offsets, parent and endpoint references, protected states and attachment local transforms. Keep that backup outside the place. Cancel on a mismatch or if full rollback coverage cannot be established.
3. Open one Studio ChangeHistoryService recording and require a valid recording token before editing. If recording is unavailable, stop. Use one world translation per root. Apply each target's original pivot plus that vector using PivotTo. For folders apply the same vector to every listed disjoint child unit. Do not also move children of a moved model. Keep nonspatial descendants in place. If a linked assembly spans units, abort and redesign the batch.
4. Before committing, compare all expected world transforms, relative transforms, pivots, attachment locals, hierarchy, joint endpoints, script states and protected instances. Check physical positions within 0.001 stud and rotation components within 0.00001. Verify all 131 target bounds and 7,197 parts. Abort if any check fails.
5. On failure, restore all original absolute transforms from the verified backup within the recording, cancel it, then independently recheck against the backup. If a recording cannot be closed or recovery fails, stop without saving and report the mismatches. On success commit one named undo item. Before saving, verify the undo item is the latest operation. Undo only that item if needed and verify the original snapshot. If undo is no longer available, use the exact identity-checked restore data in a fresh recording. Never blindly undo unrelated edits or apply inverse offsets after intervening changes. Saving is a separate later step.
