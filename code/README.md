# AttackViz (Hugging Face) – EDA report + 1000/100 subset

## Run
```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python run_hf.py --out hf_out
```
The first run downloads `INSAIT-Institute/AttackViz` (test split). Then open `hf_out/report.html` in a browser.

Labelled pairs only, one question per chart, top up from val then train:
```bash
python run_hf.py --out hf_out_labeled --pool labeled --max-per-chart 1 --fill-splits val,train
```

Options: `--n-total 1000 --n-poc 100` (defaults), `--pool labeled` (no controls), `--max-per-chart N` (0 = no cap), `--fill-splits val,train`,
`--allow-reduced` (allow stacked bars with fewer values), `--seed 1`, `--no-images`,
`--mock` (offline test from the GitHub JSONs; set `ATTACKVIZ_DATA=<chartAttack>/data`).

## Output (`hf_out/`)
- `report.html`: the full EDA report, all numbers computed from the HF data
- `subset/selection.csv`: 1000 questions; `split` = poc (first 100) | reserve
- `subset/manifest_{all,poc,reserve}.csv/.jsonl`: one row per image (clean + misleading)
- `subset/images/q0000_clean.png`, `q0000_misleading.png`, …
- `tables/*.csv`, `figures/*.png`, `summary.json`

## Files
`run_hf.py` (entry point) · `hf_report_html.py` (report) · `hf_attackviz.py` (HF loader, pairing, applicability) ·
`selection.py` (balanced nested selection) · `load_attackviz.py` (schema helpers) · `hf_select.py` (mock loader)

## Annotation: adding "unaffected" questions to the PoC

```bash
# 1. build the pack from your labelled run (3 annotators, 10 items shared by all for agreement)
python annot_make_pack.py --run hf_out_labeled --out annotation_pack --batches 3 --overlap 10

# 2. optional: let an LLM draft candidates, then rebuild the pack with them
pip install anthropic            # or openai
python annot_llm_draft.py --pack annotation_pack --provider anthropic --model <model> --limit 5   # trial
python annot_llm_draft.py --pack annotation_pack --provider anthropic --model <model>
python annot_make_pack.py --run hf_out_labeled --out annotation_pack --batches 3 --overlap 10 --drafts annotation_pack/llm_drafts.jsonl

# 3. send annotation_pack/batch_1.html, batch_2.html, ... (one per annotator) + GUIDELINES.md
#    annotators open the file in a browser, work, click Export, and send back the .json

# 4. put the returned .json files in returned/ and merge
python annot_merge.py --pack annotation_pack --exports returned --out poc_qa
# exactly one unaffected question per item:
python annot_merge.py --pack annotation_pack --exports returned --out poc_qa --per-item 1
```
`poc_qa/poc_qa.jsonl` / `.csv`: one row per (chart pair, question), `label` = affected | unaffected.
`poc_qa/overlap_review.csv`: shared items side by side, and answer conflicts to resolve.
`poc_qa/flagged_questions.csv`: AttackViz "affected" questions annotators flagged for removal, with reasons and notes.

Flagged questions stay in `poc_qa` (columns `flagged`, `n_flags`, `n_seen`, `flag_reasons`, `flag_notes`) unless you drop them:
```bash
python annot_merge.py --pack annotation_pack --exports returned --out poc_qa --per-item 1 --drop-flagged
# only drop questions flagged by at least 2 annotators (useful on shared items):
python annot_merge.py --pack annotation_pack --exports returned --out poc_qa --per-item 1 --drop-flagged --min-flags 2
```

## PoC pipeline: relevance methods M0–M4 on the human-verified PoC set (`poc_pipeline/`)

Runs every question of `data/poc_qa/poc_qa.csv` (68 items = 136 questions, 1 relevant + 1 irrelevant per item)
through the five methods of the study design and scores them against the human labels.
The reported PoC run is `results/poc/full/` (code at tag `poc-prompts-v1`, commit `bc9c292`);
its report is [`results/poc/full/REPORT.md`](../results/poc/full/REPORT.md).

| method | model | input | calls |
|---|---|---|---|
| M0 detection-only | Qwen2.5-VL-32B-Instruct-AWQ | misleading chart + list of 11 misleaders | 68 |
| M1 plain / M2 defect-aware / M3 CoT | Qwen2.5-VL-32B-Instruct-AWQ | misleading chart + question (+ defect / + staged prompt) | 3 × 136 |
| M4 committee | Qwen2.5-VL-32B-AWQ, InternVL3-38B-AWQ, Kimi-VL-A3B (fp16) | clean **and** misleading chart + question (QA) | 3 × 272 |
| judge | Phi-4 (14B, fp16), text only (Gemma-3 is refused by vLLM in fp16 and T4 has no bf16) | question + gold + answer | 816 |

Prompts are in `poc_pipeline/prompts/`. All settings are in `poc_pipeline/config.yaml`: seed 0, greedy decoding,
max tokens, image resolution, and model repos pinned to Hugging Face commits. Their SHA-256 hashes are stored in
every run's `manifest.json`.

### What you need
- Python 3.11+ (tested with 3.11.7 on macOS and Linux). Everything after inference runs on a CPU.
- For a GPU rerun only: a Kaggle account with phone verification (needed for GPU + internet), an API token in
  `~/.kaggle/` (`kaggle.json` or `access_token`), and about 7 h of the 30 h/week GPU quota. No Hugging Face token
  is needed; all models are public. The Kaggle side installs `vllm==0.34.0` itself.
- The data are in the repository: `data/poc_qa/poc_qa.csv` and the 136 chart images in
  `data/hf_out_labeled/subset/images/`.

