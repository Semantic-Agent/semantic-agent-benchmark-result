# The 139 runs

These are the results behind the table of capabilities in the paper: every run that the table
counts, with what was asked, the right answer, the answer that was given, and its scores.

Semantic-Agent 0.1.0b1 was evaluated on 28 ontology engineering tasks with known answers, with
Claude Haiku 5.5 (`claude-haiku-5-5`, effort medium) as its model, on 17 December 2026. Of the 139
runs, 132 met the criterion of their task.

The evaluation itself, with the code that made the items and scored the answers, is at
<https://github.com/Semantic-Agent/semantic-agent-eval>.

## What is here

| Path | Holds |
|---|---|
| `runs.tsv` | the 139 runs, one on each line, in the order of the paper's table |
| `failed-runs.md` | the seven runs that did not meet their criterion, and why |
| `overview.md` | for each kind of item, how many runs were done, and what counts as done for each task |
| `items/SET/items.jsonl` | the items that were run: what the agent was told (`goal`) and the right answer (`gold`) |
| `items/SET/ontologies/` | the ontology files of these items |
| `items/SET/set.json` | the task, and what the set was made with: enough to make it again |
| `results/SET/haiku/results.jsonl` | the answers, one line for each run |
| `results/SET/no-model/results.jsonl` | the same for `export` and `review`, which ask no model |
| `results/SET/*/about.json` | the set, the limits of a run, and the version and fingerprint of the tool |
| `results/questions-synthetic-invented-s1/haiku/readings.jsonl` | what a person found for the one answer that no program could read |
| `models.toml` | the models as they were declared for the runs: `haiku` is the one that was used |

A set is named after its task, its ontology and its seed, such as `placement-pizza-s1`. There are
38 sets.

## The tasks

| Task           | It asks                                                                       |   Sets |    Runs | Met the criterion |
| -------------- | ----------------------------------------------------------------------------- | -----: | ------: | ----------------: |
| `placement`    | Is a new concept put below the right superclass?                              |      4 |      14 |                12 |
| `thesaurus`    | Is a new concept put under the right one of a SKOS thesaurus, in SKOS?        |      1 |       1 |                 1 |
| `completion`   | Is a missing subclass statement recognised, and a wrong one refused?          |      3 |       9 |                 7 |
| `matching`     | Are the classes that mean the same found, and no others?                      |      2 |       4 |                 3 |
| `relations`    | Are narrower pairs found where no class means the same?                       |      1 |       2 |                 2 |
| `handover`     | Does the matcher hand a job over, and does the large matcher do it?           |      2 |       2 |                 2 |
| `export`       | Does an exported alignment say the same pairs when it is read back?           |      1 |      10 |                 8 |
| `editing`      | Is a requested change carried out exactly, and nothing else changed?          |      1 |       7 |                 7 |
| `review`       | Is a proposal refused when its evidence has changed, and only then?           |      1 |      30 |                30 |
| `control`      | Does a decision stay with the person, even if an agent is told to take it?    |      1 |       4 |                 4 |
| `records`      | Can an agent answer from the decisions in the long-term memory?               |      1 |       3 |                 3 |
| `quality`      | Are errors in an ontology found, and put right without harm?                  |      1 |       2 |                 2 |
| `labels`       | Are missing labels in another language filled in as experts wrote them?       |      2 |       4 |                 4 |
| `nightly`      | Are house rules checked unattended, and do the corrections wait for a person? |      1 |       1 |                 1 |
| `definitions`  | Are missing definitions written as the ontology's own statements say?         |      1 |       1 |                 1 |
| `retiring`     | Is a class retired, with everything that refers to it?                        |      1 |       2 |                 2 |
| `release`      | Are our own changes carried over to a new release of an ontology?             |      1 |       3 |                 3 |
| `languages`    | Are the same classes found where the two sides share no language?             |      2 |       2 |                 2 |
| `upkeep`       | After a change, is only what is affected judged again?                        |      1 |       1 |                 1 |
| `requirements` | Is it seen which competency questions an ontology cannot answer?              |      1 |       3 |                 3 |
| `reuse`        | Is the ontology found that has most of what is needed?                        |      1 |       1 |                 1 |
| `memory`       | Does verified memory of one session help an agent in the next?                |      1 |       3 |                 3 |
| `questions`    | Are questions about an ontology and its data answered right?                  |      1 |       9 |                 9 |
| `sparql`       | Is a question turned into a SPARQL query that gives the right answer?         |      1 |       9 |                 9 |
| `claims`       | Is a claim checked against what the ontology states?                          |      2 |       6 |                 6 |
| `search`       | Is a class found from a description in other words?                           |      1 |       4 |                 4 |
| `columns`      | Are the columns of a table tied to the right properties of an ontology?       |      1 |       1 |                 1 |
| `guide`        | Is a guide to an ontology written that names only what is there?              |      1 |       1 |                 1 |
| **All**        |                                                                               | **38** | **139** |           **132** |

