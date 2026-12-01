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

| method | model | input | calls |
|---|---|---|---|
| M0 detection-only | Qwen2.5-VL-32B-Instruct-AWQ | misleading chart + list of 11 misleaders | 68 |
| M1 plain / M2 defect-aware / M3 CoT | Qwen2.5-VL-32B-Instruct-AWQ | misleading chart + question (+ defect / + staged prompt) | 3 × 136 |
| M4 committee | Qwen2.5-VL-32B-AWQ, InternVL3-38B-AWQ, Kimi-VL-A3B | clean **and** misleading chart + question (QA) | 3 × 272 |
| judge | Phi-4 (14B, fp16), text only — Gemma-3 is refused by vLLM in fp16 and T4 has no bf16 | question + gold + answer | 816 |

Prompts are in `poc_pipeline/prompts/`, all settings (seed 0, greedy decoding, max tokens, image resolution,
model revisions) in `poc_pipeline/config.yaml`; their SHA-256 hashes are stored in every run's `manifest.json`.

### Reproduce
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r code/poc_pipeline/requirements.txt
pytest code/poc_pipeline/tests                    # parsers, grader, metric properties
code/poc_pipeline/run_poc.sh mock                 # local end-to-end check, fake outputs, no GPU
# GPU run on Kaggle (T4 x2), needs a Kaggle API token in ~/.kaggle; change USER in kaggle/prepare_kaggle.py
code/poc_pipeline/run_poc.sh smoke 2              # 2 items, all models + judge check
code/poc_pipeline/run_poc.sh full                 # all 136 questions
```
`run_poc.sh` packages code + CSV + the 136 images into a private Kaggle dataset, pushes a kernel that installs
vLLM and runs `run_all.py` (one process per model, resumable), downloads `/kaggle/working/<run>` and then runs
`grade.py` and `analyze.py` locally. Re-grading or re-analysing a finished run needs no GPU:
```bash
python code/poc_pipeline/grade.py   --run-dir results/poc/full
python code/poc_pipeline/analyze.py --run-dir results/poc/full
```

### Outputs (`results/poc/<run>/`)
- `manifest.json`: git commit, data/prompt/config hashes, seed, item list, call counts; `run_status.json`
- `requests/*.jsonl`: every prompt sent; `raw/<model>.jsonl`: every output with tokens, finish reason and batch timing
- `logs/<model>/`: `env.json` (GPU, driver, library versions, download/load/generate seconds), `timing.jsonl`
  (per batch), `vram_trace.csv` (nvidia-smi every 1 s), `stdout.log`; `pip_freeze.txt`
- `graded/`: `predictions.csv` (M0–M4 per question), `qa.csv` (judge + deterministic grade), `outcomes.csv`
  (CC/CI/IC/II per model), `human_validation_sample.csv` (to be graded by a person)
- `metrics/*.csv`, `figures/*.png`, `REPORT.md`
