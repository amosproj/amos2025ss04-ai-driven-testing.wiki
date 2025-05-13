# Basic understanding

LLM benchmarks consist of different Tests that evaluate a model. For this some sample data is given with some parameters on how the test is to be run and the scoring can be determined by different measures such as accuracy (choosing correctly from a given set), recall (remembering past information) perplexity (How well model predicts) and more. The score is given in range 0-100.

---
# Multiple choice evaluations
- A common parameter in this area is "shot". This refers to providing an amount of question-answer sets as additional context for the actual questin.0-shot and few-shot with a number are commonly seen.

# Examples of multiple choice 

**[MMLU](https://m.youtube.com/watch?v=1JaL5eVqFq0)**
- Tests multitask accuracy in Humanities, Social Sciences, STEM and other subjects. 
- Questions from collage admissions, exam practice questions, University reader questions and others
- Questions fall in different categories: "Elementary", "High School", "Collage" and "Professional"
- human accuracy is around "33" for unspecialised and expert level accuracy is "89.8" 
- 15908  questions - 100 questions for each subject
- few-shot = 5
- The average of all subjects is taken as the final score

**[ARC](https://arxiv.org/pdf/1803.05457)**
- 7787 natural science questions for use on standardized tests, non-diagram, multiple choice
- 2590 hard questions (that fail for retrieval and co-occurrence methods), 5197 easy
- levels from 3dr grade to 9th grade, filtered from US templates
- reasoning types: analogy, spatial, explanation, counterfactual, algebraic, comparison, logic, linguistic


---
# Usage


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
