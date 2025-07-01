## Comparison of LLM Sizes and Performance

This page documents the performance, resource usage, and test results of various large language models (LLMs) of different sizes, ranging from 1B to 14B parameters.

### Evaluated Models

| Metric/Characteristic | 1B Models | 3B Models | 7B Models | 14B Models |
| --- | --- | --- | --- | --- |
| **Model** | `tinyllama:1.1b` | `qwen2.5-coder:3b-instruct-q8_0` | `mistral_7b-instruct-v0.3-q3_K_M` | `phi4-reasoning` |
| **Generation time** | 35.85 s | 96.0 s | 207.65 s | 3129.37 s |
| **CCC (Calculated output test score)** | 67 | 102 | 32 | 0 |
| **MCC (Calculated output test score)** | 5 | 9 | 4 | 0 |
| **Max memory (RAM) used by Docker container** | 0.98 GB | 3.90 GB | 4.9 GB | 13.20 GB |
| **Total downloaded memory (LLM image)** | 638 MB | 3.29 GB | 3.52 GB | 11.1 GB |
| **GitHub Actions run** | [Link](https://github.com/amosproj/amos2025ss04-ai-driven-testing/actions/runs/15956092053/job/45002585807) | [Link](https://github.com/amosproj/amos2025ss04-ai-driven-testing/actions/runs/15956285160) | [Link](https://github.com/amosproj/amos2025ss04-ai-driven-testing/actions/runs/15956420200/job/45003315496) | [Link](https://github.com/amosproj/amos2025ss04-ai-driven-testing/actions/runs/15956847330/job/45004258417) |

### Summary

- **Smaller models (1B–3B)** are significantly faster and more efficient in memory consumption, while still achieving usable output quality (CCC/MCC).
- **Larger models (7B–14B)** require much more memory and time, but did not show better test performance in this case.
- **Phi-4 (14B)** had the highest resource demand but failed the test case evaluations, resulting in a CCC and MCC of 0. The application was unable to extract the source code.

### Environment

All tests were executed on GitHub Actions CI runners to ensure:
- A controlled, reproducible environment.
- Consistent hardware and memory limitations across model runs.
