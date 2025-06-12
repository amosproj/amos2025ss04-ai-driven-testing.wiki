# User and Developer Guide

Welcome to the User and Developer Guide for the AMOS SS 2025 AI-Driven Testing project! This guide provides information on how to use the application and how to contribute to its development.

## Table of Contents
1.  [For Users](#for-users)
    *   [1.1 What is this Project?](#11-what-is-this-project)
    *   [1.2 Getting Started as a User](#12-getting-started-as-a-user)
    *   [1.3 Using the Web Interface](#13-using-the-web-interface)
    *   [1.4 Using the Backend API Directly](#14-using-the-backend-api-directly)
2.  [For Developers](#for-developers)
    *   [2.1 Getting Started as a Developer](#21-getting-started-as-a-developer)
    *   [2.2 Understanding the Project Structure](#22-understanding-the-project-structure)
    *   [2.3 Development Workflows](#23-development-workflows)
    *   [2.4 Code Quality & Testing](#24-code-quality--testing)
    *   [2.5 Contributing](#25-contributing)
    *   [2.6 Key Technologies & Tools Summary](#26-key-technologies--tools-summary)
3.  [Troubleshooting](#troubleshooting)
4.  [Further Information](#further-information)

---

## 1. For Users

This section is for anyone who wants to use the AI-Driven Testing application to generate test code.

### 1.1 What is this Project?
This project aims to leverage Large Language Models (LLMs) to automatically generate test code for existing software. You can provide a piece of code, and the system will attempt to create relevant unit tests for it using an AI model of your choice (from a list of supported models). It aims to simplify the process of creating initial test suites or extending existing ones by leveraging the code understanding and generation capabilities of various Large Language Models.

The primary way to interact with the system is through a web interface, which communicates with a backend service that manages the LLMs.

### 1.2 Getting Started as a User

To run and use the application, you'll primarily need Docker and a web browser. The recommended way to get started is by using Docker Compose, which handles the setup of both the frontend and backend services.

#### Prerequisites for Users
*   **Git:** You'll need Git to download (clone) the project files from GitHub.
    *   [Install Git](https://git-scm.com/downloads) (if you don't have it already).
*   **Docker:** **This is essential for running the application.** Our system uses Docker to manage the AI models (via Ollama) and to run both the frontend and backend services in a consistent environment.
    *   [Install Docker Desktop](https://docs.docker.com/get-started/get-docker/) (for Windows or macOS) or Docker Engine (for Linux) and ensure it is running.
*   **Web Browser:** A modern web browser (like Chrome, Firefox, Edge, Safari) to access the web interface.

#### Running the Application Locally with Docker Compose
This is the easiest and recommended method for users to run the full application:

1.  **Clone the Repository:**
    Open your terminal or command prompt and run:
    ```bash
    git clone https://github.com/amosproj/amos2025ss04-ai-driven-testing.git
    cd amos2025ss04-ai-driven-testing
    ```

2.  **Start the Application:**
    From the **root directory** of the cloned project (where `docker-compose.yml` is located), run:
    ```bash
    docker-compose up -d
    ```
    *   This command will build the necessary Docker images (if they don't exist locally) and then start the frontend and backend services in detached mode (`-d`).
    *   The first time you run this, it might take a while to download base Docker images and build the application images. Subsequent starts will be much faster.
    *   Wait for the services to initialize. The backend needs to download and prepare AI models, which can also take some time on the very first run.

3.  **Accessing the Web Interface:**
    Once the containers are up and running (give them a few minutes, especially on the first start), open your web browser and navigate to:
    [http://localhost:3000](http://localhost:3000)

    The backend API (which the frontend talks to) will be available at `http://localhost:8000`. You can explore its interactive documentation (Swagger UI) at [http://localhost:8000/docs](http://localhost:8000/docs).

4.  **Stopping the Application:**
    To stop both the frontend and backend services, run the following command from the project root directory:
    ```bash
    docker-compose down
    ```
    This will stop and remove the containers.

### 1.3 Using the Web Interface
*(This section provides a general guide. For detailed UI screenshots and specific operational steps, please refer to the dedicated [[How to start the Webinterface for dummies:]] Wiki page if available, or explore the UI once running.)*

1.  **Overview:** The web interface (accessible at [http://localhost:3000](http://localhost:3000) when run locally) allows you to interact with the AI to generate tests.
2.  **Providing Code:** Paste the Python code (or other supported language code, if applicable) for which you want to generate tests into the designated input area.
3.  **Writing a Prompt:** Instruct the AI on what you want it to do. For example:
    *   "Write unit tests for the following Python function."
    *   "Generate test cases covering edge conditions for this class."
    *(See `backend/prompt.txt` for a good example prompt used in this project for Python unit test generation).*
4.  **Selecting a Model (if available):** The UI might allow you to choose from a list of available AI models. Each model may have different strengths. The list of available models is defined on the Wiki (see [[Language Models Considered]]).
5.  **Customizing Modules (Advanced Feature - if UI supports it):**
    The system supports pre-processing and post-processing modules that can refine prompts or LLM responses. If the UI provides controls, you may be able to:
    *   View available modules.
    *   Set the execution order for these modules.
    *   Enable or disable specific modules for your request.
    *(Refer to the [[Customizing Module Execution Order and Activation]] section in this guide or relevant UI documentation for details on this advanced feature).*
6.  **Submitting:** Send your code, prompt, and any module configurations to the backend.
7.  **Receiving Output:** The AI will process your request, and the generated test code (usually in Markdown format, including a Python code block) will be displayed.
8.  **Review and Use:**
    *   Carefully review the generated test code. AI-generated tests may not always be perfect or cover all scenarios.
    *   You can copy the Python code block from the Markdown output and integrate it into your project's test suite (e.g., save it as a `.py` file). The generated tests primarily use Python's `unittest` framework, as seen in the example outputs (e.g., `backend/output-*.md` files).

### 1.4 Using the Backend API Directly (For Advanced Users / Integration)
If you are an advanced user or wish to integrate the test generation capabilities into other tools or scripts, you can interact with the backend API directly.

*   The backend API is built with FastAPI and provides interactive documentation (Swagger UI) which is typically accessible at `http://localhost:8000/docs` when the backend service is running (e.g., via `docker-compose up`).
*   Key API endpoints include:
    *   `GET /models`: Lists the LLMs configured in `backend/allowed_models.json` and their running status.
    *   `POST /prompt`: Sends a prompt (including source code, model selection, and module configurations) to a specified LLM for processing.
    *   `POST /shutdown`: Stops and removes a running LLM container.
    *   `(Potentially) GET /modules/available`: Lists all discoverable pre/post-processing modules.
*   For detailed information on API request/response structures, refer to the Pydantic models defined in `backend/schemas.py`. The `backend/README.md` may also contain further API usage examples.

---

## 2. For Developers

This section provides guidance for developers who want to contribute to the project, understand its internals, or set up a development environment.

### 2.1 Getting Started as a Developer

#### Prerequisites
*   **Git:** For version control.
*   **Docker:** Essential for running and managing Ollama containers and for the Dockerized application setup. [Install Docker](https://docs.docker.com/get-started/get-docker/).
*   **Conda:** For managing Python environments for the backend. [Install Anaconda/Miniconda](https://www.anaconda.com/download).
*   **Node.js:** For frontend development (includes npm). [Install Node.js](https://nodejs.org/).
*   **Python:** Version specified in `backend/environment.yml` (e.g., 3.13.2).

#### Cloning the Repository
```bash
git clone https://github.com/amosproj/amos2025ss04-ai-driven-testing.git
cd amos2025ss04-ai-driven-testing
```

#### Project Setup (Automated)
The easiest way to set up your development environment is to use the provided `setup.sh` script (run from the project root). Before running, ensure the script is executable:
```bash
chmod +x setup.sh
./setup.sh
```
This script will:
1.  Create or update the Conda environment for the backend (named `backend`, as defined in `backend/environment.yml`).
2.  Install Node.js dependencies for the frontend (by running `npm install` in the `frontend/` directory).

After running `setup.sh`, remember to activate the Conda environment for backend work:
```bash
conda activate backend
```

#### Pre-commit Hooks
This step is crucial for maintaining code consistency across contributions. This project uses pre-commit hooks to maintain code quality (formatting with Black, linting with Flake8, and running Pytests). It's highly recommended to install and use them:
1.  Ensure pre-commit is installed: `pip install pre-commit` (preferably in your global Python or a shared tools environment).
2.  Install the hooks (run from the project root): `pre-commit install`

Now, the hooks will run automatically before each commit.

### 2.2 Understanding the Project Structure
*(For a detailed visual and component interaction overview, please see the [[Architecture]] Wiki page.)*

The project is a monorepo containing several key parts:

*   **Root Directory:** Contains overall project configurations (e.g., `.gitignore`, `.dockerignore`), service orchestration (`docker-compose.yml`), developer setup (`setup.sh`), code quality tools configurations (`pyproject.toml`, `.flake8`, `.pre-commit-config.yaml`), main test runner configuration (`pytest.ini`), and the main `README.md`.
*   **`frontend/`:** The React/TypeScript frontend application. Uses React, TypeScript, Material-UI, and Emotion. It has its own `Dockerfile` for building a production image that serves static assets. Key files: `package.json` (dependencies, scripts), `src/` (React components), `public/` (static assets like `index.html`).
*   **`backend/`:** The Python/FastAPI backend service that manages LLMs via Ollama. Key class `LLMManager` in `llm_manager.py` handles Dockerized Ollama instances. Uses `ollama-models/` (mounted as a volume, ignored by Git) for persistent Ollama model storage.
    *   `Dockerfile`: For building the backend API image.
    *   `api.py`: FastAPI application definition and API endpoints.
    *   `schemas.py`: Pydantic data models for API requests/responses.
    *   `environment.yml`: Conda environment definition.
    *   `allowed_models.json`: Configuration for supported LLMs.
    *   `module_manager.py`: Enables a plugin system for pre/post-processing prompts and responses via modules in a `backend/modules/` subdirectory.
    *   `cli.py`, `execution.py`, `main.py`: For CLI interaction and orchestrating the LLM pipeline.
*   **`ai-driven-testing/`:** This directory contains the primary Python application (built with Flask, NumPy, Pandas) that this project aims to generate tests for using the AI/LLM backend.
*   **`ExampleTests/`:** This directory is specifically for the research and development aspect of **generating unit tests using various LLMs for a predefined set of Python programs.**
    *   `pythonTestPrograms/`: Contains `correct_python_programs/` (targets for test generation), `faulty_python_programs/`, and `python_testcases/` (which includes reference `unittest` scripts using `load_testdata.py` from JSON test cases).
    *   `Scripts/`: Python scripts to automate these test generation experiments (e.g., `run_test_creation_for_all_models.py`).
    *   `generatedTests/`: Stores the output (generated tests) from various LLMs.
    *   `llm_list.txt`, `README_tests`: Configuration and methodology for these experiments.
*   **`python-test-cases/` (Root level):** Contains simple, standalone Python scripts (`test_case_one.py` to `test_case_five.py`) likely used for basic demonstrations or initial testing of AI capabilities.

### 2.3 Development Workflows

#### Running the Full Stack (Frontend + Backend)
The recommended way for integrated development is using Docker Compose:
```bash
docker-compose up
```
(Remove `-d` to see logs from both frontend and backend services).
*   Frontend will be at `http://localhost:3000`.
*   Backend API will be at `http://localhost:8000` (Swagger docs at `http://localhost:8000/docs`).
Changes to frontend or backend code might require rebuilding the respective image (`docker-compose build <service_name>`) or restarting the service, depending on how live-reloading is configured within the containers (Uvicorn's `--reload` for backend and React's Fast Refresh for frontend are typically used).

#### Backend Development
1.  Activate the Conda environment: `conda activate backend`.
2.  Navigate to the `backend/` directory.
3.  Run the FastAPI server directly using Uvicorn:
    ```bash
    uvicorn api:app --reload --port 8000
    ```
    This provides hot-reloading for backend code changes.
4.  When running `uvicorn api:app --reload` directly, ensure your local Docker daemon is running, as `LLMManager` will attempt to control Ollama Docker containers. You might need to manually pull Ollama models if not using the full Docker Compose setup which automates this via `LLMManager` calls triggered by API usage.

#### Frontend Development
1.  Navigate to the `frontend/` directory.
2.  Install dependencies if you haven't already: `npm install`.
3.  Start the React development server:
    ```bash
    npm start
    ```
    This usually opens the application in your browser at `http://localhost:3000` and provides hot-reloading for frontend code changes.
4.  Ensure the backend API is running (either via Docker Compose or directly on port 8000) for the frontend to function fully. The frontend development server will typically proxy API requests to the backend.

### 2.4 Code Quality & Testing

*   **Formatting:** Use `black` for Python code formatting. It's integrated into pre-commit hooks. Configuration is in `pyproject.toml`.
    To run manually:
    ```bash
    black .
    ```
*   **Linting:** Use `flake8` for Python linting. Also integrated into pre-commit. Configuration is in `.flake8`.
    To run manually:
    ```bash
    flake8 .
    ```
*   **Running Tests:**
    *   **For the `ai-driven-testing/` application:** Pytest is used. Configuration is in `pytest.ini`.
        ```bash
        pytest
        ```
        (Run from the root directory, or as configured in `pytest.ini` to target `ai-driven-testing/tests`).
    *   **For `ExampleTests/` and `python-test-cases/`:**
        *   The test generation scripts in `ExampleTests/Scripts/` are run directly, like `python ExampleTests/Scripts/main.py [args...]`.
        *   The reference tests for the algorithms in `ExampleTests/pythonTestPrograms/python_testcases/` (e.g., `test_bitcount.py`) are `unittest`-based and can be run as `python ExampleTests/pythonTestPrograms/python_testcases/test_bitcount.py`.
        *   Standalone examples in `python-test-cases/` are run directly, e.g., `python python-test-cases/test_case_one.py`.
    *   Pre-commit hooks will also attempt to run `pytest -q` on every commit (targeting tests defined in `pytest.ini`).

### 2.5 Contributing
*   Follow the established code style (enforced by Black and Flake8).
*   Ensure all tests pass before committing/pushing (pre-commit hooks help with this).
*   For new features or bug fixes, consider creating an issue first to discuss the changes.
*   Submit changes via Pull Requests.
*   Refer to specific contribution guidelines if they exist on other Wiki pages (e.g., "How to be an AMOS Release Manager").

### 2.6 Key Technologies & Tools Summary
*   **Backend:** Python, FastAPI, Uvicorn, Conda, Docker, Ollama, `docker-py` (Python Docker SDK), Pydantic, (potentially LangChain for advanced LLM workflows).
*   **Frontend:** React, TypeScript, Node.js/npm, Material-UI, Emotion.
*   **LLMs:** Various open-source models managed via Ollama (e.g., Mistral, Gemma, DeepSeek, Qwen, Phi4 - see `backend/allowed_models.json`).
*   **Testing Frameworks:** `unittest` (for LLM-generated tests and reference tests in `ExampleTests`), `pytest` (for the `ai-driven-testing/` application).
*   **Code Quality:** Black (formatter), Flake8 (linter), Pre-commit (git hooks).
*   **Version Control:** Git.
*   **Orchestration:** Docker Compose.

---

## 3. Troubleshooting

*   **`docker-compose up` fails:**
    *   Ensure Docker Desktop (or Docker Engine) is running.
    *   Check for port conflicts (e.g., if port 3000 or 8000 is already in use on your host).
    *   Look at the error messages from Docker Compose for specific issues (e.g., Dockerfile errors, network problems).
*   **Backend API (`localhost:8000`) not reachable:**
    *   Check the logs of the `backend` service: `docker-compose logs backend`.
    *   Ensure the Conda environment inside the backend container was set up correctly.
    *   Verify Ollama containers (if managed by `LLMManager`) are starting correctly. Check `LLMManager` output if running the backend directly.
*   **Frontend (`localhost:3000`) shows errors or doesn't connect to backend:**
    *   Check browser developer console for errors.
    *   Check logs of the `frontend` service: `docker-compose logs frontend`.
    *   Ensure the backend API is running and accessible from the frontend container (Docker Compose network `backend` should handle this via service name `http://backend:8000`).
*   **Conda environment issues:**
    *   Ensure `backend/environment.yml` is correctly formatted.
    *   Try removing and recreating the environment: `conda env remove -n backend` then re-run `setup.sh` or `conda env create -f backend/environment.yml`.
*   **LLM Issues:**
    *   If `LLMManager` has trouble pulling models or starting Ollama:
        *   Check your internet connection.
        *   Ensure you have enough disk space for Ollama models.
        *   Check Docker daemon logs and `LLMManager` output for errors.
        *   Consult Ollama's own documentation for issues with specific models. Try pulling the model manually via the Ollama CLI first (`ollama pull <model_id>`) to isolate issues.

---

## 4. Further Information

For more detailed information on specific components or aspects of the project, please refer to the following Wiki pages and project README files:

*   **Project Overview & Goals:** [[Home]] (Wiki Main Page), Main Project `README.md`
*   **System Architecture:** [[Architecture]], `docker-compose.yml` (for service orchestration)
*   **Backend Details:** `backend/README.md`, [[Possible Ways to run Ollama]]
    *   API Endpoints: `http://localhost:8000/docs` (when backend is running)
*   **Frontend Details:** [[How to start the Webinterface for dummies:]]
*   **AI Test Generation Experiments:** `ExampleTests/README_tests`
*   **LLM Information:** Language Models Considered, [[LLMs incompatibility with our project]], [[LLM Research]]
*   **Continuous Integration:** [[CLI Pipeline]]
*   **Code Quality & Conventions:** `pyproject.toml` (Black), `.flake8` (Flake8), `.pre-commit-config.yaml`