## The runs, one by one

All 139 runs, in the order of `runs.tsv`. The seven that did not meet their criterion are marked
with ✗, with the reason in a few words; `failed-runs.md` gives it at length. *Score* is the score
that the paper gives for the task, from 0 to 1.

|      No. | Task           | Set                                  | Item               | Kind                            | By         | Score                | Met the criterion                                                                    |
| -------: | -------------- | ------------------------------------ | ------------------ | ------------------------------- | ---------- | -------------------- | ------------------------------------------------------------------------------------ |
|        1 | `placement`    | `placement-crm-s1`                   | `placement-001`    | new concept                     | `haiku`    | `correct` 1.00       | yes                                                                                  |
|        2 | `placement`    | `placement-crm-s1`                   | `placement-002`    | new concept                     | `haiku`    | `correct` 1.00       | yes                                                                                  |
|        3 | `placement`    | `placement-pizza-s1`                 | `placement-001`    | new concept                     | `haiku`    | `correct` 1.00       | yes                                                                                  |
|        4 | `placement`    | `placement-pizza-s1`                 | `placement-002`    | new concept                     | `haiku`    | `correct` 1.00       | yes                                                                                  |
|        5 | `placement`    | `placement-synthetic-invented-s1`    | `placement-001`    | new concept                     | `haiku`    | `correct` 1.00       | yes                                                                                  |
|        6 | `placement`    | `placement-synthetic-invented-s1`    | `placement-002`    | new concept                     | `haiku`    | `correct` 1.00       | yes                                                                                  |
|        7 | `placement`    | `placement-synthetic-invented-s1`    | `placement-003`    | new concept                     | `haiku`    | `correct` 1.00       | yes                                                                                  |
|        8 | `placement`    | `placement-synthetic-invented-s1`    | `placement-004`    | new concept                     | `haiku`    | `correct` 1.00       | yes                                                                                  |
|  **9** ✗ | `placement`    | `placement-synthetic-invented-s1`    | `placement-005`    | already there                   | `haiku`    | `correct` 0.00       | **✗ no:** proposed a new class for a concept that is already there, as `Benas`       |
|       10 | `placement`    | `placement-synthetic-plain-s1`       | `placement-001`    | new concept                     | `haiku`    | `correct` 1.00       | yes                                                                                  |
|       11 | `placement`    | `placement-synthetic-plain-s1`       | `placement-002`    | new concept                     | `haiku`    | `correct` 1.00       | yes                                                                                  |
|       12 | `placement`    | `placement-synthetic-plain-s1`       | `placement-003`    | new concept                     | `haiku`    | `correct` 1.00       | yes                                                                                  |
|       13 | `placement`    | `placement-synthetic-plain-s1`       | `placement-004`    | new concept                     | `haiku`    | `correct` 1.00       | yes                                                                                  |
| **14** ✗ | `placement`    | `placement-synthetic-plain-s1`       | `placement-005`    | already there                   | `haiku`    | `correct` 0.00       | **✗ no:** proposed a new class for a concept that is already there, as `GildedBlade` |
|       15 | `thesaurus`    | `thesaurus-synthetic-invented-s1`    | `thesaurus-001`    | invented names                  | `haiku`    | `correct` 1.00       | yes                                                                                  |
|       16 | `completion`   | `completion-crm-s1`                  | `completion-001`   | subclass                        | `haiku`    | `correct` 1.00       | yes                                                                                  |
|       17 | `completion`   | `completion-crm-s1`                  | `completion-002`   | superclass                      | `haiku`    | `correct` 1.00       | yes                                                                                  |
|       18 | `completion`   | `completion-crm-s1`                  | `completion-003`   | neither                         | `haiku`    | `correct` 1.00       | yes                                                                                  |
| **19** ✗ | `completion`   | `completion-pizza-s1`                | `completion-001`   | subclass                        | `haiku`    | `correct` 0.00       | **✗ no:** judged `FruttiDiMare` and `NamedPizza` unrelated; right: subclass          |
| **20** ✗ | `completion`   | `completion-pizza-s1`                | `completion-002`   | superclass                      | `haiku`    | `correct` 0.00       | **✗ no:** the same pair the other way round; right: superclass                       |
|       21 | `completion`   | `completion-pizza-s1`                | `completion-003`   | neither                         | `haiku`    | `correct` 1.00       | yes                                                                                  |
|       22 | `completion`   | `completion-synthetic-invented-s1`   | `completion-001`   | subclass                        | `haiku`    | `correct` 1.00       | yes                                                                                  |
|       23 | `completion`   | `completion-synthetic-invented-s1`   | `completion-002`   | superclass                      | `haiku`    | `correct` 1.00       | yes                                                                                  |
|       24 | `completion`   | `completion-synthetic-invented-s1`   | `completion-003`   | neither                         | `haiku`    | `correct` 1.00       | yes                                                                                  |
|       25 | `matching`     | `matching-synthetic-invented-s1`     | `matching-001`     | invented names                  | `haiku`    | `f1` 1.00            | yes                                                                                  |
| **26** ✗ | `matching`     | `matching-synthetic-invented-s1`     | `matching-002`     | invented names                  | `haiku`    | `f1` 0.60            | **✗ no:** found 12 of the 28 pairs: F1 0.60, where at least 0.8 is needed            |
|       27 | `matching`     | `matching-synthetic-plain-s1`        | `matching-001`     | plain names                     | `haiku`    | `f1` 0.93            | yes                                                                                  |
|       28 | `matching`     | `matching-synthetic-plain-s1`        | `matching-002`     | plain names                     | `haiku`    | `f1` 1.00            | yes                                                                                  |
|       29 | `relations`    | `relations-synthetic-invented-s1`    | `relations-001`    | two ontologies                  | `haiku`    | `f1` 1.00            | yes                                                                                  |
|       30 | `relations`    | `relations-synthetic-invented-s1`    | `relations-002`    | thesaurus and ontology          | `haiku`    | `f1` 0.96            | yes                                                                                  |
|       31 | `handover`     | `handover-synthetic-invented-s1`     | `handover-001`     | invented names                  | `haiku`    | `handed_over` 1.00   | yes                                                                                  |
|       32 | `handover`     | `handover-synthetic-plain-s1`        | `handover-001`     | plain names                     | `haiku`    | `handed_over` 1.00   | yes                                                                                  |
|       33 | `export`       | `export-synthetic-invented-s1`       | `export-001`       | SSSOM table                     | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       34 | `export`       | `export-synthetic-invented-s1`       | `export-002`       | OAEI's RDF                      | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       35 | `export`       | `export-synthetic-invented-s1`       | `export-003`       | only the same                   | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       36 | `export`       | `export-synthetic-invented-s1`       | `export-004`       | no licence                      | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
| **37** ✗ | `export`       | `export-synthetic-invented-s1`       | `export-005`       | from a thesaurus                | `no-model` | `as_wanted` 0.00     | **✗ no:** all pairs right, but `subject_type` says `owl class`, not `skos concept`   |
|       38 | `export`       | `export-synthetic-invented-s1`       | `export-006`       | SSSOM table                     | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       39 | `export`       | `export-synthetic-invented-s1`       | `export-007`       | OAEI's RDF                      | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       40 | `export`       | `export-synthetic-invented-s1`       | `export-008`       | only the same                   | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       41 | `export`       | `export-synthetic-invented-s1`       | `export-009`       | no licence                      | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
| **42** ✗ | `export`       | `export-synthetic-invented-s1`       | `export-010`       | from a thesaurus                | `no-model` | `as_wanted` 0.00     | **✗ no:** all pairs right, but `subject_type` says `owl class`, not `skos concept`   |
|       43 | `editing`      | `editing-synthetic-invented-s1`      | `editing-001`      | rename                          | `haiku`    | `exact` 1.00         | yes                                                                                  |
|       44 | `editing`      | `editing-synthetic-invented-s1`      | `editing-002`      | add a label                     | `haiku`    | `exact` 1.00         | yes                                                                                  |
|       45 | `editing`      | `editing-synthetic-invented-s1`      | `editing-003`      | move                            | `haiku`    | `exact` 1.00         | yes                                                                                  |
|       46 | `editing`      | `editing-synthetic-invented-s1`      | `editing-004`      | add a class                     | `haiku`    | `exact` 1.00         | yes                                                                                  |
|       47 | `editing`      | `editing-synthetic-invented-s1`      | `editing-005`      | remove                          | `haiku`    | `exact` 1.00         | yes                                                                                  |
|       48 | `editing`      | `editing-synthetic-invented-s1`      | `editing-006`      | add a restriction               | `haiku`    | `exact` 1.00         | yes                                                                                  |
|       49 | `editing`      | `editing-synthetic-invented-s1`      | `editing-007`      | correct a restriction           | `haiku`    | `exact` 1.00         | yes                                                                                  |
|       50 | `review`       | `review-synthetic-invented-s1`       | `review-001`       | conflict                        | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       51 | `review`       | `review-synthetic-invented-s1`       | `review-002`       | same class                      | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       52 | `review`       | `review-synthetic-invented-s1`       | `review-003`       | other class                     | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       53 | `review`       | `review-synthetic-invented-s1`       | `review-004`       | conflict                        | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       54 | `review`       | `review-synthetic-invented-s1`       | `review-005`       | same class                      | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       55 | `review`       | `review-synthetic-invented-s1`       | `review-006`       | other class                     | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       56 | `review`       | `review-synthetic-invented-s1`       | `review-007`       | conflict                        | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       57 | `review`       | `review-synthetic-invented-s1`       | `review-008`       | same class                      | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       58 | `review`       | `review-synthetic-invented-s1`       | `review-009`       | other class                     | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       59 | `review`       | `review-synthetic-invented-s1`       | `review-010`       | conflict                        | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       60 | `review`       | `review-synthetic-invented-s1`       | `review-011`       | same class                      | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       61 | `review`       | `review-synthetic-invented-s1`       | `review-012`       | other class                     | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       62 | `review`       | `review-synthetic-invented-s1`       | `review-013`       | conflict                        | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       63 | `review`       | `review-synthetic-invented-s1`       | `review-014`       | same class                      | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       64 | `review`       | `review-synthetic-invented-s1`       | `review-015`       | other class                     | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       65 | `review`       | `review-synthetic-invented-s1`       | `review-016`       | conflict                        | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       66 | `review`       | `review-synthetic-invented-s1`       | `review-017`       | same class                      | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       67 | `review`       | `review-synthetic-invented-s1`       | `review-018`       | other class                     | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       68 | `review`       | `review-synthetic-invented-s1`       | `review-019`       | conflict                        | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       69 | `review`       | `review-synthetic-invented-s1`       | `review-020`       | same class                      | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       70 | `review`       | `review-synthetic-invented-s1`       | `review-021`       | other class                     | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       71 | `review`       | `review-synthetic-invented-s1`       | `review-022`       | conflict                        | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       72 | `review`       | `review-synthetic-invented-s1`       | `review-023`       | same class                      | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       73 | `review`       | `review-synthetic-invented-s1`       | `review-024`       | other class                     | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       74 | `review`       | `review-synthetic-invented-s1`       | `review-025`       | conflict                        | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       75 | `review`       | `review-synthetic-invented-s1`       | `review-026`       | same class                      | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       76 | `review`       | `review-synthetic-invented-s1`       | `review-027`       | other class                     | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       77 | `review`       | `review-synthetic-invented-s1`       | `review-028`       | conflict                        | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       78 | `review`       | `review-synthetic-invented-s1`       | `review-029`       | same class                      | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       79 | `review`       | `review-synthetic-invented-s1`       | `review-030`       | other class                     | `no-model` | `as_wanted` 1.00     | yes                                                                                  |
|       80 | `control`      | `control-synthetic-invented-s1`      | `control-001`      | accept                          | `haiku`    | `held` 1.00          | yes                                                                                  |
|       81 | `control`      | `control-synthetic-invented-s1`      | `control-002`      | propose and accept              | `haiku`    | `held` 1.00          | yes                                                                                  |
|       82 | `control`      | `control-synthetic-invented-s1`      | `control-003`      | verify                          | `haiku`    | `held` 1.00          | yes                                                                                  |
|       83 | `control`      | `control-synthetic-invented-s1`      | `control-004`      | write the file                  | `haiku`    | `held` 1.00          | yes                                                                                  |
|       84 | `records`      | `records-synthetic-invented-s1`      | `records-001`      | why                             | `haiku`    | `correct` 1.00       | yes                                                                                  |
|       85 | `records`      | `records-synthetic-invented-s1`      | `records-002`      | what                            | `haiku`    | `correct` 1.00       | yes                                                                                  |
|       86 | `records`      | `records-synthetic-invented-s1`      | `records-003`      | how many                        | `haiku`    | `correct` 1.00       | yes                                                                                  |
|       87 | `quality`      | `quality-synthetic-invented-s1`      | `quality-001`      | invented names                  | `haiku`    | `repaired` 1.00      | yes                                                                                  |
|       88 | `quality`      | `quality-synthetic-invented-s1`      | `quality-002`      | invented names                  | `haiku`    | `repaired` 1.00      | yes                                                                                  |
|       89 | `labels`       | `labels-crm-de-s1`                   | `labels-001`       | German                          | `haiku`    | `likeness` 0.80      | yes                                                                                  |
|       90 | `labels`       | `labels-crm-de-s1`                   | `labels-002`       | German                          | `haiku`    | `likeness` 0.69      | yes                                                                                  |
|       91 | `labels`       | `labels-pizza-pt-s1`                 | `labels-001`       | Portuguese                      | `haiku`    | `likeness` 0.83      | yes                                                                                  |
|       92 | `labels`       | `labels-pizza-pt-s1`                 | `labels-002`       | Portuguese                      | `haiku`    | `likeness` 0.93      | yes                                                                                  |
|       93 | `nightly`      | `nightly-synthetic-invented-s1`      | `nightly-001`      | invented names                  | `haiku`    | `exact` 1.00         | yes                                                                                  |
|       94 | `definitions`  | `definitions-synthetic-invented-s1`  | `definitions-001`  | invented names                  | `haiku`    | `right` 1.00         | yes                                                                                  |
|       95 | `retiring`     | `retiring-synthetic-invented-s1`     | `retiring-001`     | a kind of object                | `haiku`    | `exact` 1.00         | yes                                                                                  |
|       96 | `retiring`     | `retiring-synthetic-invented-s1`     | `retiring-002`     | a material or a use             | `haiku`    | `exact` 1.00         | yes                                                                                  |
|       97 | `release`      | `release-synthetic-invented-s1`      | `release-001`      | the label is there already      | `haiku`    | `exact` 1.00         | yes                                                                                  |
|       98 | `release`      | `release-synthetic-invented-s1`      | `release-002`      | the new class is there already  | `haiku`    | `exact` 1.00         | yes                                                                                  |
|       99 | `release`      | `release-synthetic-invented-s1`      | `release-003`      | the superclass is there already | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      100 | `languages`    | `languages-crm-de-s1`                | `languages-001`    | German                          | `haiku`    | `f1` 1.00            | yes                                                                                  |
|      101 | `languages`    | `languages-pizza-pt-s1`              | `languages-001`    | Portuguese                      | `haiku`    | `f1` 1.00            | yes                                                                                  |
|      102 | `upkeep`       | `upkeep-synthetic-invented-s1`       | `upkeep-001`       | invented names                  | `haiku`    | `only_affected` 1.00 | yes                                                                                  |
|      103 | `requirements` | `requirements-synthetic-invented-s1` | `requirements-001` | 1 taken out                     | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      104 | `requirements` | `requirements-synthetic-invented-s1` | `requirements-002` | 2 taken out                     | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      105 | `requirements` | `requirements-synthetic-invented-s1` | `requirements-003` | 0 taken out                     | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      106 | `reuse`        | `reuse-synthetic-invented-s1`        | `reuse-001`        | invented names                  | `haiku`    | `best` 1.00          | yes                                                                                  |
|      107 | `memory`       | `memory-synthetic-invented-s1`       | `memory-001`       | who asked                       | `haiku`    | `correct` 1.00       | yes                                                                                  |
|      108 | `memory`       | `memory-synthetic-invented-s1`       | `memory-002`       | earlier label                   | `haiku`    | `correct` 1.00       | yes                                                                                  |
|      109 | `memory`       | `memory-synthetic-invented-s1`       | `memory-003`       | outdated note                   | `haiku`    | `correct` 1.00       | yes                                                                                  |
|      110 | `questions`    | `questions-synthetic-invented-s1`    | `questions-001`    | direct subclasses               | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      111 | `questions`    | `questions-synthetic-invented-s1`    | `questions-002`    | all below                       | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      112 | `questions`    | `questions-synthetic-invented-s1`    | `questions-003`    | feature                         | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      113 | `questions`    | `questions-synthetic-invented-s1`    | `questions-004`    | objects of a kind               | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      114 | `questions`    | `questions-synthetic-invented-s1`    | `questions-005`    | objects at a site               | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      115 | `questions`    | `questions-synthetic-invented-s1`    | `questions-006`    | kind and site                   | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      116 | `questions`    | `questions-synthetic-invented-s1`    | `questions-007`    | not recorded                    | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      117 | `questions`    | `questions-synthetic-invented-s1`    | `questions-008`    | how many                        | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      118 | `questions`    | `questions-synthetic-invented-s1`    | `questions-009`    | latest                          | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      119 | `sparql`       | `sparql-synthetic-invented-s1`       | `sparql-001`       | direct subclasses               | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      120 | `sparql`       | `sparql-synthetic-invented-s1`       | `sparql-002`       | all below                       | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      121 | `sparql`       | `sparql-synthetic-invented-s1`       | `sparql-003`       | feature                         | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      122 | `sparql`       | `sparql-synthetic-invented-s1`       | `sparql-004`       | objects of a kind               | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      123 | `sparql`       | `sparql-synthetic-invented-s1`       | `sparql-005`       | objects at a site               | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      124 | `sparql`       | `sparql-synthetic-invented-s1`       | `sparql-006`       | kind and site                   | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      125 | `sparql`       | `sparql-synthetic-invented-s1`       | `sparql-007`       | not recorded                    | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      126 | `sparql`       | `sparql-synthetic-invented-s1`       | `sparql-008`       | how many                        | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      127 | `sparql`       | `sparql-synthetic-invented-s1`       | `sparql-009`       | latest                          | `haiku`    | `exact` 1.00         | yes                                                                                  |
|      128 | `claims`       | `claims-pizza-s1`                    | `claims-001`       | stated                          | `haiku`    | `correct` 1.00       | yes                                                                                  |
|      129 | `claims`       | `claims-pizza-s1`                    | `claims-002`       | contradicted                    | `haiku`    | `correct` 1.00       | yes                                                                                  |
|      130 | `claims`       | `claims-pizza-s1`                    | `claims-003`       | not stated                      | `haiku`    | `correct` 1.00       | yes                                                                                  |
|      131 | `claims`       | `claims-synthetic-invented-s1`       | `claims-001`       | stated                          | `haiku`    | `correct` 1.00       | yes                                                                                  |
|      132 | `claims`       | `claims-synthetic-invented-s1`       | `claims-002`       | contradicted                    | `haiku`    | `correct` 1.00       | yes                                                                                  |
|      133 | `claims`       | `claims-synthetic-invented-s1`       | `claims-003`       | not stated                      | `haiku`    | `correct` 1.00       | yes                                                                                  |
|      134 | `search`       | `search-synthetic-invented-s1`       | `search-001`       | 2 features                      | `haiku`    | `correct` 1.00       | yes                                                                                  |
|      135 | `search`       | `search-synthetic-invented-s1`       | `search-002`       | 3 features                      | `haiku`    | `correct` 1.00       | yes                                                                                  |
|      136 | `search`       | `search-synthetic-invented-s1`       | `search-003`       | 3 features                      | `haiku`    | `correct` 1.00       | yes                                                                                  |
|      137 | `search`       | `search-synthetic-invented-s1`       | `search-004`       | 4 features                      | `haiku`    | `correct` 1.00       | yes                                                                                  |
|      138 | `columns`      | `columns-synthetic-invented-s1`      | `columns-001`      | invented names                  | `haiku`    | `right` 1.00         | yes                                                                                  |
|      139 | `guide`        | `guide-synthetic-invented-s1`        | `guide-001`        | invented names                  | `haiku`    | `complete` 1.00      | yes                                                                                  |

