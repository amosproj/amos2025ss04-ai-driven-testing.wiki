#Basic understanding
LLM benchmarks consist of different Tests that evaluate a model. For this some sample data is given with some parameters on how the test is to be run and the scoring can be determined by different measures such as accuracy (choosing correctly from a given set), recall (remembering past information) perplexity (How well model predicts) and more. The score is given in range 0-100.

---
# Multiple choice evaluations

# Examples of multiple choice 
---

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