### Reproduce
All commands are run from the repository root.
```bash
python3 -m venv .venv && source .venv/bin/activate        # the scripts expect the venv at ./.venv
pip install -r code/poc_pipeline/requirements.txt
pytest code/poc_pipeline/tests                            # 26 tests: parsers, grader, metric properties

# 1. Recompute every number of the PoC from the stored model outputs (CPU, ~1.5 min)
cd code/poc_pipeline
python grade.py   --run-dir ../../results/poc/full        # -> graded/  (judge + deterministic grades)
python analyze.py --run-dir ../../results/poc/full        # -> metrics/, figures/, REPORT.md (bootstrap seed 0)
git status ../../results/poc/full                         # nothing changed = numbers reproduced exactly
python export_latex.py --det-run ../../results/poc/full_detgrade   # tables/numbers for the Phase 2 report
cd ../..

# 2. Local end-to-end check of the pipeline with fake model outputs (no GPU)
code/poc_pipeline/run_poc.sh mock

# 3. Full GPU rerun on Kaggle (2x T4): package -> push -> wait (~6.7 h) -> download -> grade -> analyse
export KAGGLE_USER=<your kaggle username>     # only needed if ~/.kaggle/kaggle.json is absent
code/poc_pipeline/run_poc.sh smoke 2          # optional: 2 items, all models + judge check (~35 min)
code/poc_pipeline/run_poc.sh rerun            # all 136 questions -> results/poc/rerun/
```
`run_poc.sh <run-id>` packages the code, the CSV and the 136 images into a private Kaggle dataset
(`<user>/attackviz-poc-bundle`; it is created on first use). It then pushes a private GPU notebook
(`<user>/attackviz-poc-<run-id>`) that installs vLLM and runs `run_all.py`, one process per model. It polls until
the notebook finishes, downloads `/kaggle/working/<run-id>` to `results/poc/<run-id>/`, and runs `grade.py` and
`analyze.py`. Use a new run id (lowercase, no underscores), so that `results/poc/full/` is not overwritten.
Greedy decoding on the same GPU type and library versions should give the same outputs, but vLLM does not guarantee
bit-identical generations. Compare `metrics/rq1_summary.csv` with the one in `results/poc/full/`.

**Grading sensitivity check.** Answers are graded by the Phi-4 judge by default. To recompute everything with the
deterministic grader instead:
```bash
cp -R results/poc/full results/poc/full_detgrade && cd code/poc_pipeline
python grade.py   --run-dir ../../results/poc/full_detgrade --grader deterministic
python analyze.py --run-dir ../../results/poc/full_detgrade
```

### Measured cost of the reported run (Kaggle, 2× Tesla T4, 4 vCPU, 31 GB RAM, vLLM 0.34.0)
| model | calls | load (s) | generation (h) | s/call | peak VRAM/GPU (GiB) |
|---|---|---|---|---|---|
| Qwen2.5-VL-32B-AWQ (M0–M3 + QA) | 748 | 376 | 1.37 | 6.6 (M3: 23.8) | 14.5 |
| InternVL3-38B-AWQ (QA) | 272 | 574 | 1.79 | 23.7 | 13.9 |
| Kimi-VL-A3B fp16 (QA) | 272 | 608 | 2.44 | 32.4 | 14.6 |
| Phi-4 judge | 816 | 492 | 0.35 | 1.6 | 13.0 |

Whole notebook: 6.7 h, including 4.4 min of pip install. Peak VRAM includes vLLM's pre-allocated KV cache.
Hardware workarounds for T4 (no bf16, no FlashAttention, 64 KB shared memory) are commented in `config.yaml`.

### Files
| file | role |
|---|---|
| `config.yaml`, `prompts/`, `misleaders.py` | everything that influences a model output |
| `build_requests.py` | `poc_qa.csv` → one request per model call (`requests/<model>.jsonl`) |
| `infer.py` | runs one model with vLLM (or `--backend mock`), resumable, logs timing / tokens / VRAM |
| `run_all.py` | runs all models one after another, writes `manifest.json` and `run_status.json` |
| `grade.py` | parses outputs, grades QA answers (judge + deterministic), CC/CI/IC/II, predictions M0–M4 |
| `analyze.py` | all metrics, bootstrap CIs, McNemar + Holm, RQ2 κ, cost tables, figures, `REPORT.md` |
| `export_latex.py` | LaTeX tables / numbers / figures for `documentation/REPORT/poc/` |
| `kaggle/prepare_kaggle.py`, `kaggle/launcher.py` | Kaggle dataset bundle + notebook script |
| `run_poc.sh` | the end-to-end orchestration above |
| `judge_check.csv` | 20 hand-labelled grading cases, used by the smoke run |

### Outputs (`results/poc/<run>/`)
- `manifest.json`: git commit, data/prompt/config hashes, seed, item list, call counts; `run_status.json`
- `requests/*.jsonl`: every prompt sent; `raw/<model>.jsonl`: every output with tokens, finish reason and batch timing
- `logs/<model>/`: `env.json` (GPU, driver, library versions, download/load/generate seconds), `timing.jsonl`
  (per batch), `vram_trace.csv` (nvidia-smi every 1 s), `stdout.log`; `pip_freeze.txt`, `kernel_timing.txt`
- `graded/`: `predictions.csv` (M0–M4 per question), `qa.csv` (judge + deterministic grade), `outcomes.csv`
  (CC/CI/IC/II per model), `human_validation_sample.csv` (to be graded by a person)
- `metrics/*.csv`, `figures/*.png`, `REPORT.md`
- `_kaggle/`: the notebook output exactly as downloaded, including the notebook log

Other folders in `results/poc/`: `smoke*` are the seven smoke runs used to make the models work on T4 (kept as a
record); `full_detgrade` is the grading sensitivity check above.
