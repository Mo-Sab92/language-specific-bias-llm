# Language-Specific Bias in Generative LLMs
Practical work report (draft, built step by step)

## 1. Introduction
*To be written once the experiments are done.*

## 2. Related Work

> DRAFT written from the abstracts and the MBBQ paper. TODO: read each
> paper in full and check every claim before finalizing.

Large language models (LLMs) are used by speakers of many languages, but
bias evaluation and mitigation have mostly been developed for English.
Neplenbroek et al. (2024) introduce MBBQ, a translated and hand-checked
subset of the BBQ benchmark in Dutch, Spanish and Turkish, with a control
set that separates task accuracy from bias. They find that models show
significantly different bias across prompting languages, even when
cultural differences and accuracy are controlled.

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

*TODO: describe models, prompts and bias scores after reproducing.*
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
