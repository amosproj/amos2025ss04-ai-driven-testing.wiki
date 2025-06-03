# Prerequisites

Before setting up and using the AI-Driven Testing project, please ensure you have the following prerequisites installed and configured:

*   **Python**: Version 3.12.x is required (as specified in `environment.yml` and `Dockerfile`). You can download it from [python.org](https://www.python.org/).
*   **Conda (Optional)**: If you prefer to manage environments with Conda using the `backend/environment.yml` file. Install Miniconda or Anaconda from [conda.io](https://conda.io/).
*   **Pip**: Python's package installer, typically included with Python. Needed if you set up the environment using `venv` and `backend/requirements.txt`.
*   **Git**: For cloning the repository from GitHub.
*   **Docker (Optional but Recommended for some features)**:
    *   Required if you plan to build and run the backend as a Docker container (see `backend/Dockerfile`).
    *   Often used for running a local Ollama instance in a container.
    *   Ensure Docker is installed and the Docker daemon/service is running.
*   **LLM Access & API Keys (Crucial for backend functionality)**:
    *   **OpenAI Models** (e.g., "gpt-3.5-turbo", "gpt-4"): You will need an active OpenAI API key. This should be set as the `OPENAI_API_KEY` environment variable (see Backend Installation and Setup).
    *   **Anthropic Models** (e.g., "claude-3-opus"): You will need an active Anthropic API key. This should be set as the `ANTHROPIC_API_KEY` environment variable.
    *   **Ollama Local Models**: If you plan to use models via a local Ollama instance, ensure Ollama is running and accessible. The application will need its base URL (e.g., `http://localhost:11434`), which should be set as the `OLLAMA_BASE_URL` environment variable.
```    *   Click "Save Page". Now your "Prerequisites" page has content.