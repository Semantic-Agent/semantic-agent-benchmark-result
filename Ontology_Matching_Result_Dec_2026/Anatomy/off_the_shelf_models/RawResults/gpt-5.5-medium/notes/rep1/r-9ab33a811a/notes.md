# Notes of the large-matcher, run r-9ab33a811a

Begun 2026-12-17 15:19. The task:

> Match mouse with human. = relation only.

## 15:20

Plan: match mouse to human as source=mouse, target=human with same_only=true throughout, using grouped matching only. The smaller ontology is mouse and find_parts cut it into 20 source parts. I will start with broad/top and high-yield organ-system/anatomical branches (parts 1–8), then CNS/sensory/epithelial/respiratory and fluids/substances (parts 9–16), then vascular parts (17–19), and properties (20). I will not restrict the human side by part, because candidates are spread across many human parts. I will leave unsure grouped matches in place unless the names/reason or quick describe_entity checks show they are wrong; I will read entities only for doubtful pairs that cannot be settled from the grouped reason/name. Before finishing I will run find_missing after the last matching and add only clear missing equivalences.

## 15:21

After part 2 (organ systems): kept the grouped same-only alignment a-6b4dacfa93. Two unsure pairs were left in place: gastro-splenic ligament = Gastrosplenic Omentum, because the labels name the same commonly recognized structure despite ligament/omentum hierarchy wording; sensory organ system = Special Sense Organ System, because the labels point to the same sense-organ system concept. Narrower/broader choices such as yellow elastic cartilage vs elastic cartilage and digestive system vs gastrointestinal system were not kept under same_only.

## 15:26

After part 3 (muscles): left the only unsure same-only pair triceps brachii = Triceps in place, judging by the labels/reason only; in anatomical naming “triceps” usually denotes triceps brachii. One unmatched name, rhomboid, had no written candidate, and heart myocardium lost to the stronger general myocardium pair as expected.

## 15:35

After part 4 (mixed sensory/skin/CNS branches): I read both sides for the two unsure pairs. I removed retrohippocampal cortex = Parahippocampal Gyrus because mouse has it as a neocortex region while human has a cerebral gyrus; the extents are not clearly the same. I also removed skin apocrine gland = Apocrine Sweat Gland because mouse places skin apocrine gland as a sibling of sweat gland, whereas the human class is explicitly a sweat gland. Other lost/general pairs such as upper arm vs arm were appropriately not kept.

## 15:37

After part 5 (nerves): I read the only unsure pair, accessory XI nerve spinal component = Spinal Accessory Nerve. Mouse defines it as a spinal nerve component of accessory XI; human gives a sparse class labeled Spinal Accessory Nerve. I left it in place because the label is the usual name for that spinal/accessory nerve structure, but it should be a user review item because the human hierarchy gives little confirmation.

## 15:43

After part 6 (metencephalon/ear/GI and mixed branches): no unsure pairs were reported. The lost partners were mostly expected more-specific alternatives losing to a general exact label (e.g., osseous canal/cochlea to canal/cochlea, myelencephalon to medulla oblongata where medulla was stronger). No changes to plan.

## 15:44

After part 7 (trunk organs): no unsure pairs. The vesicular gland alternative lost to the clearer seminal vesicle match, consistent with same-only matching.

## 15:51

After part 8 (oral/joint/early vascular/mixed branches): I read common dorsal aorta and Descending Aorta and removed that pair. The mouse class is an embryonic/common dorsal aorta part, while the human class is an aortic segment; the match may be related developmentally but is not a safe exact equivalence. Other alternatives such as radio-carpal joint vs wrist joint resolved to clearer exact-label pairs.

## 16:00

After part 9 (thalamic/cortical/lymphoid mixed branches): I read the uncertain medial thalamic group, Trigeminal Nucleus, and lymph node secondary follicle cases. I removed medial thalamic group = Dorsomedial Nucleus of the Thalamus because a group is not safely identical to that specific nucleus. I removed lymph node secondary follicle = Lymph Node Germinal Center because a secondary follicle is not safely identical to just the germinal center. I left trigeminal V nucleus = Trigeminal Nucleus because the labels describe the same fifth-nerve nucleus and the human class has too little hierarchy to contradict it.

## 16:08

