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
