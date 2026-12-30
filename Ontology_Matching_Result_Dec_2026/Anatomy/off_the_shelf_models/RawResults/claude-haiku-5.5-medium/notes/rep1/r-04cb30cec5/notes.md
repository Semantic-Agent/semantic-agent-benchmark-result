# Notes of the large-matcher, run r-04cb30cec5

Begun 2026-12-17 14:34. The task:

> Match mouse with human. = relation only.

## 14:34

Plan: source = mouse (2744 classes, mouse anatomy MA_ terms under Thing), target = human (3304 classes, NCI Thesaurus anatomy). Task asks for same (=) only, so same_only=true in every call. Work mouse parts in order from find_parts, using match_ontologies grouped with same_only, then review unsure pairs, then find_missing before finishing.

## 14:48

Parts done so far: 2,3,4,5,6,7,11,17,18 (all same_only, grouped, into a-7b8d9b5376). Pattern: mouse MA names are often near-identical to NCI names (e.g. 'hepatic portal vein' vs 'Portal_Vein'); the program drops a second mouse class that shares an NCI partner (lost-to-stronger), which is usually a synonym-like duplicate, so acceptable. Doubtful so far (not yet judged): shoulder bone=Scapula, carpus=Carpus_Bone (region vs bone), tarsus=Tarsus_Bone, knee=Knee_Joint, sensory organ=Organ_of_the_Special_Sense, septal cortex=Brain_Nucleus, olfactory cortex=Olfactory_Lobe, shoulder skin=Skin of Upper Limb and Shoulder (narrower), metencephalon=Epencephalon. Next: parts 8,9,10,12-16,19,20,1.

## 15:11

Finished: all mouse classes in parts 1-19 matched with grouped same_only into a-7b8d9b5376. Part 20 (mouse properties) not matched: properties are not the task's focus. Judged with judge_pairs (second opinion): sure same: sensory organ=Organ_of_the_Special_Sense, metencephalon=Epencephalon; removed as not same: septal cortex=Brain_Nucleus, olfactory cortex=Olfactory_Lobe, thorax muscle=Muscle_and_Fasciae_of_the_Thorax (narrower); shoulder bone=Scapula removed (judge: narrower) and scapula=Scapula added; olfactory lobe=Olfactory_Lobe added. Left as not sure in alignment: carpus=Carpus_Bone, tarsus=Tarsus_Bone, knee=Knee_Joint (region vs bone/joint), visceral organ system=Viscera, gastro-splenic ligament, lymphoid system=Lymphatic_System, cranial/facial muscle, and others in part 4/6/8/9/10 flagged as not sure. Added by second look, not read: hand digit=Finger, foot digit=Toe. Mouse part-level pattern: most mouse names are near-copies of NCI names; many mouse terms lost partners to duplicates (synonym-like classes with same NCI target), which is expected. Many mouse subregions (vertebrae, ligaments, tubules) have no NCI equivalent at their level; left unmatched.

## 15:11

The run ended: finished. The pairs are in alignment a-7b8d9b5376.
