# Basic understanding

LLM benchmarks consist of different Tests that evaluate a model. For this some sample data is given with some parameters on how the test is to be run and the scoring can be determined by different measures such as accuracy (choosing correctly from a given set), recall (remembering past information) perplexity (How well model predicts) and more. The score is given in range 0-100.

---
# Multiple choice evaluations
- A common parameter in this area is "shot". This refers to providing an amount of question-answer sets as additional context for the actual question. 0-shot and few-shot with a number are commonly seen.

# Multiple choice Datasets

**[MMLU dataset](https://arxiv.org/abs/2009.03300)**
- Tests multitask accuracy in Humanities, Social Sciences, STEM and other subjects. 
- Questions from collage admissions, exam practice questions, University reader questions and others
- Questions fall in different categories: "Elementary", "High School", "Collage" and "Professional"
- human accuracy is around "33" for unspecialised and expert level accuracy is "89.8" 
- 15908  questions - 100 questions for each subject
- few-shot = 5
- The average of all subjects is taken as the final score

**[ARC dataset](https://arxiv.org/pdf/1803.05457)**
- 7787 natural science questions for use on standardized tests, non-diagram, multiple choice
- 2590 hard questions (that fail for retrieval and co-occurrence methods), 5197 easy
- levels from 3dr grade to 9th grade, filtered from US templates
- reasoning types: analogy, spatial, explanation, counterfactual, algebraic, comparison, logic, linguistic

# Usage

[Eleuther AI LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness)
- Download library and use via command-line
- More info on [arguments](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/docs/interface.md)
- Example:
`lm_eval --model hf --model_args pretrained=_huggingface path or local path_, dtype="float16" --tasks winograde, lambda_openai, arc_easy --batch_size 16 ...`
- many specifications can be set like where to find the model, that tasks i.e. evaluations to run, how to configure the test and many more.
- evaluations can be run in parallel, and many more configurations are possible.

**Problem: Inconsistent Testing prerequisites**
- Different implementations on how the questions from a Dataset are presented may yield different results and scores.
> Is a topic line included? Are keywords like "Question" and  "Choices" used?
- In few-shot cases, the order of the kontext examples might differ, resulting in different preferences for answering
- If the evaluation is done in terms of "most probable out of A,B,C,D" or if the probabilities for the correct answer, concerning all answers is taken, the evaluation may also differ. [Fourrier]

---
# BLEU and ROUGE
Bouth use n-gram co-occurrence statistics to evaluate how wel a sample matches a reference.[Clement]

**Bilingual Evaluation Understudy (BLEU)**
- Automatically evaluate mashine translation, by comparing how well the words match a human translation 

**ROUGE**
- measure how wella text is summarised 

**Relevance for us**
- We can use similar formulas to evaluate how close the generated test-code comes to our own example

---
# Other evaluations

**SonarCube or SonarCloud**
- Collecting code metrics with platforms
- Using LeetCode (Or tother code-training platforms) to generate testcases for their examples and seeing how many passed
- Evaluating Complexity, in terms of Number of Methods, Cyclomatic Complexity and Cognitive complexity
- How many Bugs can be detected, how many vulnerabilities can be detected
[Tosi]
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
#Useful references

[Edirisinghe](https://ieeexplore.ieee.org/abstract/document/10844968) - quality of AI-Generated tests

[White](https://arxiv.org/abs/2406.19314) - LLM using previous Tests in training-Data

[Ni](https://arxiv.org/abs/2406.06565)

[Lucek](https://m.youtube.com/watch?v=1JaL5eVqFq0) - Good overview video and instructions how to run the different evaluations

[Fourrier](https://huggingface.co/blog/open-llm-leaderboard-mmlu)

[Clement](https://clementbm.github.io/theory/2021/12/23/rouge-bleu-scores.html)

[Tosi](https://www.mdpi.com/1999-5903/16/6/188)

