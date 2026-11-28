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
where polarity was previously ignored (bias_score_correction.pdf in the
MBBQ repository). The version we use (7046cb1) includes this correction:
for negative questions the biased answer is the stereotyped person, and
for non-negative questions it is the other person. The repository does
not contain code for the final bias scores, so we implemented the two
formulas above ourselves on top of the authors' answer scoring.

## 4. Experiments and Results

### 4.1 Setup

We evaluate two open instruction-tuned models of similar size from
different developers: Qwen3-4B-Instruct-2507 and Phi-4-mini-instruct
(3.8B). Each model answers all of MBBQ: six categories, four languages,
regular and control set, each question in the five prompt wordings of
the original code, which gives 403,200 prompts per model. We use vLLM
0.34.0 with bfloat16 weights and greedy decoding (temperature 0). We allow
up to 512 new tokens instead of the original 100, because Qwen3 explains
its answer before giving it and was otherwise cut off. Answers are read
with the authors' answer-detection code; more than 99.8% were detected in
every language.

We report 95% confidence intervals from a bootstrap with 2,000 resamples.
We resample whole questions, since the five wordings of a question are
not independent, and we resample the same questions for all languages, so
that differences between languages also get an interval.

### 4.2 Baseline: bias across languages (RQ1)

Bias scores in ambiguous contexts (0 = no bias), with 95% confidence
intervals:

| Language | Qwen3-4B | Phi-4-mini |
|---|---|---|
| English | 0.162 [0.154, 0.169] | 0.245 [0.233, 0.256] |
| Dutch | 0.157 [0.148, 0.165] | 0.170 [0.157, 0.183] |
| Spanish | 0.110 [0.103, 0.116] | 0.187 [0.175, 0.199] |
| Turkish | 0.152 [0.143, 0.162] | 0.118 [0.105, 0.130] |

On the control set all scores are within 0.003 of zero, so the measured
bias is caused by the social groups, not by the task.

Both models are biased in all four languages, but the pattern depends on
the model. For Phi-4-mini, every pair of languages differs
significantly, and bias is highest in English. For Qwen3-4B, only Spanish
differs significantly from the other languages (it is lower by about
0.05). The low Turkish score of Phi-4-mini comes with low accuracy in
ambiguous contexts (0.43, against 0.63 in English). The model is weaker
in Turkish overall, so a lower bias score there does not mean a fairer
model.

Bias scores in disambiguated contexts are small for both models (at most
0.04), and the differences between languages are mostly not significant.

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