After part 10 (visual cortex/cranial nerve branches/inner ear/midgut range): no unsure pairs were reported. A general “principal nucleus” lost to the clearer trigeminal V principal sensory nucleus match; several names with no written candidate remain unmatched.

## 16:12

After part 11 (bone): no unsure pairs. Competing labels such as foot digit bone and pelvis bone lost to clearer existing phalanx/pelvic girdle bone partners.

## 16:22

After part 12 (epithelia/retina/lacrimal/GI mixed branches): no unsure pairs. Lost/not-kept alternatives were clearer synonym/general-name cases such as retina lamina vs retina layer and bowel vs intestine.

## 16:33

After part 13 (tongue/kidney/respiratory tissue range): I read the human renal afferent/efferent vessel classes and the mouse afferent/efferent arterioles. I left both uncertain pairs in place because in kidney anatomy these named afferent/efferent vessels generally denote the glomerular arterioles, but the human labels are less specific and should be reviewed.

## 16:42

After part 14 (respiratory/nerve/muscle-tissue/cavity branches): no unsure pairs were reported. Many not-kept cases were duplicate tissue/trunk/region labels where a clearer general class was already paired.

## 16:50

After part 15 (body fluids/substances, urinary and hepatobiliary range): no unsure pairs. Duplicate/near-duplicate kidney, urethral, duct, mouth/oral cavity and sebaceous gland labels were suppressed where an existing clearer partner already occupied the human class.

## 16:54

After part 16 (bile duct/larynx/intestine/limb/CNS tail): no unsure pairs. A few labels were not kept because existing clearer equivalents had already taken the human target (e.g., larynx mucous gland and bowel wall). Moving next to the vascular source parts 17–19.

## 16:59

After part 17 (arteries): I read ulnar artery palmar branch and Deep Palmar Artery. Human places Deep Palmar Artery under ulnar artery branch, supporting the equivalence, but the labels are not identical, so I left it in place as a user-review item. Other vascular near-synonyms lost to clearer exact labels as expected.

## 17:08

After part 18 (veins): I read ulnar collateral vein and Common Ulnar Vein and removed the pair because collateral vs common ulnar vein are not safe exact equivalents. Other venous losses were synonym/older-name cases resolving to a clearer kept class, such as adrenal/suprarenal and hypogastric/internal iliac.

## 17:08

After part 19 (general blood vessel and tail-vessel branches): no unsure pairs. Only two exact pairs were added; a thoracic cavity vein duplicate was not kept because thoracic vein was already aligned. I am now matching the metadata/top/property parts that were skipped or not recorded before the alignment existed.

## 17:08

After parts 20 and 1: properties/top metadata were matched into the existing alignment. Part 20 added one clear property pair; three mouse-specific/undefined properties had no written counterpart. Part 1 had no same-only pair beyond shared-IRI entities and one judged-none item, but it is now recorded as looked at in the alignment.

## 17:09

From the find_missing second look, I added only clear exact equivalences judged by their labels and the hierarchy context: hand digit=Finger, foot digit=Toe, arrector pili smooth muscle=Erector Muscle of the Hair, and numbered vertebrae where the mouse and human labels identify the same C/L/S/T vertebral level. I did not add broader regional/tissue candidates such as tail vs coccyx, body cavity/lining vs tissue, broad vessel/muscle/bone regions, or classes where the human candidate was a type/category rather than the same anatomical structure.

## 17:09

Final check: after adding the clear missing digit, arrector-pili, and numbered-vertebra pairs, find_missing reports nothing not looked at. I paged the second-look results through offset 101; I did not add the remaining candidates because they are broad categories, regional/tissue groupings, or ambiguous neighboring anatomy rather than exact same-class matches. The retained not-sure items for user review are mainly label/hierarchy ambiguity cases: gastro-splenic ligament/Gastrosplenic Omentum, sensory organ system/Special Sense Organ System, triceps brachii/Triceps, accessory XI nerve spinal component/Spinal Accessory Nerve, trigeminal V nucleus/Trigeminal Nucleus, renal afferent/efferent arteriole/Renal Afferent/Efferent Vessel, and ulnar artery palmar branch/Deep Palmar Artery.

## 17:09

The run ended: finished. The pairs are in alignment a-6b4dacfa93.
