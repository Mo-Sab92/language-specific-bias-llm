# Language-Specific Bias in Generative LLMs

Does a language model show the same social bias in every language? And
does a simple fix that reduces bias in English also work in other
languages? This practical work looks at both questions with two recent
open models, Qwen3-4B-Instruct-2507 and Phi-4-mini-instruct, in five
languages: English, Dutch, Spanish, Turkish and Arabic.

We build on MBBQ (Neplenbroek et al., 2024), a multilingual version of
the BBQ bias benchmark, and add an Arabic version that we created for
this project.

## What we found

- **Bias depends on the language and on the model.** Both models are
  biased in all five languages, but the pattern differs. Phi-4-mini is
  most biased in English (0.245) and clearly less in the other
  languages, while Qwen3-4B is fairly similar across languages, with
  Spanish as the lowest.
- **Arabic shows less bias than English for both models**
  (Qwen3-4B 0.122 vs 0.162, Phi-4-mini 0.112 vs 0.245). For Phi-4-mini
  this goes together with much lower accuracy in Arabic, so the lower
  score partly reflects weaker understanding rather than fairer answers.
- **Short prompts reduce bias in every language, but at a cost.** An
  instruction to avoid stereotypes brings bias close to zero, but the
  models then also answer "unknown" when the text does give the answer.
  For Phi-4-mini this costs up to half of those answers, most of all in
  Turkish and Arabic. A short reasoning prompt works well for Qwen3-4B
  and keeps accuracy, but helps Phi-4-mini only a little.
- **An English instruction works as well as one in the question's own
  language.**

All scores come with 95% bootstrap confidence intervals. The full
write-up is in [`docs/report/report.md`](docs/report/report.md).

## Arabic MBBQ

The Arabic version (20,160 questions, same format and ids as MBBQ) is in
[`data/arabic/`](data/arabic/). It was machine-translated with
ALLaM-7B-Instruct, with names, "unknown" answers and prompts done by
hand, and checked by a native speaker. See
[`data/arabic/README.md`](data/arabic/README.md) for details.

## Repository

| Folder | Content |
|---|---|
| `experiments/` | Notebooks, numbered in the order they were run |
| `results/` | Result tables for each notebook (same numbers) |
| `data/arabic/` | Arabic MBBQ, Arabic prompts and answer phrases |
| `data/mitigation/` | Mitigation prompts in five languages |
| `data/translation_test/` | Blind comparison of two translators |
| `third_party/MBBQ/` | Unmodified MBBQ code (commit 7046cb1) |
| `docs/report/` | Practical work report |

The notebooks:

| Notebook | What it does | Runs on |
|---|---|---|
| `01_environment_check` | Checks the GPU and libraries | Colab |
| `02_mbbq_small_sample` | First small run (Age, English and Dutch) | Colab |
| `03_mbbq_full` | Full benchmark for one model, five languages | Colab (L4/A100) |
| `04_confidence_intervals` | Bootstrap intervals and language differences | Laptop |
| `05_translation_test` | NLLB-200 vs ALLaM on 50 questions | Colab |
| `06_translate_arabic` | Builds the Arabic MBBQ | Colab |
| `07_mitigation` | Instruction and reasoning prompts | Colab (L4/A100) |
| `08_mitigation_ci` | Intervals for each change against the baseline | Laptop |
| `09_figures` | The figures of the report | Laptop |

To reproduce a run, open a Colab notebook, choose an L4 or A100 GPU and
run the cells from the top; each notebook explains its settings. The
benchmark notebooks use vLLM 0.34.0 and save every finished part to
Google Drive, so an interrupted run can simply be started again.

## License and credit

Our code is under the MIT license. MBBQ and the Arabic data derived
from it are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Neplenbroek, V., Bisazza, A., Fernández, R. (2024). MBBQ: A Dataset for
Cross-Lingual Comparison of Stereotypes in Generative LLMs. COLM 2024.
https://github.com/Veranep/MBBQ
