# Problems:
**Bias**
- query bias - not comprehensive or appropriately distributed
- grading bias
- generalization bias - overfitting evaluation data 

**Automatic benchmarking** (MMLU, MT-Bench)
- ground-trouth-bencjmarking - not enouth nuance, impartial gradind
- open ended using LLMs as greaders - grading bias and prefferance bias
- contamination and generalisatin

**large-scale user-facing benchmarks** (Chatbot Arena)
- collect vast array of real world user queries
- mitigates generalisation due to crowd wisdom
- less noise, because large samples -> little grading bias
- expensive, slow, irreproducible
- not publicly accessable[Ni]

---
**Useful references:**
[Edirisinghe](https://ieeexplore.ieee.org/abstract/document/10844968) - quality of AI-Generated tests

[White](https://arxiv.org/abs/2406.19314) - LLM using previous Tests in training-Data

[Ni](https://arxiv.org/abs/2406.06565)

[Lucek](https://m.youtube.com/watch?v=1JaL5eVqFq0) - Good overview and instructions how to run the different evaluations