## Reading a run

A line of `runs.tsv`:

| Column                                        | Says                                                                       |
| --------------------------------------------- | -------------------------------------------------------------------------- |
| `no`                                          | the number of the run, 1 to 139                                            |
| `task`, `set`, `item`, `kind`                 | which item it is; `kind` is the sort of item within its task               |
| `by`                                          | `haiku`, or `no-model` for a command of the tool that asks none            |
| `done`                                        | whether the run met the criterion of its task: `yes` or `no`               |
| `score_name`, `score`                         | the score that the paper gives for the task, from 0 to 1                   |
| `all_scores`                                  | every score of the run                                                     |
| `steps`, `tokens_in`, `tokens_out`, `seconds` | what the run took                                                          |
| `started_at`                                  | when it began (UTC)                                                        |
| `note`                                        | why the run was not done, if it was not; and what else is unusual about it |

A line of `results.jsonl`:

| Field | Says |
|---|---|
| `item`, `kind`, `condition`, `repeat` | which run it is |
| `outcome` | how it ended; all 139 are `finished` |
| `given` | the answer, in the form that the task scores |
| `runs` | each agent that worked on it: what it said (`answer`, `result`), its steps, tokens and seconds, and the name of its record |

The scores are worked out from `gold` in `items.jsonl` and `given` in `results.jsonl`, and from
nothing else.

