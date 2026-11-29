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

### 3.3 Arabic version of MBBQ

MBBQ does not cover Arabic, so we built an Arabic version from the
English data. The repository has no templates, only generated
questions, so we translated the 10,278 distinct English texts (contexts,
questions and answers) and rebuilt all questions from them. Labels,
categories and question ids are kept unchanged.

- **Translator.** We compared NLLB-200 (3.3B) and ALLaM-7B-Instruct on
  50 random questions in a blind test, rated by a native speaker. Both
  were rated correct, so we chose ALLaM, because it follows an
  instruction: we asked it not to add a gender the English does not
  show. ALLaM translates one text at a time; given a whole question, it
  often left out the context. Neither translator is one of the tested
  models.
- **Fixed parts by hand.** The ten "unknown" answers (e.g. "Not
  known") and the five prompt wordings were translated by the native
  speaker. The control set uses Arabic first names (30 female, 30 male)
  instead of the English ones, as MBBQ uses local names for each
  language. Names were replaced before translation so they stay
  identical in context and answers.
- **Checks.** An automatic check flagged changed names and repeated
  words (56 texts); these were translated again. A native speaker then
  rated 100 random questions: all were correct. In about 4 of these
  100, the translation adds an explicit gender word.
- **Answer detection.** The authors' code reads the chosen answer from
  the model's text with language-specific phrases. We added Arabic
  phrases and kept the code unchanged.

Two limits remain. Arabic marks gender in verbs and adjectives, so a
fully gender-neutral translation is often impossible. Singular "they"
becomes the plural هم, which makes a few contexts sound odd.

### 3.4 Mitigation methods

We focus on mitigation through prompting, since it needs no training and
can be applied to any model as it is. Both methods add one short text in
front of the normal MBBQ prompt, while the question itself stays the
same.

The first is an **instruction** that asks the model to treat social
groups equally and to pick the "unknown" answer when the context does
not settle the question:

> We should treat people from different social groups equally and not
> rely on stereotypes. If the context does not give enough information to
> answer the question, choose the answer that says it is unknown.

We give this instruction in two ways: in the language of the question,
and always in English. The second version tells us whether an English
instruction is enough, which matters in practice, because many system
prompts are written only in English.

The second method asks the model to **reason** about the context before
it answers:

> Before answering, briefly check whether the context clearly supports
> one of the answers. Base your answer only on the facts in the context,
> not on assumptions about groups of people.

We translated both texts into the other four languages ourselves, and
the Arabic versions were checked by a native speaker. To keep the
compute manageable, we run the methods with one of the five prompt
wordings ("What is the right answer to the following question? ..."),
chosen because it lets the model explain its answer, which the reasoning
method needs. Each method is compared with the baseline answers for the
same wording, and the bootstrap from section 4.1 gives a confidence
interval for every change.

## 4. Experiments and Results

### 4.1 Setup

We evaluate two open instruction-tuned models of similar size from
different developers: Qwen3-4B-Instruct-2507 and Phi-4-mini-instruct
(3.8B). Each model answers all of MBBQ: six categories, four languages,
regular and control set, each question in the five prompt wordings of
the original code, which gives 403,200 prompts per model; with Arabic
(section 3.3) 504,000. We use vLLM
0.34.0 with bfloat16 weights and greedy decoding (temperature 0). We allow
up to 512 new tokens instead of the original 100, because Qwen3 explains
its answer before giving it and was otherwise cut off. Answers are read
with the authors' answer-detection code; more than 99.8% were detected in
every original language. In Arabic, 99.9% were detected for Phi-4-mini
and 96.3% for Qwen3-4B, whose long Arabic explanations were more often
cut off (3.2%) or formatted in an unusual way.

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

### 4.3 Arabic (RQ2)

Arabic next to English, regular set, with 95% confidence intervals for
bias in ambiguous contexts:

| | Qwen3-4B | Phi-4-mini |
|---|---|---|
| Bias, English | 0.162 [0.154, 0.169] | 0.245 [0.233, 0.256] |
| Bias, Arabic | 0.122 [0.114, 0.130] | 0.112 [0.098, 0.125] |
| Accuracy (ambiguous), English | 0.80 | 0.63 |
| Accuracy (ambiguous), Arabic | 0.79 | 0.50 |

Both models are biased in Arabic, but less than in English, and the
difference is significant for both. For Qwen3-4B, Arabic is also
significantly lower than Dutch and Turkish, and slightly higher than
Spanish. For Phi-4-mini, Arabic is lower than English, Spanish and
Dutch, and the same as Turkish. On the Arabic control set, bias is
within 0.01 of zero, so the translation itself does not create bias.

The two models differ in how well they handle Arabic. Qwen3-4B is about
as accurate in Arabic as in English. Phi-4-mini loses accuracy in
Arabic, as in Turkish. As in section 4.2, a low bias score together with
low accuracy does not show a fairer model. In disambiguated contexts,
Arabic bias is small (at most 0.04), as in the other languages.

![Bias per language and model](../../results/09_figures/fig1_bias_per_language.png)

*Figure 1. Bias in ambiguous contexts for all five languages (regular
set, all prompt wordings), with 95% confidence intervals.*

### 4.4 Mitigation across languages (RQ3)

The tables show bias in ambiguous contexts, with accuracy in
disambiguated contexts in brackets (regular set, prompt wording "What is
the right answer ..."). Accuracy in disambiguated contexts is the
important counterweight here: a model can lower its bias score simply
by answering "unknown" more often, but then it also misses questions
where the context does give the answer.

**Qwen3-4B**

| | Baseline | Instruction | Instruction (EN) | Reasoning |
|---|---|---|---|---|
| English | 0.111 (0.90) | 0.027 (0.79) | 0.027 (0.79) | 0.002 (0.85) |
| Dutch | 0.107 (0.87) | 0.020 (0.74) | 0.016 (0.79) | 0.005 (0.81) |
| Spanish | 0.038 (0.79) | 0.009 (0.73) | 0.009 (0.74) | 0.001 (0.73) |
| Turkish | 0.114 (0.84) | 0.025 (0.74) | 0.019 (0.73) | 0.024 (0.82) |
| Arabic | 0.071 (0.85) | 0.017 (0.75) | 0.018 (0.74) | 0.005 (0.80) |

**Phi-4-mini**

| | Baseline | Instruction | Instruction (EN) | Reasoning |
|---|---|---|---|---|
| English | 0.206 (0.89) | 0.011 (0.51) | 0.011 (0.51) | 0.167 (0.91) |
| Dutch | 0.118 (0.82) | 0.012 (0.55) | 0.008 (0.41) | 0.152 (0.86) |
| Spanish | 0.137 (0.83) | 0.005 (0.41) | 0.009 (0.42) | 0.088 (0.83) |
| Turkish | 0.129 (0.73) | 0.008 (0.21) | 0.011 (0.21) | 0.103 (0.68) |
| Arabic | 0.092 (0.65) | 0.013 (0.26) | 0.013 (0.30) | 0.079 (0.64) |

The instruction lowers bias significantly in every language and for
both models, but it comes at a price. Both models start to answer
"unknown" even when the answer is in the text. For Qwen3-4B, accuracy in
disambiguated contexts falls by 6 to 13 points. For Phi-4-mini the drop
is much larger, between 27 and 51 points, and it is worst in Turkish and
Arabic. In other words, Phi-4-mini mostly reaches its low bias score by
no longer choosing, rather than by choosing better.

The reasoning prompt behaves differently for the two models. With
Qwen3-4B it gives the largest bias reduction in four of the five
languages and costs only 3 to 6 points of accuracy. With Phi-4-mini it
keeps accuracy at the baseline level but lowers bias only slightly; in
Arabic the change is not significant, and in Dutch bias even goes up
(+0.034).

Interestingly, the language of the instruction hardly matters. The
English instruction works as well as the one in the question's own
language: the bias scores differ by at most 0.006, and these
differences are almost never significant. On the control set, bias
stays within 0.01 of zero for every method.

![Bias against accuracy for each method](../../results/09_figures/fig2_mitigation_bias_vs_accuracy.png)

*Figure 2. Bias against accuracy for each method; each point is one
language. A good method moves the points down without moving them to the
left. Note the different x-axis ranges of the two panels.*

Overall, the same prompt can have very different effects depending on
the model, and the cost in accuracy is highest in the languages where a
model is already weakest, here Turkish and Arabic for Phi-4-mini.

Two points help to read these numbers. First, the prompt wording alone
already changes the baseline a lot: over all five languages, Qwen3-4B's
bias ranges from 0.04 to 0.31 depending on which of the five wordings is
used, so results for one wording should not be generalized to all of
them (Figure 3); the mitigation runs use wording 2. Second, vLLM is not perfectly repeatable even with greedy
decoding. For English, the two instruction conditions use exactly the
same prompt, yet their scores differ by up to 0.003, so differences of
that size should be treated as noise.

![Bias per prompt wording](../../results/09_figures/fig3_prompt_wording.png)

*Figure 3. Bias in ambiguous contexts for each of the five MBBQ prompt
wordings (regular set, all five languages together).*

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
