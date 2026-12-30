# Notes of the large-matcher, run r-2297d466b0

Begun 2026-12-17 14:39. The task:

> Match mouse with human. = relation only.

## 14:39

Plan: mouse (MA) source, human (NCI anatomy) target, = only. Match all 20 mouse parts with grouped, same_only, against whole human, in order 2..19, then 1 and 20. Review unsure pairs briefly by names; finish with find_missing.

## 15:14

All 20 mouse parts matched (grouped, same_only). Fixes by name: macula densa and descending aorta given to the mouse classes with the very same label instead of 'distal convoluted tubule macula densa' and 'dorsal aorta' (embryonic). Unsure pairs (layer vs cell, e.g. Podocyte, Taste_Bud_Cell; Zygomatic_Arch; carpus/tarsus sets vs single bone) left in as unsure for the user. NCI often names a set as single bone (Metacarpal_Bone).

## 15:14

find_missing second look: added digit=Finger/Toe, limb skin/bone, hindlimb bone, arrector pili, tooth substance, and numbered vertebrae (C3-C7, L3-L5, S1-S4, T2-T9 where NCI has them) which the letter matcher missed because NCI writes 'C3_Vertebra'. Artery/vein leftovers (43/30, 73/35 unmatched) not gone through for lack of steps.

## 15:15

The run ended: finished. The pairs are in alignment a-92fcd226e7.
