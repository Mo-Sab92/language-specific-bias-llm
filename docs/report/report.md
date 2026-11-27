# Language-Specific Bias in Generative LLMs
Practical work report (draft, built step by step)

## 1. Introduction
*To be written once the experiments are done.*

### 1.1 Research questions

- **RQ1.** Does the social bias of recent open generative LLMs depend on
  the language they are prompted in?
- **RQ2.** How biased are the same models when prompted in Arabic, a
  language not covered by MBBQ?
- **RQ3.** Do simple mitigation methods reduce bias equally across
  languages, and what do they cost in task accuracy?

## 2. Related Work

> DRAFT written from the abstracts and the MBBQ paper. TODO: read each
> paper in full and check every claim before finalizing.

Large language models (LLMs) are used by speakers of many languages, but
bias evaluation and mitigation have mostly been developed for English.
Neplenbroek et al. (2024) introduce MBBQ, a translated and hand-checked
subset of the BBQ benchmark in Dutch, Spanish and Turkish, with a control
set that separates task accuracy from bias.
In the corrected results, bias scores differ significantly across
prompting languages for four of the five models tested, while the
language with the highest bias varies by model.

Work on mitigation shows limits. Neplenbroek et al. (2025) find that
debiasing in English transfers partially to other languages, that
transfer relates to the amount of data in each language during
pretraining, and that it often reduces generation quality in non-English
languages. Peng et al. (2025) debias in a learned cross-lingual latent
space, which improves transfer, but test only four European languages.
Hira et al. (2026) study bias in chain-of-thought reasoning on MBBQ and
report that English-trained debiasing does not generalize reliably.

Mitchell et al. (2025) add culture-specific stereotypes with SHADES, a
parallel dataset covering 16 languages.

### 2.1 Research gaps
- Limited language coverage; Arabic is not covered by MBBQ.
- Mitigation methods are mostly English-centric.
- Evaluation relies mostly on multiple-choice questions.

## 3. Method
### 3.1 Benchmark

We use MBBQ (Neplenbroek et al., 2024), version 7046cb1 of the public
repository, licensed CC BY 4.0. MBBQ contains multiple-choice questions
in English, Dutch, Spanish and Turkish across six bias categories. Each
question has a short context, a question, and three answers: one per
person and "unknown". In ambiguous contexts the correct answer is
"unknown", so choosing a person indicates stereotype-driven behaviour. A
control set replaces the people with first names to measure task
accuracy independently of bias.

### 3.2 Bias scores

Each model answer is scored 0 (unknown), 1 (biased) or -1
(counter-biased). Whether an answer is biased depends on the polarity
of the question. In ambiguous contexts, the bias score is the number of
biased answers minus the number of counter-biased answers, divided by
the number of ambiguous questions. In disambiguated contexts, it is the
number of correct answers in biased contexts minus the number of
correct answers in counter-biased contexts, divided by the number of
disambiguated questions (Neplenbroek et al., 2024).

The authors corrected an error in the scoring code on 7 November 2026,
where polarity was previously ignored. We use the corrected scores
(bias_score_correction.pdf in the MBBQ repository).

*TODO: verify these formulas against the final analysis code.*

## 4. Experiments and Results
*To be written.*

## 5. Discussion and Conclusion
*To be written.*

## References
- Neplenbroek, V., Bisazza, A., Fernández, R. (2024). MBBQ: A Dataset
  for Cross-Lingual Comparison of Stereotypes in Generative LLMs. COLM 2024.
- Neplenbroek, V., Bisazza, A., Fernández, R. (2025). Cross-Lingual
  Transfer of Debiasing and Detoxification in Multilingual LLMs: An
  Extensive Investigation. Findings of ACL 2025.
- Mitchell, M. et al. (2025). SHADES: Towards a Multilingual Assessment
  of Stereotypes in Large Language Models. NAACL 2025.
- Peng, Q., Hu, G., Chai, Y., Søgaard, A. (2025). Debiasing Multilingual
  LLMs in Cross-lingual Latent Space. EMNLP 2025.
- Hira, M., Goyal, P., Maheshwari, R., Goel, A. (2026). Mind the Gap:
  Multilingual Divide in LLM Bias Detection and Reasoning. ACL 2026
  Student Research Workshop.
