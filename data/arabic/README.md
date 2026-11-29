# Arabic MBBQ

An Arabic (Modern Standard Arabic) version of MBBQ, made in this project.
How it was built and checked: `docs/report/report.md`, section 3.3, and
`experiments/05_translation_test.ipynb` and `experiments/06_translate_arabic.ipynb`.

| File | Content |
|---|---|
| `mbbq_arabic/*_ar.jsonl` | The 12 data files (6 categories, regular and control set), 20,160 questions, same format and ids as the original MBBQ files |
| `mbbq_arabic/quality_check.xlsx` | Native-speaker check of 100 random questions |
| `mbbq_arabic/flagged_translations.csv` | Texts flagged by the automatic check (3 texts, flagged only for their length) |
| `unknown_phrases.csv` | Hand translations of the 10 "unknown" answers |
| `control_names.csv` | Arabic first names used in the control set |
| `answer_detection_ar.csv` | Arabic prompt wordings and answer phrases for the authors' answer-detection code |

To use it with the MBBQ code, copy the `*_ar.jsonl` files into MBBQ's `data/`
folder and load `answer_detection_ar.csv` as in `experiments/03_mbbq_full.ipynb`,
section 3b.

Translation: machine translation with ALLaM-7B-Instruct-preview
(humain-ai, Apache-2.0), with names, "unknown" answers and prompts done by hand.

## License and credit

Based on MBBQ by Neplenbroek, Bisazza and Fernández (2024),
https://github.com/Veranep/MBBQ (version 7046cb1), licensed
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Changes: translated from the English MBBQ into Arabic. This Arabic
version is shared under the same license.
