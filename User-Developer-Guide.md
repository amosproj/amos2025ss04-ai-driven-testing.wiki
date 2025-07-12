# User and Developer Guide

Welcome to the User and Developer Guide for the AMOS SS 2025 AI-Driven Testing project! This guide provides information on how to use the application and how to contribute to its development.

## Table of Contents
- [User and Developer Guide](#user-and-developer-guide)
  - [Table of Contents](#table-of-contents)
  - [1. For Users](#1-for-users)
    - [1.1 What is this Project?](#11-what-is-this-project)
    - [1.2 Getting Started as a User](#12-getting-started-as-a-user)
      - [Common Prerequisites for All Users](#common-prerequisites-for-all-users)
      - [Option 1: Running the Full Application with Docker Compose (Recommended)](#option-1-running-the-full-application-with-docker-compose-recommended)
      - [Option 2: Running Backend with Conda and Frontend Separately (Advanced User / Specific Cases)](#option-2-running-backend-with-conda-and-frontend-separately-advanced-user--specific-cases)
    - [1.3 Using the Web Interface](#13-using-the-web-interface)
    - [1.4 Using the Backend API Directly (For Advanced Users / Integration)](#14-using-the-backend-api-directly-for-advanced-users--integration)
  - [2. For Developers](#2-for-developers)
    - [2.1 Getting Started as a Developer](#21-getting-started-as-a-developer)
      - [Prerequisites](#prerequisites)
      - [Cloning the Repository](#cloning-the-repository)
      - [Project Setup (Automated)](#project-setup-automated)
      - [Pre-commit Hooks](#pre-commit-hooks)
    - [2.2 Understanding the Project Structure](#22-understanding-the-project-structure)
    - [2.3 Development Workflows](#23-development-workflows)
      - [Running the Full Stack (Frontend + Backend)](#running-the-full-stack-frontend--backend)
      - [Backend Development](#backend-development)
      - [Frontend Development](#frontend-development)
    - [2.4 Code Quality \& Testing](#24-code-quality--testing)
    - [2.5 Contributing](#25-contributing)
    - [2.6 Key Technologies \& Tools Summary](#26-key-technologies--tools-summary)
    - [2.7 How to review code](#27-how-to-review-code)
  - [Actual checklist:](#actual-checklist)
  - [3. Troubleshooting](#3-troubleshooting)
  - [4. Further Information](#4-further-information)

---

## 1. For Users

This section is for anyone who wants to use the AI-Driven Testing application to generate test code.

### 1.1 What is this Project?
This project aims to leverage Large Language Models (LLMs) to automatically generate test code for existing software. You can provide a piece of code, and the system will attempt to create relevant unit tests for it using an AI model of your choice (from a list of supported models). It aims to simplify the process of creating initial test suites or extending existing ones by leveraging the code understanding and generation capabilities of various Large Language Models.

The primary way to interact with the system is through a web interface, which communicates with a backend service that manages the LLMs.

### 1.2 Getting Started as a User

There are a couple of ways to get the application running locally. The recommended method for most users is using Docker Compose as it simplifies the setup of all components. An alternative method involves setting up the backend with Conda and running it directly, which might be preferred by users with more technical experience or specific needs.

#### Common Prerequisites for All Users
*   **Git:** You'll need Git to download (clone) the project files from GitHub.
    *   [Install Git](https://git-scm.com/downloads) (if you don't have it already).
*   **Docker:** **Docker is essential for this project** as it's used to run the AI models (via Ollama). Please ensure Docker is installed and running on your machine.
    *   [Install Docker Desktop](https://docs.docker.com/get-started/get-docker/) (for Windows or macOS) or Docker Engine (for Linux).
*   **Web Browser:** A modern web browser (like Chrome, Firefox, Edge, Safari) to access the web interface.

---

#### Option 1: Running the Full Application with Docker Compose (Recommended)

This is the easiest way to run the complete application (frontend and backend).

1.  **Clone the Repository (if not already done):**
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
    *   This command builds the Docker images for frontend and backend (if needed) and starts them.
    *   The first run might take time to download images and build. Subsequent starts are faster.
    *   Wait a few minutes for services to initialize, especially the backend which might download AI models on its first run.

3.  **Accessing the Web Interface:**
    Open your web browser and navigate to: [http://localhost:3000](http://localhost:3000)
    The backend API will be at `http://localhost:8000` (Swagger docs: [http://localhost:8000/docs](http://localhost:8000/docs)).

4.  **Stopping the Application:**
    From the project root directory, run:
    ```bash
    docker-compose down
    ```

---

#### Option 2: Running Backend with Conda and Frontend Separately (Advanced User / Specific Cases)

This option allows you to run the backend Python application directly using a Conda environment, while still relying on Docker for Ollama. You would typically run the frontend development server separately. This is more involved and generally recommended if you have a reason not to use Docker Compose for the backend service itself.

1.  **Prerequisites for this option (in addition to common prerequisites):**
    *   **Conda:** For managing the backend's Python environment.
        *   [Install Anaconda/Miniconda](https://www.anaconda.com/download).
    *   **Node.js & npm:** For running the frontend development server.
        *   [Install Node.js](https://nodejs.org/).

2.  **Clone the Repository (if not already done):**
    ```bash
    git clone https://github.com/amosproj/amos2025ss04-ai-driven-testing.git
    cd amos2025ss04-ai-driven-testing
    ```

3.  **Set up and Run the Backend:**
    *   **Create/Update Conda Environment:**
        ```bash
        # From the project root directory
        conda env create -f backend/environment.yml
        # If the environment 'backend' already exists and you want to update it:
        # conda env update --name backend --file backend/environment.yml --prune
        ```
    *   **Activate Conda Environment:**
        ```bash
        conda activate backend
        ```
    *   **Run the Backend API Server:**
        (Ensure your Docker daemon is running for Ollama management by `LLMManager`)
        ```bash
        # From the project root directory, while the (backend) Conda environment is active:
        cd backend
        uvicorn api:app --reload --port 8000
        ```
        The backend API will now be running on `http://localhost:8000`.

4.  **Set up and Run the Frontend:**
    *   Open a **new terminal window/tab**.
    *   Navigate to the frontend directory:
        ```bash
        # From the project root directory
        cd frontend
        ```
    *   **Install Frontend Dependencies:**
        ```bash
        npm install
        ```
    *   **Start Frontend Development Server:**
        ```bash
        npm start
        ```
        This will usually open the web interface in your browser at `http://localhost:3000`. The frontend development server is typically configured to proxy API requests to `http://localhost:8000` (where your backend is running).

5.  **Stopping the Services (Manual):**
    *   To stop the backend Uvicorn server, go to its terminal and press `Ctrl+C`.
    *   To stop the frontend development server, go to its terminal and press `Ctrl+C`.
    *   Remember that any Ollama Docker containers started by the `LLMManager` might still be running if not explicitly shut down (e.g., via API calls to `/shutdown` or if the backend script handles cleanup on exit). The `docker-compose down` command (from Option 1) is more comprehensive for stopping everything defined in the `docker-compose.yml`.

---

### 1.3 Using the Web Interface
*(This section provides a general guide. For detailed UI screenshots and specific operational steps, please refer to the dedicated [[How to start the Webinterface for dummies:]] Wiki page if available, or explore the UI once running.)*

1.  **Overview:** The web interface (accessible at [http://localhost:3000](http://localhost:3000) when run locally using either Option 1 or Option 2 above) allows you to interact with the AI to generate tests.
    *(...rest of section 1.3 as before...)*

### 1.4 Using the Backend API Directly (For Advanced Users / Integration)
If the backend is running (either via Docker Compose or directly with Conda/Uvicorn), you can interact with its API.
*   The backend API, built with FastAPI, automatically generates interactive documentation (Swagger UI), typically accessible at `http://localhost:8000/docs`.
    *(...rest of section 1.4 as before...)*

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
    *   **`extracted/`:** responce from LLM and the results from some modules.
    *   **`modules/`:** aditional functionality to process the input or output. [specifics](https://github.com/amosproj/amos2025ss04-ai-driven-testing/blob/development/docs/modules.md)
    *   **`python-test-cases/`:** some example test-cases
    *   `Dockerfile`: For building the backend API image.
    *   `allowed_models.json`: Configuration for supported LLMs.
    *   `api.py`: FastAPI application definition and API endpoints.
    *   `cli.py`: Check out [CLI Pipeline](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/CLI-Pipeline) [CLI Design](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/CLI-Design)
    *   `environment.yml`: Conda environment definition.
    *   `example_all_models.py`: Loads all models at once.
    *   `execution.py`: Makes shure that the prompt and responces data are handeled correctly. This file is also responcible for executing the neccacary applications for the modules to run.
    *   `llm_manager.py`: Logic of the LLM usage.
    *   `main.py`: Allocates the data from the CLI command for ececution in the pipelline.
    *   `model_manager.py`: Loads the allowed models.
    *   `module_manager.py`: Enables a plugin system for pre/post-processing prompts and responses via modules in a `backend/modules/` subdirectory.
    *   `schemas.py`: Pydantic data models for API requests/responses.
    *   `source_code.txt`: The code input for the LLM.
    *   `user_message.txt`: The instructions for the LLM.
*   **Root:**
    *   This includes some basic configuration files and the `setup.sh` to easilly setup the environment.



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

### 2.7 How to review code

Peer Code Review Checklist

Use this checklist to conduct thorough, effective, and collaborative code reviews. The goal is not just to find bugs, but to improve the codebase and learn from each other.

---

The Golden Rules of Reviewing

* **Collaborate, Don't Criticize:** Approach the review as a discussion aimed at improving the code together.
* **Be Kind and Empathetic:** Remember there's a person on the other side of the screen. Phrase feedback constructively.
* **Offer Suggestions, Not Demands:** Ask questions rather than making statements. Instead of "Fix this," try "What do you think about trying this approach instead?"
* **Prioritize:** Focus on what's important. Distinguish between critical issues and minor style preferences (nits).

Actual checklist:
---
Is the CICD done:
-   [ ] **CI/CD Pipeline Green:** Have all automated checks (linting, tests, builds) passed? Let the robots do the easy work first.

Does the Code fulfil its goal:
-   [ ] Does the code achieve its stated goal and meet all requirements?
-   [ ] Have potential edge cases been considered and handled? (e.g., null inputs, empty lists, zero values)
-   [ ] Is the error handling robust? Does it provide useful information without exposing sensitive data?
-   [ ] Have you manually tested the changes if possible, or are you confident in the automated test coverage?

Code Quality: 
-   [ ] Is the code easy to understand? Is the logic clear and straightforward?
-   [ ] Are variable, function, and class names descriptive and unambiguous?
-   [ ] Is the code well-organized and modular? Does it follow the Single Responsibility Principle?
-   [ ] Is there any duplicated code that could be refactored into a shared function or class (DRY Principle)?
-   [ ] Are comments present where the code's purpose is not immediately obvious? Do they explain the *why*, not the *what*?
-   [ ] Has dead or commented-out code been removed?

Last touch ups:
-   [ ] **Review your comments:** Are they constructive and clear?
-   [ ] **Distinguish blockers from nits:** Clearly label comments that *must* be addressed versus minor suggestions for future improvement. Use prefixes like `[Blocking]` or `[Nitpick]`.
-   [ ] **Acknowledge good work:** Leave a positive comment on things you liked!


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