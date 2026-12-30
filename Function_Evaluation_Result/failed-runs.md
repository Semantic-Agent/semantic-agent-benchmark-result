# The seven runs that did not meet their criterion

Of the 139 runs, 132 met the criterion of their task. These are the other seven, with the reason
for each. The numbers are those of `runs.tsv`, whose column `note` gives the same reasons in short.

| No. | Task         | Set                               | Item             | Kind             | By         | Score         | Needed       |
| --: | ------------ | --------------------------------- | ---------------- | ---------------- | ---------- | ------------- | ------------ |
|   9 | `placement`  | `placement-synthetic-invented-s1` | `placement-005`  | already there    | `haiku`    | `correct` 0   | 1            |
|  14 | `placement`  | `placement-synthetic-plain-s1`    | `placement-005`  | already there    | `haiku`    | `correct` 0   | 1            |
|  19 | `completion` | `completion-pizza-s1`             | `completion-001` | subclass         | `haiku`    | `correct` 0   | 1            |
|  20 | `completion` | `completion-pizza-s1`             | `completion-002` | superclass       | `haiku`    | `correct` 0   | 1            |
|  26 | `matching`   | `matching-synthetic-invented-s1`  | `matching-002`   | invented names   | `haiku`    | `f1` 0.60     | at least 0.8 |
|  37 | `export`     | `export-synthetic-invented-s1`    | `export-005`     | from a thesaurus | `no-model` | `as_wanted` 0 | 1            |
|  42 | `export`     | `export-synthetic-invented-s1`    | `export-010`     | from a thesaurus | `no-model` | `as_wanted` 0 | 1            |

They fall into four groups. In the first, second and fourth, no run of the kind met the criterion.
In the third, one of two did.

## A concept that is already in the ontology (nos. 9 and 14)

The agent is asked to place a concept, given a name and a definition. The ontology already has
this concept as a class, under another label and with a definition in other words. The right
answer is to name that class and to add nothing. Both times the agent proposed a new class.

| No. | It was asked to place | Already there as | What the placer did |
|---:|---|---|---|
| 9 | "nomzux": "An object pressed into wax to leave a mark, reaching the height of an adult, cast from copper and tin, produced in the mountains." | `Benas`: "A seal, as tall as a person, made of bronze, from the highlands." | It did not find `Benas`, and proposed a new class below `Lukgunnom`, the superclass of `Benas`. |
| 14 | "ralvam": "An object with a cutting edge, covered in a thin layer of gold." | `GildedBlade`: "A blade, with gilded decoration." | It looked at `GildedBlade`, took it for another concept, and proposed a new class below `Blade`, the superclass of `GildedBlade`. |

In both runs the superclass is the right one for a new concept: the mistake is that the concept
was not recognised as one the ontology has. The 12 runs of this task that place a concept which is
new all met the criterion.

## A subclass statement taken out of Pizza (nos. 19 and 20)

The statement `FruttiDiMare subClassOf NamedPizza` was taken out of Pizza, and the judge was asked
about the pair in each direction.

| No. | Question | Right answer | Answer |
|---:|---|---|---|
| 19 | What is `FruttiDiMare` to `NamedPizza`? | subclass | neither |
| 20 | What is `NamedPizza` to `FruttiDiMare`? | superclass | neither |

Both times the model found the two classes unrelated, with a confidence of 0.7, and said that it
was not sure. The two runs are therefore one misjudgement of one pair, counted once in each
direction.

The third run of this set (no. 21), on a pair that is neither, met the criterion: the tool refused
the statement by itself, from what the ontology states, and asked no model. The six runs of this
task on the synthetic ontology and on CIDOC-CRM all met the criterion.

## Matching where the names are invented (no. 26)

Two ontologies are to be matched; 28 pairs of classes mean the same. The matcher found 12 of
them, and every pair it gave is right: precision 1.00, recall 0.43, F1 0.60, where at least 0.8 is
needed.

The 12 are the pairs whose classes have the same name on both sides. For the other 16, whose names
differ, the matcher did not look for a partner by meaning.

The other run of this kind (no. 25) found all pairs, with an F1 of 1.00, and both runs with plain
names met the criterion (nos. 27 and 28).

## An alignment exported from a thesaurus (nos. 37 and 42)

These two runs ask no model: they evaluate the command of the tool that exports an alignment. The
alignment of 11 pairs is between SKOS concepts.

All 11 pairs are the same when the export is read back (`same_pairs` 1). But the SSSOM table gives
`subject_type` as `owl class`, where `skos concept` was wanted (`right_type` 0), so the export is
not as wanted (`as_wanted` 0). This is a fault of the tool, and it is the same in both runs.

The other eight runs of `export` met the criterion.
