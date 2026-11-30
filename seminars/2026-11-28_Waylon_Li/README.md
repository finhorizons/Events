# Summoning the Oracle to Slay It: Mitigating Look-Ahead Bias in Financial Backtesting with Large Language Models

**FinHorizons Seminar 05**

- **Speaker:** Waylon Li, The University of Edinburgh
- **Date:** Saturday 28 November 2026, 15:00 GMT, online on Zoom
- **Recording:** [YouTube](https://www.youtube.com/watch?v=NkOaqvw1GcY)

## Abstract

Backtesting large language models (LLMs) on historical financial data is unreliable when their pre-training data include the evaluated events. An LLM trained in 2024 may already encode how stocks moved during 2018-2020. We name this failure parametric look-ahead bias and propose FinCAD, an inference-time adaptation of Context-Aware Decoding that attenuates contributions from memorised historical outcomes without retraining. FinCAD pairs an adversarial bias-discovery pipeline that learns a model-specific memory-activating prior prompt with an entity- and date-adaptive rule that scales the CAD strength using a per-(entity, date) confidence signal.

## About the speaker

Waylon Li is a final-year PhD candidate at The University of Edinburgh and currently an Intern of Technical Staff at Cohere. Waylon's research has two closely connected strands. The first develops post-training and adaptation methods for reliable LLM agents. The second strand applies these methods to FinAI, where reliability, distribution shift and long-horizon evaluation are central.

## Paper and code

- Paper: [Summoning the Oracle to Slay It: Mitigating Look-Ahead Bias in Financial Backtesting with Large Language Models](https://arxiv.org/abs/2605.24564) (Waylon Li, Mengyu Wang, Tiejun Ma)
- Code: [github.com/waylonli/FinCAD](https://github.com/waylonli/FinCAD)
- Project page: [waylonli.github.io/FinCAD](https://waylonli.github.io/FinCAD/)

## Recording chapters

| Time | Section |
|---|---|
| 0:00 | Introduction |
| 0:30 | LLM trading agents are evaluated by backtesting |
| 1:54 | Three well-known biases in financial backtesting |
| 3:19 | Earlier work: FINSABER |
| 5:15 | Parametric look-ahead bias |
| 6:59 | Existing options and their limitations |
| 9:14 | Background: Context-Aware Decoding (CAD) |
| 10:39 | FinCAD: elicit the memorised prior, then subtract it |
| 12:16 | Overview of the FinCAD pipeline |
| 14:36 | Step 1: adversarial bias discovery |
| 16:39 | Step 2: why a fixed α is not sufficient |
| 18:47 | Step 2: entity- and date-adaptive strength |
| 22:29 | Step 3: contrastive decoding |
| 24:16 | Experiments: three research questions |
| 26:00 | Result 1: general reasoning is preserved |
| 26:59 | Result 2: corrections concentrate on the in-sample period |
| 30:22 | Result 3: in-sample and post-cutoff rankings align |
| 35:24 | Limitations |
| 37:47 | Takeaways |

---

FinHorizons Foundation is an open research community advancing responsible AI in finance. Upcoming seminars and registration: [finhorizons.org](https://finhorizons.org)
