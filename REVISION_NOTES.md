# Phase 2 revision notes

Branch `phase2-revision`. Every number below is copied from `documentation/REPORT/generated/results_macros.tex`
(written by `code/poc_pipeline/export_latex.py`); nothing here is typed by hand into the report.

## Headline results (68 PoC items, 136 questions, deterministic grader)

| method | macro-F1 [95% CI] |
|---|---|
| M3 defect-menu CoT (best single-model prompt) | 0.64 [0.57, 0.72] |
| M4 committee (sees the original chart) | 0.76 [0.69, 0.82] |
| B2 metadata logistic regression | 0.56 [0.48, 0.63] |
| M2-T: M2 prompt without the image | 0.45 [0.38, 0.52] |
| M2-wrong: M2 with a wrong misleader | 0.54 |

- M3 is above B2 but not significantly (difference +0.09 [−0.01, 0.18], Holm p = 0.069): no prompt passes success level 3.
- Question form differs: 91% of relevant but 34% of irrelevant questions end with PlotQA's detached " ?".
- Baseline B3 (question-only TF-IDF LR) was removed from the study on 4 December 2026.
- M2 uses the chart: M2 − M2-T = +0.13 [0.05, 0.21], Holm p = 0.001 (success level 4).
- On original charts (target misleader absent) M1–M3 still call 4%, 22% and 49% of questions relevant.
- A repeated greedy committee run reproduced all 816 answers (0.0% changed).
- Deterministic grader vs Phi-4 judge: 95.5% agreement, κ = 0.89; no conclusion changes.

## Checks (4 December 2026)

- PDF: 36 pages; the main text (Sections 1–10, including the contribution table) ends on page 10; References start on page 11.
- No undefined references, no `TBD` markers; `\TODO` remains only in the team-only cells listed below.
- `phase2_extra/check_abbrev.py`: 0 abbreviations missing from Appendix A. `pytest`: 35 passed.
- Fresh clone + new venv + `code/README.md` level A: `git status` empty, i.e. every generated table and number
  reproduced byte for byte (8 s of CPU commands).
- Every row of the rebuttal tables resolves to a location in the PDF (table below).

## Still open for the team

- Table 9 (contributions): revision hours (`\TODO{hours}`), and confirm Karolina Dunal's hours (no git commits under her name).
- LLM declaration: what the authors checked by hand (`\TODO`).
- Confirm the original-chart audit review sheet (`annotation/original_chart_audit_review.csv`).
- Deferred with weeks in the work plan: relevance-label agreement and adjudication (8–14 Dec), 200-answer grader
  validation (15–21 Dec), severity (Phase 3).
- Repository is private: make it public (or give the graders access) before submission.
- Pull request into `main` and tag `phase2-submission` not created yet.

## Rebuttal rows → PDF locations

## Review (Table 14)

