---
title: Homework 4 - Ukrainian School Math with Small LLMs
author: Jiya Lal
course: Artificial Intelligence · UCU
date: 2026-11-27
---

## Introduction

Write your report here using regular **Markdown**. This text is an example — replace it.

## Method

Inline math works with single dollars: $f(x) = \sigma(Wx + b)$. Display math uses double dollars:

$$
\mathcal{L}(\theta) = -\frac{1}{N}\sum_{i=1}^{N} y_i \log \hat{y}_i
$$

## Results

| Експеримент                  | Validation accuracy |
|------------------------------|---------------------|
| Gemma CoT (baseline)         | 90,52%              |
| Gemma CoT + fallback         | 91,18%              |
| Gemma QLoRA + CoT            | 91,50%              |
| Gemma QLoRA + CoT + fallback | **93,14%**          |
| Reasoning distillation       | 81,70%              |
| Synthetic data fine-tuning   | 66,99%              |
| MamayLM CoT (baseline)       | 84,97%              |
| MamayLM Adaptive v1          | 91,50%              |
| MamayLM Adaptive v2          | 92,48%              |

Images go into the `images/` folder:

<!-- ![Training loss](images/loss.png) -->

## Conclusion

> Summarize your findings here.
