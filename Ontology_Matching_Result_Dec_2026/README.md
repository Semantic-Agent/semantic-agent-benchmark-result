# Ontology matching results, December 2026

These are the results of [Semantic-Agent](https://github.com/Semantic-Agent/Semantic-Agent) on two
tracks of the [Ontology Alignment Evaluation Initiative](https://oaei.ontologymatching.org/) (OAEI):

| Track | Task | Models | Runs | Best F1 |
|---|---|---:|---:|---|
| [Digital Humanities](#digital-humanities) | 8 test cases, small multilingual vocabularies | 10 | 480 | 0.8056, Claude Fable 5.2 (`judge-off`) |
| [Anatomy](#anatomy) | adult mouse anatomy with human anatomy | 3 | 3 | 0.955, Claude Opus 5.5 |

**These are our own runs, not official OAEI 2026 results.** We scored them with our own scripts, which follow
the OAEI's way of scoring. Before publishing these results, we checked the scripts against **OAEI 2026**. 

The test cases and the reference alignments are the work of the OAEI, its track organisers and the
makers of the benchmarks: see [Credits](#credits).

## Digital Humanities

Ten models matched the track's eight test cases three times in each of two settings. With `judge-on`, the
matcher may ask a second opinion from the same model on pairs it is unsure of; with `judge-off`, it may
not.

Each cell gives precision (P), recall (R) and **F1**, each averaged over the three runs. *Mean* is the
average over the eight test cases, and the table is sorted by its F1.

| Model and setting | | Mean | `arch1` | `arch2` | `arch3` | `arch4` | `cult1` | `cult2` | `dhcs1` | `dhcs2` |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Claude Fable 5.2<br>`judge-off` | P<br>R<br>**F1** | 0.8147<br>0.8149<br>**0.8056** | 0.8963<br>0.8000<br>**0.8437** | 0.5498<br>0.7843<br>**0.6456** | 0.8889<br>1.0000<br>**0.9394** | 0.9444<br>0.8889<br>**0.9141** | 0.6717<br>0.8526<br>**0.7497** | 0.8952<br>0.8156<br>**0.8492** | 0.8593<br>0.8000<br>**0.8281** | 0.8121<br>0.5778<br>**0.6749** |
| Claude Opus 5.5<br>`judge-off` | P<br>R<br>**F1** | 0.8526<br>0.7781<br>**0.8040** | 0.9630<br>0.7667<br>**0.8515** | 0.6212<br>0.7255<br>**0.6675** | 0.7937<br>1.0000<br>**0.8838** | 0.9697<br>0.7500<br>**0.8422** | 0.7352<br>0.8013<br>**0.7668** | 1.0000<br>0.7589<br>**0.8629** | 0.8880<br>0.8000<br>**0.8400** | 0.8505<br>0.6222<br>**0.7177** |
| Claude Fable 5.2<br>`judge-on` | P<br>R<br>**F1** | 0.8057<br>0.8093<br>**0.7995** | 0.7556<br>0.8000<br>**0.7758** | 0.5690<br>0.7451<br>**0.6443** | 0.7937<br>1.0000<br>**0.8838** | 0.9394<br>0.8333<br>**0.8827** | 0.7209<br>0.8462<br>**0.7767** | 0.9820<br>0.7943<br>**0.8778** | 0.8630<br>0.8333<br>**0.8474** | 0.8222<br>0.6222<br>**0.7072** |
| Claude Opus 5.5<br>`judge-on` | P<br>R<br>**F1** | 0.8737<br>0.7478<br>**0.7990** | 0.9630<br>0.8000<br>**0.8733** | 0.5968<br>0.7255<br>**0.6548** | 1.0000<br>0.8667<br>**0.9259** | 0.8993<br>0.7500<br>**0.8166** | 0.7412<br>0.7885<br>**0.7640** | 1.0000<br>0.7518<br>**0.8576** | 0.9153<br>0.7000<br>**0.7905** | 0.8741<br>0.6000<br>**0.7091** |
| `inkling-2-mini-1m`<br>`judge-on` | P<br>R<br>**F1** | 0.8566<br>0.7587<br>**0.7986** | 0.9213<br>0.7667<br>**0.8363** | 0.5759<br>0.5294<br>**0.5481** | 1.0000<br>1.0000<br>**1.0000** | 0.9441<br>0.9167<br>**0.9287** | 0.6972<br>0.6987<br>**0.6977** | 0.9653<br>0.7801<br>**0.8625** | 0.8963<br>0.8667<br>**0.8807** | 0.8524<br>0.5111<br>**0.6352** |
| `inkling-2-mini-1m`<br>`judge-off` | P<br>R<br>**F1** | 0.8548<br>0.7571<br>**0.7945** | 0.9327<br>0.8333<br>**0.8727** | 0.6321<br>0.5686<br>**0.5854** | 1.0000<br>1.0000<br>**1.0000** | 0.8561<br>0.8333<br>**0.8442** | 0.7261<br>0.5962<br>**0.6413** | 0.9902<br>0.7589<br>**0.8580** | 0.9024<br>0.9333<br>**0.9156** | 0.7987<br>0.5333<br>**0.6385** |
| Claude Haiku 5.5<br>`judge-off` | P<br>R<br>**F1** | 0.8594<br>0.6617<br>**0.7314** | 0.8519<br>0.6333<br>**0.7135** | 0.4303<br>0.5686<br>**0.4859** | 0.9333<br>0.8000<br>**0.8593** | 1.0000<br>0.6667<br>**0.7980** | 0.7015<br>0.7372<br>**0.7187** | 1.0000<br>0.7660<br>**0.8675** | 0.9583<br>0.6333<br>**0.7560** | 1.0000<br>0.4889<br>**0.6526** |
| `qwen4-35b-a3b-1m`<br>`judge-off` | P<br>R<br>**F1** | 0.8402<br>0.6232<br>**0.6981** | 0.9167<br>0.5667<br>**0.6944** | 0.6010<br>0.4902<br>**0.5366** | 1.0000<br>0.7333<br>**0.8201** | 0.9333<br>0.7500<br>**0.8312** | 0.6619<br>0.6795<br>**0.6703** | 0.9795<br>0.6879<br>**0.8081** | 0.8250<br>0.7667<br>**0.7926** | 0.8042<br>0.3111<br>**0.4318** |
| Claude Haiku 5.5<br>`judge-on` | P<br>R<br>**F1** | 0.8739<br>0.6088<br>**0.6952** | 1.0000<br>0.6333<br>**0.7712** | 0.4795<br>0.5294<br>**0.4951** | 0.8611<br>0.6667<br>**0.7157** | 1.0000<br>0.7500<br>**0.8571** | 0.7360<br>0.6667<br>**0.6946** | 0.9889<br>0.6241<br>**0.7649** | 0.9259<br>0.6667<br>**0.7701** | 1.0000<br>0.3333<br>**0.4928** |
| `qwen4-35b-a3b-1m`<br>`judge-on` | P<br>R<br>**F1** | 0.8095<br>0.5796<br>**0.6654** | 0.9524<br>0.6000<br>**0.7320** | 0.6245<br>0.4902<br>**0.5491** | 0.9333<br>0.8000<br>**0.8593** | 0.9722<br>0.7778<br>**0.8579** | 0.5327<br>0.4359<br>**0.4762** | 1.0000<br>0.5887<br>**0.7380** | 0.7944<br>0.6333<br>**0.6972** | 0.6667<br>0.3111<br>**0.4133** |
| `bienenelfe-1.1-1m`<br>`judge-off` | P<br>R<br>**F1** | 0.8658<br>0.5614<br>**0.6510** | 1.0000<br>0.6333<br>**0.7745** | 0.6017<br>0.3137<br>**0.4003** | 0.7825<br>0.9333<br>**0.8475** | 0.8808<br>0.8056<br>**0.8404** | 0.8046<br>0.3013<br>**0.4219** | 0.8983<br>0.4043<br>**0.5509** | 1.0000<br>0.7000<br>**0.8125** | 0.9583<br>0.4000<br>**0.5600** |
| `qwen3.5-27b-full`<br>`judge-off` | P<br>R<br>**F1** | 0.8285<br>0.5228<br>**0.6175** | 1.0000<br>0.7000<br>**0.8208** | 0.4358<br>0.2157<br>**0.2842** | 0.7111<br>0.8000<br>**0.7515** | 0.8917<br>0.6944<br>**0.7788** | 0.8361<br>0.2885<br>**0.4118** | 0.9509<br>0.5390<br>**0.6874** | 0.9583<br>0.5667<br>**0.6876** | 0.8440<br>0.3778<br>**0.5181** |
| `qwen3.5-27b-full`<br>`judge-on` | P<br>R<br>**F1** | 0.8679<br>0.5175<br>**0.6175** | 1.0000<br>0.7667<br>**0.8671** | 0.7308<br>0.2549<br>**0.3240** | 0.7556<br>0.8000<br>**0.7758** | 0.9667<br>0.7222<br>**0.8251** | 0.7588<br>0.2500<br>**0.3568** | 0.9713<br>0.4681<br>**0.6303** | 0.9524<br>0.5000<br>**0.6480** | 0.8075<br>0.3778<br>**0.5131** |
| `spark-x2.6-4b-1m`<br>`judge-on` | P<br>R<br>**F1** | 0.9014<br>0.4993<br>**0.6074** | 1.0000<br>0.7667<br>**0.8671** | 0.6720<br>0.2353<br>**0.3407** | 0.8667<br>0.8000<br>**0.8296** | 0.9296<br>0.7222<br>**0.8124** | 0.9213<br>0.1474<br>**0.2541** | 1.0000<br>0.4894<br>**0.6566** | 1.0000<br>0.5000<br>**0.6296** | 0.8214<br>0.3333<br>**0.4689** |
| `gigachat4-37b-a4b-bf16-1m`<br>`judge-off` | P<br>R<br>**F1** | 0.8863<br>0.4784<br>**0.5985** | 1.0000<br>0.7000<br>**0.8208** | 0.6667<br>0.2549<br>**0.3619** | 0.9333<br>0.6667<br>**0.7534** | 0.9630<br>0.6944<br>**0.8063** | 1.0000<br>0.1923<br>**0.3223** | 0.9744<br>0.4965<br>**0.6556** | 0.7222<br>0.4000<br>**0.5096** | 0.8307<br>0.4222<br>**0.5581** |
| `gigachat4-37b-a4b-bf16-1m`<br>`judge-on` | P<br>R<br>**F1** | 0.8428<br>0.4849<br>**0.5972** | 1.0000<br>0.6000<br>**0.7500** | 0.4735<br>0.2941<br>**0.3608** | 1.0000<br>0.8667<br>**0.9259** | 1.0000<br>0.7222<br>**0.8381** | 0.9249<br>0.2115<br>**0.3425** | 0.9855<br>0.5177<br>**0.6784** | 0.6111<br>0.2667<br>**0.3622** | 0.7474<br>0.4000<br>**0.5199** |
| GPT-6 Luna<br>`judge-on` | P<br>R<br>**F1** | 0.8392<br>0.4828<br>**0.5940** | 1.0000<br>0.4333<br>**0.6032** | 0.6381<br>0.2745<br>**0.3779** | 0.7500<br>0.4667<br>**0.5675** | 1.0000<br>0.6667<br>**0.7980** | 0.7352<br>0.6282<br>**0.6671** | 0.9301<br>0.6596<br>**0.7717** | 0.8381<br>0.5333<br>**0.6484** | 0.8222<br>0.2000<br>**0.3185** |
| GPT-6 Luna<br>`judge-off` | P<br>R<br>**F1** | 0.8976<br>0.4702<br>**0.5897** | 1.0000<br>0.4667<br>**0.6310** | 0.6667<br>0.2549<br>**0.3619** | 0.8222<br>0.7333<br>**0.7667** | 1.0000<br>0.5833<br>**0.7345** | 0.8152<br>0.4872<br>**0.5837** | 0.9881<br>0.6809<br>**0.8044** | 1.0000<br>0.4000<br>**0.5714** | 0.8889<br>0.1556<br>**0.2636** |
| `spark-x2.6-4b-1m`<br>`judge-off` | P<br>R<br>**F1** | 0.8792<br>0.4686<br>**0.5790** | 1.0000<br>0.6000<br>**0.7500** | 0.5127<br>0.3137<br>**0.3804** | 0.8000<br>0.8000<br>**0.8000** | 0.8546<br>0.6389<br>**0.7297** | 0.9213<br>0.1474<br>**0.2541** | 0.9867<br>0.4823<br>**0.6473** | 1.0000<br>0.4333<br>**0.5983** | 0.9583<br>0.3333<br>**0.4718** |
| `bienenelfe-1.1-1m`<br>`judge-on` | P<br>R<br>**F1** | 0.8952<br>0.4286<br>**0.5627** | 1.0000<br>0.5667<br>**0.7190** | 0.5840<br>0.2745<br>**0.3726** | 0.8889<br>0.3333<br>**0.4683** | 1.0000<br>0.6389<br>**0.7746** | 0.7241<br>0.1410<br>**0.2337** | 0.9646<br>0.5745<br>**0.7191** | 1.0000<br>0.5667<br>**0.7222** | 1.0000<br>0.3333<br>**0.4921** |

- Claude Fable 5.2, Claude Opus 5.5 and `inkling-2-mini-1m`, which has open weights, do best, with a mean
  F1 of about 0.80.
- For most models, asking for a second opinion did not improve the mean F1.

The test cases, with the number of pairs in the reference:

- **Archaeology:** `arch1` DEFC – PACTOLS (10), `arch2` iDAI.world – PACTOLS (17), `arch3`
  Iron-Age-Danube – PACTOLS (5), `arch4` PACTOLS – PARTHENOS (12)
- **Cultural history:** `cult1` iDAI.world – PARTHENOS (52), `cult2` OeAI – PARTHENOS (47)
- **Digital humanities and computer science:** `dhcs1` DHA Taxonomy – UNESCO (10), `dhcs2` TaDiRAH –
  UNESCO (15)

## Anatomy

Three models matched the adult mouse anatomy with the human anatomy of the NCI Thesaurus, once each.
Recall+ is the recall over the pairs that comparing labels alone does not find.

| Model | Precision | Recall | F1 | Recall+ |
|---|---:|---:|---:|---:|
| Claude Opus 5.5 | 0.962 | 0.949 | **0.955** | 0.874 |
| GPT-5.5 | 0.971 | 0.937 | **0.954** | 0.848 |
| Claude Haiku 5.5 | 0.957 | 0.926 | **0.941** | 0.818 |

With one run each, the small difference between the first two models may be chance.

## What is here

Each track has two parts:

- `Scores/`: the scores for each model and each run, and for Digital Humanities also for each test case.
- `RawResults/MODEL/`: the alignments that were scored (`alignments/`), the alignments as the matcher
  kept them (`alignments-raw/`), and the cost of each run (`summary.tsv`). For Anatomy, `notes/` holds
  the agent's own notes.

Only pairs with the relation `=` are scored. For Anatomy, `part_of = part_of` is left out, as the track
does, so two models have one pair more in `summary.tsv` than in the scores.

## Licence

Our results are under the [Apache License 2.0](../LICENSE). **That licence does not cover the data from
other ontologies and vocabularies**, such as class names and concept addresses. This data stays under
the licence of its own source, [listed below](#the-ontologies-and-vocabularies) and in
[NOTICE](../NOTICE).

## Credits

### The OAEI and the benchmarks

- **OAEI:** the [Ontology Alignment Evaluation Initiative](https://oaei.ontologymatching.org/), which
  runs the campaign, defines the tracks and publishes the data.
- **Digital Humanities track:** the
  [track](https://oaei.ontologymatching.org/2026/digitalhumanities/) is organised by Felix Kraus,
  Karlsruhe Institute of Technology (KIT), who also made its dataset and reference alignments, the
  [DH-benchmark](https://github.com/FelixFrizzy/DH-benchmark) (v1.1.0, MIT License, © 2024 KIT,
  [doi:10.5281/zenodo.12731588](https://doi.org/10.5281/zenodo.12731588)).
- **Anatomy track:** the [track](https://oaei.ontologymatching.org/2026/anatomy/) is organised by Huanyu
  Li, Ying Li and Patrick Lambrix. It credits Martin Ringwald and Terry Hayamizu (Mouse Genome
  Informatics) with the first reference mapping, and Elena Beisswanger with improving the datasets.
- **MELT:** the [Matching EvaLuation Toolkit](https://github.com/dwslab/melt), which the OAEI uses for
  its evaluation. We did not run it; our scoring follows it.

For the Anatomy data, the track refers to:

- O. Bodenreider, T. F. Hayamizu, M. Ringwald, S. De Coronado, S. Zhang. *Of mice and men: Aligning
  mouse and human anatomies.* AMIA Annual Symposium, 2005.
- E. Beisswanger, U. Hahn. *Towards valid and reusable reference alignments.* Journal of Biomedical
  Semantics, 2012.
- Z. Dragisic, V. Ivanova, H. Li, P. Lambrix. *Experiences from the Anatomy track in the Ontology
  Alignment Evaluation Initiative.* Journal of Biomedical Semantics 8:56, 2017.

### The ontologies and vocabularies

The ontologies and the reference alignments are not copied here. The alignments hold the addresses of
their concepts. The `considered.tsv` files of Anatomy also hold the names of the classes and
properties, taken from the OAEI's files, to which we added what the matcher did with each. These names
and addresses remain under the licences of their sources.

| Source | By | Licence |
|---|---|---|
| [Adult Mouse Anatomy](https://obofoundry.org/ontology/ma.html) | Mouse Genome Informatics | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [NCI Thesaurus](https://evs.nci.nih.gov/) | Enterprise Vocabulary Services, National Cancer Institute | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [DEFC](https://vocabs.acdh.oeaw.ac.at/defc_thesaurus/en/) | Seta Štuhec, Anja Masur, Peter Andorfer, Ksenia Zaytseva, Edeltraud Aspöck | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [PACTOLS](https://www.frantiq.fr/pactols/) | Groupe PACTOLS/FRANTIQ | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) according to the DH-benchmark; its file says CC BY 4.0 |
| [iDAI.world](https://thesauri.dainst.org/de.html) | Annika Kirscheneder, Camilla Colombi, Elenore Pape, Gabriele Rasbach, Henriette Senst, Lena Vitt, Matthias Block, Nina Dworschak, Reinhard Förtsch, Sabine Thänert | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Iron-Age-Danube](https://vocabs.acdh.oeaw.ac.at/iad_thesaurus/en/) | Seta Štuhec | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [PARTHENOS](https://vocabs.acdh.oeaw.ac.at/parthenos_vocabularies/en/) | PARTHENOS project | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [OeAI](https://vocabs.acdh.oeaw.ac.at/oeai-cp/en/) | Micheline Welte | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [DHA Taxonomy](https://vocabs.acdh.oeaw.ac.at/dha_taxonomy/en/) | ACDH-OEAW Team | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [UNESCO Thesaurus](https://vocabularies.unesco.org/browser/thesaurus/en/) | UNESCO | [CC BY-SA 3.0 IGO](https://creativecommons.org/licenses/by-sa/3.0/igo/) |
| [TaDiRAH](https://vocabs.acdh.oeaw.ac.at/tadirah/en/) | Luise Borek, Canan Hastik, Vera Khramova, Jonathan Geiger | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

The OAEI's two Anatomy files state no licence themselves; the licences above are those their publishers
give today. The creators and licences of the other nine are those the DH-benchmark lists.
