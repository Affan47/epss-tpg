# EPSS-TPG: text property graphs for vulnerability prioritisation

This repository holds the code and the aggregated results of a study on predicting
vulnerability exploitation signals from public text. For each CVE, the NVD description,
the social media posts about it and short summaries of its reference pages are turned
into a **text property graph (TPG)**. A relational graph network (R-GCN) reads the graph,
together with structured CVE features, and predicts:

- the EPSS score on Day 60 after NVD publication (regression);
- whether that Day-60 score is high (at least 0.1) or low (classification);
- the daily EPSS scores up to Day 60 or Day 90 (forecast);
- whether VulnCheck lists the CVE as known exploited within 60 days (KEV classification).

Every graph model is compared with models that see less: structured features only,
pooled text without a graph, and the same graph without message passing.

## Contents

1. [What is a text property graph?](#what-is-a-text-property-graph)
2. [Features](#features)
3. [Tasks and models](#tasks-and-models)
4. [Datasets](#datasets)
5. [Repository structure](#repository-structure)
6. [Installation](#installation)
7. [Quick start: build a TPG from text](#quick-start-build-a-tpg-from-text)
8. [Reproducing the experiments](#reproducing-the-experiments)
9. [Outputs and checkpoints](#outputs-and-checkpoints)
10. [Development studies](#development-studies)
11. [Licence](#licence)

## What is a text property graph?

A text property graph is a directed graph built from a piece of text in which every
node and every edge has a **type** and a set of **properties** (key–value pairs). The
idea follows the code property graph used in program analysis, which combines a
program's syntax tree, control flow and data flow in one graph. A TPG does the same for
natural language: it puts the document structure, the syntax, the meaning of each
clause and the security facts of the text into a single graph, so that a graph network
can follow the links between them.

A TPG has five layers.

| Layer | Nodes | Edges |
|---|---|---|
| Structure | `DOCUMENT`, `PARAGRAPH`, `SENTENCE`, `TOKEN` | `CONTAINS` (document → paragraph → sentence → token), `NEXT_TOKEN`, `NEXT_SENT`, `NEXT_PARA` |
| Syntax | `NOUN_PHRASE`, `VERB_PHRASE`, `CLAUSE` | `DEP` (dependency label as a property, e.g. `nsubj`, `dobj`), `BELONGS_TO` (token in phrase or entity) |
| Meaning | `PREDICATE`, `ARGUMENT`, `ENTITY`, `MENTION` | `SRL_ARG` (semantic role: `ARG0` agent, `ARG1` patient, …), `ENTITY_REL`, `COREF`, `DISCOURSE`, `RST_RELATION` (cause, condition, contrast, …) |
| Topics | `TOPIC` | `CONTAINS` (document → topic), `DISCOURSE` (topic → sentence) |
| Security | `ENTITY` nodes with a security type (`SOFTWARE`, `VERSION`, `COMPONENT`, `CODE_ELEMENT`, `VULN_TYPE`, `ATTACK_VECTOR`, `IMPACT`, `REMEDIATION`, `THREAT_ACTOR`, `CWE_ID`, `CVE_ID`, `SEVERITY`); `CONCEPT` nodes, one per security fact of the record | `SEC_AFFECTS`, `SEC_HAS_VERSION`, `SEC_LOCATED_IN`, `SEC_CLASSIFIED_AS`, `SEC_EXPLOITED_BY`, `SEC_CAUSES`, `SEC_MITIGATED_BY`, `SEC_USES_FUNCTION`, `SEC_THREATENS`, `SEC_HAS_SEVERITY`; `ENTITY_REL` from each mention to its concept |

Edges carry further properties: the dependency label, the semantic role, the
preposition that links two phrases (`via`, `before`, `in`, …), the version operator
(`<`, `<=`, `fixed`, …), polarity (affirmed or negated) and modality (asserted or
possible).

For example, the builder used in the experiments turns

> A heap-based buffer overflow in libwebp before 1.0.1 allows remote attackers to
> execute arbitrary code via a crafted image. This issue is fixed in version 1.0.1.

into a graph of 75 nodes and 216 edges, with 30 tokens, 8 entities, 5 predicates and
5 concepts. The security layer marks *buffer overflow* as the weakness, *remote
attackers* and *crafted image* as attack vectors, *execute arbitrary code* as the
impact and *fixed in version 1.0.1* as the remedy. Each of these facts becomes a
`CONCEPT` node, linked to the document by a security edge (`SEC_CLASSIFIED_AS`,
`SEC_EXPLOITED_BY`, `SEC_CAUSES`, `SEC_MITIGATED_BY`) and to its mention in the text by
`ENTITY_REL`. The mentions themselves are joined by further security edges, such as
`SEC_CAUSES` from the weakness to its impact and `SEC_HAS_VERSION` from the remedy to
version 1.0.1.

When a CVE has several texts (its description, posts and page summaries), each text
becomes its own document inside one graph, and every node records the source it came
from. A model can then weigh the description, the posts and the summaries separately.

The guides in [`EPSS_TPG/00_documentation/02_tpg/`](EPSS_TPG/00_documentation/02_tpg/00_README.md)
describe the representation in full, with the security layer and worked examples.

## Features

**TPG library** ([`EPSS_TPG/01_tpg/01_core/tpg/`](EPSS_TPG/01_tpg/01_core/tpg))

- Pipelines for general text (`TPGPipeline`), security text (`SecurityPipeline`) and
  other domains (`DomainPipeline`).
- Three ways to find security entities: rules, a model, or both (`HybridSecurityPipeline`).
- Passes for coreference, discourse relations, entity relations and topics.
- Export to GraphSON (JSON) and to PyTorch Geometric.

**CVE graph builder** ([`experiments/07_tpg_v4/v5_builder.py`](experiments/07_tpg_v4/v5_builder.py))

- spaCy `en_core_web_trf` parsing, with sentence boundaries from `en_core_web_sm`.
- A security layer that adds weakness, impact, attack-vector, version and fix
  information, and the relations between them.
- An as-of product dictionary built from NVD history
  ([`experiments/11_asof_dictionary`](experiments/11_asof_dictionary)), so that a
  product name is recognised only with the names NVD knew on the CVE's publication day.
- Node text embedded with a frozen SecureBERT 2.0 encoder.
- A resumable, checked graph cache: every graph and embedding is stored with a receipt
  and verified before it is packed for training.

**Experiment design**

- Chronological train, validation and test splits.
- Text cut at Day 60: posts only if dated before Day 60, page summaries only if all the
  page links were listed in NVD by Day 60.
- For the KEV task, posts flagged as citing the KEV catalogue are removed and the
  reference-link counts (which include the catalogue URL) are set to zero.
- Each model type uses one setting everywhere: the best setting found in the
  hyperparameter search.
- Epochs and decision thresholds are chosen on validation only (highest F1 for yes/no
  tasks). The test split is scored in the same run and never used for a choice.
- Five seeds per model; results reported with bootstrap intervals and paired contrasts
  between models.
- Training is resumable: rerunning a script skips the fits that are already finished.

## Tasks and models

| Task | Target | Main metrics | Reddit study | Multisource study |
|---|---|---|---|---|
| Day-60 regression | EPSS score on Day 60 after NVD publication | MAE, RMSE | RC01 | MG01 |
| High/low classification | Day-60 EPSS ≥ 0.1 | F1, precision, recall, accuracy, average precision | RC01 | MG01 |
| Daily forecast | daily EPSS from start day 0, 7 or 30 up to Day 60 or Day 90 | RMSE, skill over persistence | DF04 | MF01 |
| KEV classification | listed by VulnCheck KEV within 60 days of publication | F1, precision, recall, accuracy, average precision | KV01 | MK01 |

The Day-60 and KEV studies compare seven models (the `arm` names in the code are in
brackets):

| Model | Structured features | Text |
|---|---|---|
| Structured only (`tabular`) | yes | none |
| Pooled text (`pooled_notab`) | no | SecureBERT vectors of the text, averaged |
| TPG, no message passing (`nodes_notab`) | no | graph nodes, pooled without using the edges |
| TPG + R-GCN (`rgcn_notab`) | no | graph read by three R-GCN layers |
| Pooled text + structured (`pooled`) | yes | as above |
| TPG, no message passing + structured (`nodes`) | yes | as above |
| TPG + R-GCN + structured (`rgcn`) | yes | as above |

The forecast studies use a persistence baseline (`history`) and the structured, pooled
and R-GCN models, with and without structured features.

**Graph network.** Each node enters as 787 values: its type (13), its frozen
SecureBERT 2.0 vector (768), two flags and its source (description, post, summary or
root). Each edge type is used in both directions, giving 46 relations. The R-GCN has
three layers with four bases, and jumping knowledge combines the outputs of all
layers. The graph is summarised by attention pooling for each source plus the mean of
the document nodes, and a small head (68 → 32 → 1) joins this with the structured
features.

Settings of each model type, used in every experiment:

| Setting | TPG + R-GCN | TPG (no message passing) | Pooled text | Structured only |
|---|---|---|---|---|
| Layers (message passing) | 3 | 0 | – | – |
| Width (hidden size) | 32 | 32 | 128 | 64 |
| R-GCN bases | 4 | – | – | – |
| Readout | attention | sum | – | – |
| Jumping knowledge | yes | yes | – | – |
| Dropout | 0.0 | 0.0 | 0.3 | 0.2 |
| Batch size | 8 | 8 | 16 | 16 |
| Learning rate (AdamW) | 0.001 | 0.00014 | 0.00084 | 0.0028 |
| Weight decay | 0.0001 | 4.7e-06 | 0.00051 | 0.00017 |
| Learning-rate schedule | constant | constant | cosine | cosine |
| Gradient clipping | none | none | 1.0 | 5.0 |
| Regression loss | MSE | MSE on logit scale | MSE | MSE |
| Trainable parameters (with structured features, view D) | 55,882 | 35,521 | 139,393 | 8,065 |

## Datasets

| Collection | CVEs | CVEs in the splits (train / validation / test) | Text views |
|---|---:|---|---|
| Multisource (MSSMD) | 5,968 | 4,301 (2,546 / 1,104 / 651) | D, DM, DU, DMU |
| Reddit (RBSMD) | 44,985 | 29,162 (24,213 / 972 / 3,977) | D, DM |

D = NVD description, M = social media posts, U = summaries of the linked reference
pages (GitHub pages and other pages, summarised separately). The splits are
chronological: in the Reddit collection, train runs from April 2021 to November 2023,
validation from January to November 2024 and test from January 2025 to September 2026; in the
multisource collection, train runs to December 2024, validation from January to April
2025 and test from May to September 2025.

Each CVE record holds the NVD description, the CVSS vector fields, the reference URLs
and dates, the posts (text, platform and date, without user names), the VulnCheck KEV
fields and the daily EPSS scores. Multisource records also hold the page summaries.

## Repository structure

```
.
├── README.md
├── LICENSE
├── requirements.txt
├── EPSS_TPG/                          shared library code
│   ├── .tpg-project-root              marker file used to find the project root
│   ├── 00_documentation/02_tpg/       guides to the text property graph
│   ├── 01_tpg/
│   │   ├── 01_core/tpg/               TPG library
│   │   │   ├── schema/                node, edge and property types; the graph class
│   │   │   ├── frontends/             text → initial graph (spaCy, rules, model, hybrid)
│   │   │   ├── passes/                coreference, discourse, entity relations, topics, security relations
│   │   │   ├── exporters/             GraphSON and PyTorch Geometric export
│   │   │   └── pipeline.py            ready-made pipelines
│   │   ├── 02_examples/
│   │   │   ├── 01_scripts/            demo.py, experiment.py, compare_frontends.py
│   │   │   ├── 02_graphson/           reference graphs in GraphSON
│   │   │   ├── 03_generated/          output folder of the example scripts
│   │   │   └── 04_inputs/             sample texts and PDFs
│   │   ├── 08_tests/                  library tests
│   │   ├── 10_extensions/             graph cache, embedding, validation, combined-text and product-dictionary modules
│   │   └── pyproject.toml             installs the tpg library
│   └── 02_prediction/
│       ├── 01_package/epss/           structured-feature transform and shared prediction helpers
│       └── 03_analysis/06_reddit_dataset/   Reddit split audit and disclosure screen
└── experiments/                       one folder per study
    ├── 01_dataset_deep_dive/ … 31_kg01_kev_gap/
    └── SOURCE_CHANGES.json            hashes of the files edited for this release
```

A study folder contains its scripts and a `report/` folder with the generated result
summaries (`.md` and `.json`). Running a study adds `data/`, `cache/`, `topics/`,
`fits/` and `logs/` folders; these are not tracked by git.

Script names follow one pattern:

| Script | Role | Arguments |
|---|---|---|
| `prepare_*.py` | reads the datasets, checks them and writes the study inputs to `data/` | none |
| `build_*.py`, `run_build.sh` | builds the graph cache and the training packs | a stage name, `--workers`, `--device` |
| `test_*.py` | checks the study code; prints PASS or stops with an error | none |
| `train_*.py` | trains every model, view and seed | `--jobs`, `--fits-dir`, `--status`, `--smoke` |
| `evaluate_*.py` | scores the fits and writes `report/` | `--draws`, `--fits-dir`, `--out`, sometimes `--seeds` |
| `*_model.py`, `forecast_*.py` | model and training loop (imported, not run) | – |

## Installation

Tested with Python 3.10 on Linux, with CUDA 12.1.

```bash
git clone https://github.com/Affan47/epss-tpg.git
cd epss-tpg
conda create -n epss-tpg python=3.10
conda activate epss-tpg
pip install torch==2.3.0 --index-url https://download.pytorch.org/whl/cu121
pip install -r requirements.txt
pip install -e EPSS_TPG/01_tpg       # the tpg library, for the example scripts
```

`requirements.txt` also installs the spaCy models `en_core_web_trf` 3.8.0 and
`en_core_web_sm` 3.8.0. The SecureBERT 2.0 encoder (`cisco-ai/SecureBERT2.0-base`) is
downloaded from Hugging Face on first use. To read PDFs with `experiment.py --pdf`,
also install `pdfplumber`.

The experiment scripts find the library folders on their own; they do not need the
`pip install -e` step.

Check the library:

```bash
python -m unittest discover -s EPSS_TPG/01_tpg/08_tests
```

**Hardware.** Graph building runs on CPU workers; the embedding stage uses one CUDA
GPU. Model training runs on CPU, two threads per fit, with `--jobs` fits in parallel.
The graph cache needs about 26 GB of disk for the Reddit collection and about 98 GB
for the multisource collection, and each set of training packs about 21 GB.

## Quick start: build a TPG from text

With the library:

```python
from tpg.pipeline import SecurityPipeline

pipeline = SecurityPipeline()
graph = pipeline.run(
    "A heap-based buffer overflow in libwebp before 1.0.1 allows remote attackers "
    "to execute arbitrary code via a crafted image.",
    doc_id="CVE-2018-25011",
)
print(graph.summary())                            # node and edge counts by type
pipeline.export_graphson(graph, "cve_graph.json")
```

With the example scripts:

```bash
python EPSS_TPG/01_tpg/02_examples/01_scripts/demo.py
python EPSS_TPG/01_tpg/02_examples/01_scripts/experiment.py --security \
    --text "A SQL injection in the login form of Acme CMS 2.1 allows remote attackers to read the user table."
python EPSS_TPG/01_tpg/02_examples/01_scripts/experiment.py --security \
    --file EPSS_TPG/01_tpg/02_examples/04_inputs/01_text/sample_security.txt
python EPSS_TPG/01_tpg/02_examples/01_scripts/compare_frontends.py --skip-model
```

`demo.py` builds a general graph, a security graph and a text–code graph. `experiment.py`
writes GraphSON and PyTorch Geometric files to `EPSS_TPG/01_tpg/02_examples/03_generated/`.
`compare_frontends.py` compares the rule-based, model-based and hybrid security
frontends. Run each script with `--help` for its options.

With the builder used in the experiments (the full v5 security layer):

```python
import collections, hashlib, sys
sys.path.insert(0, "experiments/07_tpg_v4")
import v5_builder as V5

text = ("A heap-based buffer overflow in libwebp before 1.0.1 allows remote attackers to execute "
        "arbitrary code via a crafted image. This issue is fixed in version 1.0.1.")
sha = hashlib.sha256(text.encode()).hexdigest()
entry = {"cve": "CVE-2018-25011", "split": "train", "text": text, "processing_identity": "example",
         "spans": [{"source": "D", "document_id": "D-" + sha, "start": 0, "end": len(text), "text_sha256": sha}]}

builder = V5.make_builder()                       # en_core_web_trf + sentence merge
graph = V5.build_v5(builder, "example", entry, collections.Counter())
print(len(graph["vertices"]), "nodes,", len(graph["edges"]), "edges")    # 75 nodes, 216 edges
```

The result is a GraphSON-style dictionary (`vertices`, `edges`, `metadata`). In the
experiments the product dictionary is also passed to `make_builder`, as of the CVE's
publication day.

## Reproducing the experiments

### 1. Get the data

The datasets, the pipeline inputs and the trained models are published on Zenodo
(link to be added). Place the files at these paths, relative to the repository root:

| File | Path |
|---|---|
| Multisource collection | `SummTPGVul/Sec4AI4Sec-EPSS/Data_Files/epss_recollected_2026-09-30_smp.json` |
| Reddit collection | `EPSS_TPG/04_data/03_reddit_collection/03_official_recovery_v2/reddit_posts_vc_kev_epss_v2.json` |
| Reddit split identifiers | `EPSS_TPG/05_results/03_dataset_analysis/02_reddit_dataset/08_rd01_source_lock_v1/` |
| Multisource labels and test identity | `EPSS_TPG/04_data/01_records_and_graphs/primary_day60_v1/` and `primary_day60_final_v1/` |
| Text-document plans | `EPSS_TPG/01_tpg/05_workspace/01_reddit/` and `02_previous_multisource/` (`plan.json.gz` and `variants/*/index.json` only) |
| Remaining pipeline inputs | under `EPSS_TPG/04_data/` and `EPSS_TPG/05_results/`, as listed in the Zenodo record |

These folders are ignored by git. The `prepare_*.py` scripts check what they read
(pinned hashes, counts and split sizes) and stop on any mismatch.

### 2. Order of the studies

The as-of product dictionary (`11_asof_dictionary/timeline.json.gz` and
`record_days.json`) is included, so it does not need to be rebuilt. The studies then
depend on each other as follows:

```
12_full_rebuild (FR01)            Reddit train graphs; later builds reuse them
 ├── 20_kev_classification (KV01)  Reddit graph cache and packs; KEV classification
 │    ├── 21_df04_official_test (DF04)    Reddit daily forecast
 │    ├── 22_rc01_official_test (RC01)    Reddit Day-60 regression and high/low
 │    └── 24_mt01_multisource_tpg (MT01)  multisource graph cache and packs
 │         ├── 25_mg01_multisource_gnn (MG01)        multisource Day-60 regression and high/low
 │         ├── 27_mf01_multisource_forecast (MF01)   multisource daily forecast
 │         └── 28_mk01_multisource_kev (MK01)        multisource KEV classification (own build)
 └── 29_report, 30_rk01_ranking, 31_kg01_kev_gap      tables, figures and analyses of the fits
```

The `run_build.sh` scripts use `--workers 40` (16 for MK01); change the number to
suit your machine. Every stage is resumable: rerun it to continue after an interruption.

### 3. Reddit studies

```bash
# FR01: graphs of the Reddit train CVEs
cd experiments/12_full_rebuild
python -B -W ignore rebuild.py plan
python -B -W ignore rebuild.py graphs --workers 40
python -B -W ignore rebuild.py embed --device cuda
python -B -W ignore rebuild.py verify --require-embeddings --workers 40

# KV01: graph cache and packs for all Reddit splits, then KEV classification
cd ../20_kev_classification
python -B -W ignore prepare_kev.py
python -B -W ignore build_kev.py plan
python -B -W ignore build_kev.py link          # reuses the FR01 graphs
bash run_build.sh                              # graphs -> embed -> verify -> pack -> topics
python -B -W ignore test_kev.py
python -B -W ignore train_kev.py --jobs 8
python -B -W ignore evaluate_kev.py

# DF04: daily forecast
cd ../21_df04_official_test
python -B -W ignore prepare_t.py
python -B -W ignore test_t.py
python -B -W ignore train_t.py --jobs 8
python -B -W ignore evaluate_t.py

# RC01: Day-60 regression and high/low classification
cd ../22_rc01_official_test
python -B -W ignore prepare_rc.py
python -B -W ignore test_rc.py
python -B -W ignore train_rc.py --jobs 8
python -B -W ignore evaluate_rc.py
```

### 4. Multisource studies

```bash
# MT01: graph cache and packs (views D, DM, DU, DMU)
cd experiments/24_mt01_multisource_tpg
python -B -W ignore prepare_ms.py
python -B -W ignore build_ms.py plan
python -B -W ignore build_ms.py link           # reuses KV01/FR01 graphs where the text is the same
bash run_build.sh

# MG01: Day-60 regression and high/low classification
cd ../25_mg01_multisource_gnn
python -B -W ignore test_ms.py
bash run_train.sh 8                            # 8 parallel fits; log in logs/train.log
python -B -W ignore evaluate_ms.py

# MF01: daily forecast
cd ../27_mf01_multisource_forecast
python -B -W ignore prepare_mf.py
python -B -W ignore test_mf.py
python -B -W ignore train_mf.py --jobs 8
python -B -W ignore evaluate_mf.py

# MK01: KEV classification, with its own graph build
cd ../28_mk01_multisource_kev
python -B -W ignore prepare_mk.py
bash run_build.sh                              # plan -> link -> graphs -> embed -> verify -> pack -> topics
python -B -W ignore test_mk.py
python -B -W ignore train_mk.py --jobs 8
python -B -W ignore evaluate_mk.py
```

### 5. Tables, figures and analyses

```bash
cd experiments/30_rk01_ranking && python -B -W ignore rank_eval.py
cd ../31_kg01_kev_gap && python -B -W ignore kev_gap.py
cd ../29_report && python -B -W ignore collect.py && python -B -W ignore figures.py
```

`collect.py` writes the LaTeX tables to `29_report/tables/` and the numbers to
`29_report/data/facts.json`; `figures.py` draws the figures into `29_report/figures/`.

### Useful options

- `train_*.py --smoke` runs one short fit to check the setup.
- `train_*.py --status` shows how many fits are finished.
- `--fits-dir DIR` writes (or, for `evaluate_*.py`, reads) the fits in another folder.
- `evaluate_*.py --draws N` sets the number of bootstrap draws (default 20,000).

## Outputs and checkpoints

| Output | Where |
|---|---|
| Result summaries | `experiments/<study>/report/*.md` and `*.json` |
| Fits | `experiments/<study>/fits/`: one `.pt` checkpoint and one `.json` per model, view and seed |
| Tables and figures | `experiments/29_report/tables/`, `experiments/29_report/figures/` |
| Report numbers | `experiments/29_report/data/facts.json` |

Each checkpoint stores the weights of the best epoch together with everything needed
to reuse them: the task, model, view and seed, the full configuration and where it
came from, the selection rule, the decision thresholds chosen on validation, and a
short hash of each code file that produced it. The `.json` file next to it holds the
chosen epoch, the validation scores and the predictions for every validation and test
CVE.

```python
import torch
ckpt = torch.load("experiments/22_rc01_official_test/fits/<name>.pt", map_location="cpu")
print(ckpt["task"], ckpt["arm"], ckpt["view"], ckpt["seed"], ckpt["cfg"], ckpt["thresholds"])
```

Some files were edited for this release (paths and comments only).
`experiments/SOURCE_CHANGES.json` lists the original and the released hash of each,
so the code hashes in the published checkpoints can still be traced.

## Development studies

The folders below record how the final design was reached. They are kept for
reference; the studies above do not need them to be rerun, except for the code they
import (the graph builder, the packing code and the network).

| Folder | ID | What it does |
|---|---|---|
| `01_dataset_deep_dive` | DD01 | Descriptive analysis of both collections (fields, timing, roles, EPSS, CVSS, text, KEV fields) |
| `02_link_count_ablation`, `03_link_counts_day60`, `04_posts_day60` | LA01–LA03 | Early feature ablations: reference-link counts and posts available by Day 60 |
| `05_tpg_architecture` | TA01 | Profile of the earlier graphs (node, edge and relation statistics) |
| `06_tpg_fixed` | TF01 | Graph packing and the training loop shared by the later studies |
| `07_tpg_v4` | – | Graph builders (`v4_builder.py`, `v5_builder.py`) and the NVD answer key used to score them |
| `08_tpg_samples` | – | Sample graphs and the schema figures |
| `09_security_relations` | SR01 | Security-relation layer of the v5 builder and its evaluation |
| `10_product_decision` | PD01 | Product-name dictionary options |
| `11_asof_dictionary` | AD01 | As-of CPE product dictionary built from NVD history |
| `12_full_rebuild` | FR01 | Rebuild of the Reddit graphs with the final builder (v5ad) |
| `13_gnn_review` | GR01 | Whether message passing mattered in the earlier graph models (edge knockout) |
| `14_gnn_redesign` | GN01 | Graph network types (mean message passing, R-GCN, attention, GraphSAGE) and the topic overlay; R-GCN selected |
| `15_daily_forecast`, `16_df02_residual`, `19_df03_horizons` | DF01–DF03 | Development of the daily EPSS forecast |
| `17_hparam_tuning`, `18_hp_sensitivity` | HP01, HP02 | Hyperparameter search; the best setting of each model type becomes its default |
| `23_ma01_multisource_analysis`, `26_ma02_multisource_tabular` | MA01, MA02 | Multisource dataset and feature analysis |

Docstrings sometimes refer to a design note (`REPORT.md`); those working notes are
not part of this release.

## Licence

The code is released under the [MIT licence](LICENSE). The datasets and trained models
are published separately on Zenodo, under the terms stated in their records.
