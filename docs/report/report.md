# Language-Specific Bias in Generative LLMs
Practical work report

## 1. Introduction

Large language models are now used by speakers of many languages, often
through the same model and the same safety measures. Most of what we know
about their social bias, however, comes from English. Benchmarks were
built in English first, and methods to reduce bias are usually designed
and tested in English as well. Whether a model treats social groups the
same way when it is asked in Dutch, Turkish or Arabic is much less clear,
and so is the question of whether a fix that works in English carries
over to other languages.

This practical work looks at both questions. We start from MBBQ
(Neplenbroek et al., 2024), a multilingual version of the BBQ bias
benchmark, and run it on two recent open models of similar size,
Qwen3-4B-Instruct-2507 and Phi-4-mini-instruct. Because MBBQ does not
include Arabic, we built an Arabic version ourselves, which lets us
include a language with a different script, rich grammatical gender and
far less attention in bias research. Finally, we test two short prompts
that are meant to reduce bias and measure what they change in each
language, both in bias and in accuracy.

### 1.1 Research questions

- **RQ1.** Does the social bias of recent open generative LLMs depend on
  the language they are prompted in?
- **RQ2.** How biased are the same models when prompted in Arabic, a
  language not covered by MBBQ?
- **RQ3.** Do simple mitigation methods reduce bias equally across
  languages, and what do they cost in task accuracy?

### 1.2 Contributions

- A replication of MBBQ on two recent models, with confidence intervals
  for every score and for every difference between languages.
- An Arabic version of MBBQ (20,160 questions), checked by a native
  speaker and shared under the same license as the original.
- A comparison of two prompt-based mitigation methods in five languages,
  which shows that lower bias scores can come at a large cost in
  accuracy, especially in the languages where a model is weakest.

## 2. Related Work

**Measuring bias with questions.** BBQ (Parrish et al., 2022) measures
social bias in question answering with short multiple-choice questions.
Each question comes in two versions: an ambiguous one, where the context
does not reveal the answer and "unknown" is correct, and a disambiguated
one, where it does. A model that picks a person in the ambiguous version
relies on stereotypes; a model that ignores the context in the
disambiguated version is simply less accurate. MBBQ (Neplenbroek et al.,
2024) translates a subset of BBQ into Dutch, Spanish and Turkish. The
authors removed stereotypes that do not hold in all four cultures, had
the translations checked by hand, and added a control set with first
names instead of social groups, so that accuracy can be measured apart
from bias. In their corrected results, models are biased in most
languages, and for several of the five models the bias differs
significantly between languages, without one language being the most
biased for all models.

**Reducing bias across languages.** Neplenbroek et al. (2025) fine-tune
models in English to reduce bias and toxicity and then test them in
other languages. The effect does carry over, and how much of it carries
over can be predicted from how much data the model saw in each language
during pretraining. The transfer often comes at a cost, though: the
models write less fluent and less varied text in the other languages.
Peng et al. (2025) take a different route and debias in a shared latent
space learned from parallel text, which improves both the debiasing
itself and its transfer between languages; their experiments cover
English, French, German and Dutch.

**What is still open.** Most of this work covers a handful of mostly
European languages, and Arabic is not part of MBBQ. Mitigation is
usually studied through training, while cheaper methods such as
prompting, which anyone can apply to a model as it is, have received
less attention across languages. Our work adds Arabic to MBBQ and
compares two prompt-based methods in all five languages.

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
English data. The repository contains only the generated questions, not
the templates behind them, so we translated the 10,278 distinct English
texts (contexts, questions and answers) and rebuilt every question from
them. Labels, categories and question ids stay exactly as in the
original.

Before translating everything, we compared two translation models on 50
random questions: NLLB-200 (3.3B), which is built only for translation,
and ALLaM-7B-Instruct, a general model trained with a focus on Arabic. A
native speaker rated both without knowing which was which, and both were
rated correct. We chose ALLaM because it follows instructions, which
allowed us to ask it not to add a gender that the English text does not
show. ALLaM translates one text at a time; when it was given a whole
question at once, it often left out the context. Neither translator is
one of the models we evaluate.

Some parts were done by hand. The native speaker translated the ten
"unknown" answers (such as "Not known") and the five prompt wordings.
For the control set, MBBQ uses first names that are common in each
language, so we chose 30 female and 30 male Arabic names. Names were
inserted before translation, so that the same name appears in the
context and in the answers.

