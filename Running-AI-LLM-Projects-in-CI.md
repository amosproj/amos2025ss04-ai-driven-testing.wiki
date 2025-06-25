## 🎯 Goal
Evaluate the feasibility of running AI-based projects (especially LLMs) in Continuous Integration (CI) pipelines.
---

## ✅ Summary

- Running AI models, especially LLMs, inside CI pipelines **is feasible and increasingly common**.
- Projects like [Ollama](https://ollama.com) and `transformers` support containerized execution, making them well-suited for CI integration.
- Self-hosted runners with GPU support allow for local inference workloads within CI jobs.
- A **strong and reusable approach** is to **Dockerize tge AI project**, so it can be run across different GitHub Actions pipelines as a prebuilt image. However, we do need appropriate modules for the interaction with the CI-Pipeline

---

## 💡 Key Findings

### 🔧 How CI Runners Work with AI

- **GitHub Actions** supports both cloud-hosted and **self-hosted runners**.
- Self-hosted runners can be provisioned on local machines, servers, or even containers with access to GPUs (e.g., via `nvidia-docker`).
- These runners can execute AI-related workflows such as:
  - Model inference and evaluation
  - Prompt testing
  - Auto-generated tests
  - Code summarization and documentation

---

### 🔄 Projects Using AI in CI

- **Ollama in CI**: Examples exist where Ollama is run in GitHub Actions via Docker, using a local LLM to run inference tasks.
- **ExecutionAgent**: A prototype project where an LLM autonomously sets up and runs tests in a CI-like loop.
- **awesome-local-llms**: A GitHub repo listing local-first LLMs, many of which are CI-compatible using Docker.

---

### 📦 Recommended Approach: Dockerize the AI Project

**Dockerizing the app** makes it:

| Benefit | Description |
|---------|-------------|
| Portable | Can be used in GitHub Actions (or other CI-Tools), locally, in other repos or CI pipelines |
| Consistent | Same behavior across environments |
| Reusable | Prebuilt image can be shared across projects |
| Scalable | Works with self-hosted GPU runners |

📚 Sources

[Ollama Docs – Running Ollama in CI](https://github.com/ai-action/ollama-action)

[GitHub Actions Documentation](https://docs.github.com/en/actions)

[awesome-local-llms (GitHub)](https://github.com/Mooler0410/LLMs-Local-LLMs)

[ExecutionAgent by Jxmecy](https://github.com/Jxmecy/execution_agent)

[Using Docker with GitHub Actions](https://docs.github.com/en/actions/publishing-packages/publishing-docker-images)

[Self-hosted GitHub Runners](https://docs.github.com/en/actions/hosting-your-own-runners/about-self-hosted-runners)
