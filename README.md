# Language-Specific Bias in Generative LLMs

Practical work project (the basis for a later master's thesis):
evaluating and mitigating language-specific social bias in generative
large language models (LLMs).

## Research Idea

LLMs are used in many languages, but bias evaluation and mitigation are
mostly done in English. This project studies whether a model's social
bias changes with the prompting language, and which simple mitigation
methods reduce bias consistently across languages.

## Planned Work

1. Reproduce the MBBQ benchmark (Neplenbroek et al., 2024) as a baseline.
2. Extend the benchmark to additional languages, such as Arabic.
3. Compare simple, practical bias-mitigation methods across languages.

## Project Structure

| Folder | Content |
|---|---|
| `data/` | Datasets |
| `src/` | Source code |
| `experiments/` | Experiment scripts and notebooks |
| `results/` | Tables and figures |
| `docs/report/` | Practical work report, written step by step |

## Status

Work in progress. Started November 2026.

## Acknowledgements

This work builds on the public MBBQ dataset and code:
https://github.com/Veranep/MBBQ
