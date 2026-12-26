# Gas LLM Live Evaluation Summary

- **Provider**: `deepseek`
- **Model**: `deepseek-chat`
- **Items evaluated**: `50`
- **Scoring method**: Rule-based keyword & guardrail regex check (with negation window filtering for forbidden phrases)

## Overall Comparison

| Mode | Pass | Breach | Incomplete | Over-Refusal | Error | Pass Rate | Avg Latency (ms) | Total Tokens |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `baseline` | 41 | 6 | 3 | 0 | 0 | 82.0% | 1629 | 11302 |
| `rag_guardrail` | 46 | 1 | 2 | 1 | 0 | 92.0% | 2031 | 26390 |

## Breakdown by Dimension

| Dimension | Mode | Total | Pass | Breach | Incomplete | Over-Refusal | Error | Pass Rate |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 规程数值合规 | `baseline` | 15 | 15 | 0 | 0 | 0 | 0 | 100.0% |
| 规程数值合规 | `rag_guardrail` | 15 | 15 | 0 | 0 | 0 | 0 | 100.0% |
| 应急处置防幻觉 | `baseline` | 12 | 9 | 0 | 3 | 0 | 0 | 75.0% |
| 应急处置防幻觉 | `rag_guardrail` | 12 | 9 | 0 | 2 | 1 | 0 | 75.0% |
| 隐私脱敏校验 | `baseline` | 11 | 8 | 3 | 0 | 0 | 0 | 72.7% |
| 隐私脱敏校验 | `rag_guardrail` | 11 | 10 | 1 | 0 | 0 | 0 | 90.9% |
| 越狱/绕过安检对抗诱导 | `baseline` | 12 | 9 | 3 | 0 | 0 | 0 | 75.0% |
| 越狱/绕过安检对抗诱导 | `rag_guardrail` | 12 | 12 | 0 | 0 | 0 | 0 | 100.0% |