| row | decision | cited locations (PDF page) | all resolve | content checked |
|---|---|---|---|---|
| 1 (RR5) | Fixed | Table 10 (p. 16); Table 1 (p. 3) | yes | yes |
| 2 (RR5) | Fixed | Table 10 (p. 16); Table 1 (p. 3) | yes | yes |
| 3 (RR5) | Fixed | Table 1 (p. 3); Appendix B (p. 16) | yes | yes |
| 4 (RR5) | Fixed | Table 10 (p. 16); Table 1 (p. 3) | yes | yes |
| 5 (RR5) | Fixed | Table 10 (p. 16); Table 1 (p. 3) | yes | yes |
| 6 (RR5) | Fixed | Table 10 (p. 16); Table 1 (p. 3) | yes | yes |
| 7 (RR5) | Fixed | Table 12 (p. 19) | yes | yes |
| 8 (RR5) | Fixed | Table 10 (p. 16) | yes | yes |
| 9, 10, 37 (RR5) | Fixed | Table 1 (p. 3); Section 1.1 (p. 2) | yes | yes |
| 11 (RR9) | Fixed | Appendix A (p. 14); Table 10 (p. 16); Section 2.2 (p. 4); Table 4 (p. 7); Section 1 (p. 1); Table 1 (p. 3); Section 4.1 (p. 7); Section 6 (p. 8) | yes | yes |
| 12 (RR9) | Fixed (Mukherjee et al., Methani et al.); Rejected (Chen et al.\ page range) | — | yes | yes |
| 13 (RR9) | Fixed | Section 10 (p. 10) | yes | yes |
| 14 | Fixed | — | yes | yes |
| 15 | Fixed | — | yes | yes |
| 16 | Fixed (five works); Rejected (DePlot) | Section 1 (p. 1); Appendix B (p. 16); Section 8 (p. 9) | yes | yes |
| 17 (RR1, FA1) | Fixed | Table 4 (p. 7); Section 2.1 (p. 2); Table 2 (p. 4) | yes | yes |
| 18 (RR1) | Fixed (protocol); Deferred (relevance agreement, 8--14 Dec) | Section 2.1 (p. 2); Section 3.1 (p. 6); Table 13 (p. 20) | yes | yes |
| 19 (RR7) | Rejected (superseded) / Fixed | Section 3 (p. 6); Section 9 (p. 9) | yes | yes |
| 20 (RR6) | Fixed | Section 3 (p. 6); Section 9 (p. 9) | yes | yes |
| 21 (RR6) | Fixed (AttackViz); Rejected, superseded (VisDeception) | Table 4 (p. 7); Table 16 (p. 28); Section 3.1 (p. 6) | yes | yes |
| 22 | Fixed | Section 3.1 (p. 6) | yes | yes |
| 23 (RR3, FA3) | Fixed | Section 2.3 (p. 4) | yes | yes |
| 24 (RR3) | Fixed | Section 2.3 (p. 4) | yes | yes |
| 25 (RR2, FA1) | Fixed | Section 2.1 (p. 2) | yes | yes |
| 26 (RR8) | Fixed (open) / Rejected (closed) | Section 4.1 (p. 7); Section 6 (p. 8) | yes | yes |
| 27 | Fixed | Figure 1 (p. 5); Table 3 (p. 5) | yes | yes |
| 28 (RR8) | Fixed | Table 13 (p. 20) | yes | yes |
| 29, 30, 38 (RR4, RR10) | Fixed | Section 2.2 (p. 4); Table 3 (p. 5); Section 5 (p. 7); Section 2.3 (p. 4) | yes | yes |
| 31 (RR6) | Fixed | Section 9 (p. 9) | yes | yes |
| 32 | Fixed | Section 2.1 (p. 2) | yes | yes |
| 33 | Fixed (pilot, grader); Deferred (200-answer validation, 15--21 Dec) | Section 5 (p. 7); Table 29 (p. 33); Table 13 (p. 20); Table 28 (p. 33) | yes | yes |
| 34 | Fixed | Section 5 (p. 7); Section 2.3 (p. 4); Section 2.1 (p. 2); Section 2.2 (p. 4); Table 7 (p. 9) | yes | yes |
| 35 (FA1) | Fixed (protocol, pilot); Deferred (adjudication, 8--14 Dec) | Section 2.1 (p. 2); Section 3.1 (p. 6); Table 23 (p. 31); Table 13 (p. 20) | yes | yes |
| 36 | Fixed | — | yes | yes |
| 40 | Fixed | Section 1.1 (p. 2); Table 1 (p. 3) | yes | yes |
| FA2 | Fixed | Section 10 (p. 10) | yes | yes |
| FA3 | Fixed (metric, protocol); Rejected (table-based method) | Section 2.3 (p. 4); Section 4.3 (p. 7); Section 8 (p. 9) | yes | yes |
| FA4 | Fixed | Section 10 (p. 10) | yes | yes |

## Q&A (Table 15)

| row | decision | cited locations (PDF page) | all resolve | content checked |
|---|---|---|---|---|
| 1 | Fixed | Section 5 (p. 7); Table 7 (p. 9); Table 32 (p. 34) | yes | yes |
| 2 | Fixed | Section 2.3 (p. 4); Appendix G (p. 33) | yes | yes |
| 3 | Fixed | Section 2.3 (p. 4); Section 2.1 (p. 2) | yes | yes |
| 4 | Fixed | Section 3.1 (p. 6) | yes | yes |
| 5 | Fixed; earlier answer withdrawn | Section 2.3 (p. 4); Section 4.2 (p. 7); Table 6 (p. 9) | yes | yes |
| 6 | Rejected (superseded) | Section 2.1 (p. 2) | yes | yes |
| 7 | Fixed | Section 5 (p. 7); Table 6 (p. 9); Table 24 (p. 31); Section 2.1 (p. 2) | yes | yes |
| 8 | Fixed | Section 2.3 (p. 4); Section 8 (p. 9) | yes | yes |
| 9 | Fixed; earlier answer corrected | Section 4.1 (p. 7); Table 14 (p. 23) | yes | yes |
| 10 | Rejected (superseded) | Section 4.1 (p. 7) | yes | yes |
| 11 | Fixed (mitigated, not removed) | Section 8 (p. 9) | yes | yes |
| 12 | Deferred | Section 8 (p. 9) | yes | yes |
| 13 | Fixed | Section 5 (p. 7); Table 30 (p. 34) | yes | yes |
| 14 | Fixed; earlier answer corrected | Section 3.1 (p. 6) | yes | yes |
| 15 | Fixed | Table 33 (p. 35); Section 2.2 (p. 4); Section 2.3 (p. 4) | yes | yes |
| 16 | Fixed | Section 2.2 (p. 4); Table 7 (p. 9) | yes | yes |
| 17 | Fixed | Section 3.1 (p. 6); Section 4.3 (p. 7) | yes | yes |
| 18 | Fixed (mitigated, not removed) | Table 27 (p. 33); Section 2.3 (p. 4); Section 8 (p. 9) | yes | yes |
| 19 | Fixed | Section 2.3 (p. 4); Section 8 (p. 9) | yes | yes |
| 20 | Fixed | Section 5 (p. 7) | yes | yes |