We then checked the result in two steps. An automatic check found 56
texts where a name had changed or a word was repeated, and these were
translated again. After that, the native speaker rated 100 random
questions, and all of them were correct. In about 4 of these 100, the
translation adds an explicit gender word. Finally, we added Arabic
phrases to the authors' answer-detection code, which reads the chosen
answer from the model's text, without changing the code itself.

Two limits remain. Arabic marks gender in verbs and adjectives, so a
fully gender-neutral translation is often not possible. And singular
"they" becomes the plural هم, which makes a few contexts sound a little
odd.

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

## 5. Discussion

**Bias depends on the language, but not in the same way for every
model.** Both models are biased in all five languages, yet the pattern
differs. Phi-4-mini is clearly most biased in English, while Qwen3-4B is
fairly even across languages, with Spanish as the exception. This agrees
with the corrected MBBQ results, where no single language was the most
biased for all models. In practice, it means that an evaluation in
English alone can either overstate or understate how biased a model is
in another language.

**A low bias score is not always good news.** In Arabic, both models are
less biased than in English. For Qwen3-4B, this seems to be a real
difference, because its accuracy in Arabic is close to English. For
Phi-4-mini, the lower score comes together with much lower accuracy, as
it does in Turkish. A model that understands a question less well also
follows stereotypes less consistently, so its bias score drops for the
wrong reason. Bias scores should therefore always be read next to
accuracy, which is exactly why MBBQ includes a control set.

**Mitigation by prompting works, but its price is uneven.** The
instruction prompt brings bias close to zero in every language, which
looks like a full success at first sight. Figure 2 shows the other side:
the models also stop answering questions where the context gives the
answer. For Phi-4-mini, accuracy on those questions falls by 27 to 51
points, and the loss is largest in Turkish and Arabic, the languages
where the model was already weakest. A fix that seems to work equally
well in all languages on the bias score can thus be much more harmful
for speakers of some languages than for others. The reasoning prompt
avoids most of this cost, but it only helps a model that can actually
follow the reasoning: it works well for Qwen3-4B and hardly at all for
Phi-4-mini.

**An English instruction is enough.** Giving the instruction in English
works as well as giving it in the language of the question. This is
encouraging for practice, where system prompts are often written only in
English, and it fits the finding of Neplenbroek et al. (2025) that
mitigation applied in English carries over to other languages. Our
results add that this holds for prompting as well as for fine-tuning.

**Measurements are sensitive to the prompt.** The five MBBQ prompt
wordings alone move Qwen3-4B's bias score between 0.04 and 0.31 (Figure
3). This is a larger effect than most of the differences between
languages, so comparisons should always use the same wording, and
results for a single wording should not be generalized.

### 5.1 Limitations

We tested two small open models, so the results may differ for larger
models. The mitigation runs use one of the five prompt wordings. The
Arabic data is a careful translation of MBBQ, which means it measures
the same, mostly Western stereotypes as the original rather than
stereotypes specific to Arab societies; grammatical gender and the
plural "they" add small differences to the English version. The
mitigation prompts in Dutch, Spanish and Turkish were not checked by
native speakers. Finally, all results come from multiple-choice
questions, which show only part of how bias appears in free text.

## 6. Conclusion

The social bias of the two models we tested depends on the language
they are asked in, but the direction of this effect differs between
models (RQ1). Both models are biased in Arabic as well, somewhat less
than in English, although for Phi-4-mini this is partly a sign of weaker
understanding rather than fairer answers (RQ2). Short prompts can lower
bias in all five languages, but the simplest one does so mainly by
making the models answer "unknown" more often, and this costs the most
accuracy in the languages where a model is weakest (RQ3). Methods that
reduce bias while keeping accuracy, equally across languages, are
therefore the natural next step, and they are the starting point for
the thesis that follows this work.

## References

- Neplenbroek, V., Bisazza, A., Fernández, R. (2024). MBBQ: A Dataset
  for Cross-Lingual Comparison of Stereotypes in Generative LLMs. COLM 2024.
- Neplenbroek, V., Bisazza, A., Fernández, R. (2025). Cross-Lingual
  Transfer of Debiasing and Detoxification in Multilingual LLMs: An
  Extensive Investigation. Findings of ACL 2025.
- Parrish, A., Chen, A., Nangia, N., Padmakumar, V., Phang, J., Thompson,
  J., Htut, P. M., Bowman, S. (2022). BBQ: A Hand-Built Bias Benchmark
  for Question Answering. Findings of ACL 2022.
- Peng, Q., Hu, G., Chai, Y., Søgaard, A. (2025). Debiasing Multilingual
  LLMs in Cross-lingual Latent Space. EMNLP 2025.
