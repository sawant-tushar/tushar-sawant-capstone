# Lab 4 — Model comparison: gpt-4o-mini vs gpt-4o

**Cohort member:** Tushar Sawant
**Date:** 09/12/2026

## Numbers (filled in by `scripts/compare_models.py`)

```
Model            n    Total $     Avg $/q     Time
---------------------------------------------------
gpt-4o-mini     21    0.001572   0.000075     63.83s
gpt-4o          21    0.032045   0.001526     54.46s
```

> gpt-4o cost 20.4× more than gpt-4o-mini on the same questions.

## Two-paragraph eyeball reflection

### Paragraph 1 — where the gap mattered

After comparing the responses from gpt-4o-mini and gpt-4o, I observed that both models performed quite well on straightforward technical questions, such as HTTP status codes, SQL SELECT vs INSERT, API rate limiting, and Python virtual environments. The answers from gpt-4o felt marginally better in terms of explanation, structure, and technical clarity, particularly for questions involving asyncio.gather versus sequential await loops, exponential backoff, dependency injection, and Pydantic BaseModel versus dataclasses. For questions related to LLM hallucinations and confident but incorrect answers, gpt-4o appeared to provide more structured explanations and better reasoning. However, the difference was not significant for most fundamental programming and conceptual questions. Overall, gpt-4o-mini delivered sufficiently good answers for simpler questions, while gpt-4o offered additional value for questions requiring deeper technical understanding.

### Paragraph 2 — your rough rule for when to reach for the bigger model

Based on this comparison, I would use gpt-4o-mini as the default model for straightforward questions, basic technical explanations, definitions, and simple RAG queries. I would switch to gpt-4o when a question involves complex reasoning, multi-step problem-solving, architectural decisions, debugging, or security-sensitive technical explanations where answer quality is particularly important. Using the more capable model for every request would increase operational costs without necessarily providing a meaningful improvement in response quality. At Design Review #1, I would justify a tiered model-selection strategy that balances response quality, latency, and cost by selecting the model based on query complexity rather than using the most expensive model for every request.

## Confidence calibration (optional)

The lab pipeline asks the model to return a `confidence` value in `[0, 1]`.
Skim the persisted rows in SQLite:

```bash
sqlite3 data/answers.db \
  "SELECT model, AVG(confidence), AVG(cost_usd) FROM answers GROUP BY model;"
```
1. Confidence calibration results
The two models reported different confidence levels, suggesting that they may assess their certainty differently; however, confidence scores should be evaluated against actual answer quality rather than treated as a direct measure of correctness.

Metric                    gpt-4o      gpt-4o-mini
-------------------------------------------------
Average confidence         0.933            0.907  
Average cost (USD)     $0.001526        $0.000075   

The gpt-4o model reported a slightly higher average confidence of 0.933 compared to 0.907 for gpt-4o-mini. However, this marginal improvement in confidence comes at a significantly higher cost, with gpt-4o costing approximately 20 times more per response. This suggests that higher model confidence alone does not justify the additional cost, and actual answer accuracy and quality should also be considered when selecting a model.