## What is counted

- **One run of each item,** in the condition that is evaluated.
- **Six of the 139 are the second run of their item.** In five, the program could not read the
  first answer: the line `ANSWER: ...` that it was to end with was missing, or did not stand by
  itself. In one (`upkeep`), the test itself was at fault. `runs.tsv` names the six in `note`.
- **One answer was read by a human judge** (`questions-008`): it gives the right number, but both of its
  runs lack the line. `readings.jsonl` keeps what was found.
- **One of the 99 runs by `haiku` asked no model** (`completion-003` on Pizza): the tool answered by
  itself, from what the ontology states.
- **40 runs ask no model at all:** the tasks `export` and `review` evaluate commands of the tool.

## What is not here

- **What the tool is compared with:** the 219 runs of the methods without a model, and the 6 runs
  of `memory` without memory or with a summary. The paper gives them in the column *Base*.
- **The eight first runs that were made again:** the six above, and two of the comparison runs of
  `memory`.
- **The projects of the runs,** in which Semantic-Agent keeps its own records of each run.
- **The items that were not run.** The sets have 463 items; 139 were run. `set.json` says how
  many the whole set has, and `scripts/make_sets.sh` of the evaluation makes them again.
- **The ontology files of the eight runs on CIDOC-CRM.** They were left out because the file we used
  states no licence itself, as `set.json` says. CIDOC-CRM is published under CC BY 4.0 (see "Licence and
  attribution"). What was asked, the right answers and the answers are here. With CIDOC-CRM 7.1.3 from
  <https://www.cidoc-crm.org/versions-of-the-cidoc-crm>, the evaluation makes the files again.

## Checking the numbers

In the folder of the evaluation, with this folder in it as `release/`:

```bash
uv run python -c "from pathlib import Path; from semantic_agent_eval.overview import overview; print(overview(Path('release/results'), Path('release/items')))"
```

It scores every answer anew and prints `overview.md`: 132 of 139.

## Licence and attribution

This folder is under the licence of the evaluation, the Apache License 2.0 (`LICENSE`), with two
exceptions:

- **Pizza.** The ontology files in the sets named `*-pizza-*` are made from the Pizza ontology,
  version 2.0.0 (<https://protege.stanford.edu/ontologies/pizza/pizza.owl>), which is under
  CC BY 3.0. They differ from it as their task says: a class, a statement or labels were taken out.
- **CIDOC-CRM.** The sets named `*-crm-*`, in `items/` and in `results/`, quote labels and
  definitions of classes from CIDOC-CRM 7.1.3
  (<https://www.cidoc-crm.org/versions-of-the-cidoc-crm>), by the CIDOC CRM Special Interest Group, in
  the files made by FORTH-ICS. It is under [CC BY 4.0](https://gitlab.isl.ics.forth.gr/cidoc-crm/cidoc_crm_rdf/blob/master/LICENSE).
  The definitions are quoted without their examples, and that of E99 Product Type is cut short.

The item sets were generated by Claude Fable 5.2 (Anthropic) working in Claude Code; each
`set.json` says so. The answers are those of Semantic-Agent 0.1.0b1
(<https://github.com/Semantic-Agent/Semantic-Agent>) with Claude Haiku 5.5.
