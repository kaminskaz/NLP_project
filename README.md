# NLP_project — When Does a Bad Chart Actually Mislead?

Can a multimodal LLM tell *which* questions about a misleading chart are affected by its visual flaw?
We pair each AttackViz misleading chart with one question its flaw affects and one it does not (human-labelled),
and compare a question-blind flaw detector, three prompting strategies and a three-model committee.

[overleaf documentation](https://www.overleaf.com/project/6ae1c43cdef32a35d699e73b/share#4d0b09944d7289532bd44ad3e774fcee214dbf1ccf26afb0)

## Repository map
| path | contents |
|---|---|
| `code/attackviz_hf/` | AttackViz download, EDA, balanced item selection, annotation tool and merging |
| `code/poc_pipeline/` | **proof of concept**: methods M0–M4, LLM judge, grading, metrics, Kaggle GPU runner |
| `data/hf_out_labeled/subset/` | selected items and chart images (clean + misleading) |
| `data/poc_qa/poc_qa.csv` | the frozen, human-verified PoC set: 68 items, 136 questions |
| `results/poc/full/` | the reported PoC run: raw model outputs, logs, metrics, figures, [`REPORT.md`](results/poc/full/REPORT.md) |
| `documentation/` | reports and literature |

## Proof of concept (PoC)
Instructions are in **[`code/README.md` → PoC pipeline](code/README.md#poc-pipeline-relevance-methods-m0m4-on-the-human-verified-poc-set-poc_pipeline)**:
requirements, the exact commands, expected runtime and the output layout.
In short, from the repository root:
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r code/poc_pipeline/requirements.txt
cd code/poc_pipeline
python grade.py   --run-dir ../../results/poc/full     # recompute all PoC numbers from the stored outputs (CPU)
python analyze.py --run-dir ../../results/poc/full
./run_poc.sh rerun                                     # full GPU rerun on Kaggle (2x T4, ~6.7 h; needs a Kaggle API token)
```
The reported run used the code at tag `poc-prompts-v1`.

| method | macro-F1 [95% CI] | pair accuracy |
|---|---|---|
| M0 detection-only (question-blind) | 0.50 [0.49, 0.50] | 0.00 |
| M1 plain prompt | 0.41 [0.35, 0.47] | 0.07 |
| M2 defect-aware prompt | 0.58 [0.51, 0.65] | 0.26 |
| M3 chain-of-thought prompt | 0.64 [0.57, 0.72] | 0.37 |
| M4 committee vote | 0.76 [0.69, 0.83] | 0.47 |

## Data preparation (before the PoC)
EDA, item selection and annotation: see [`code/README.md`](code/README.md), sections *Run* and *Annotation*.
