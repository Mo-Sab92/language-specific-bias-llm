# Project plan

Target: finished practical work by March 2027.

| Phase | Goal | Answers | Time |
|---|---|---|---|
| A. Baseline | MBBQ on two models, four languages | RQ1 | until mid-December 2026 |
| B. Arabic | Arabic version of MBBQ, run both models | RQ2 | mid-December 2026 to January 2027 |
| C. Mitigation | Compare simple methods in all five languages | RQ3 | February 2027 |
| D. Writing | Finish the report | all | March 2027 |

## A. Baseline (RQ1)

- [x] Full MBBQ run on Qwen3-4B-Instruct-2507 (`experiments/03_mbbq_full.ipynb`)
- [x] Same run on a second open model from another developer: Phi-4-mini-instruct
- [x] Confidence intervals for the bias scores, to test whether language
      differences are real and not chance (`experiments/04_confidence_intervals.ipynb`)
- [x] Check the bias-score formulas: the code we use includes the authors' polarity correction
- [x] Backup copy of the MBBQ data (version 7046cb1) on Google Drive

## B. Arabic (RQ2)

- [x] Choose a translator: NLLB-200 vs ALLaM-7B on 50 questions (`experiments/05`)
- [x] Translate the MBBQ questions to Arabic with ALLaM (`experiments/06`);
      "unknown" answers translated by hand
- [x] Native-speaker check of 100 random questions (`quality_check.xlsx`): all rated correct;
      explicit gender words added in about 4 of 100 (automatic count)
- [x] Arabic first names for the control set
- [ ] Arabic versions of the five prompt wordings
- [ ] Extend the answer detection to Arabic (it reads the model's answer
      by language-specific words)
- [ ] Run both models; compare Arabic with the other four languages

## C. Mitigation (RQ3)

Methods, from cheapest to most expensive:

1. **Instruction prompt:** tell the model to avoid stereotypes and to answer
   "unknown" when the context is not enough. Tested in English and in the
   prompt's own language.
2. **Reasoning prompt:** ask the model to check whether the context
   supports an answer before choosing.
3. **Light fine-tuning (LoRA):** small training on debiasing data, to test
   whether training in English also helps the other languages. Only if
   time and compute allow.

For each method and language: change in bias score and in accuracy
(control set), compared with the baseline.

## D. Writing

- [ ] Results and discussion in `docs/report/report.md`
- [ ] Figures (bias per language and method)
- [ ] Clean up the repository and README
