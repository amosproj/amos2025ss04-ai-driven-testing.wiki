# User and Developer Guide

Welcome to the AI-Driven Testing project! This guide provides information for both users looking to utilize the application and developers aiming to understand or contribute to its development.

## User Guide

This section helps you get started with using the AI-Driven Testing tool.

### 1. Introduction
The AI-Driven Testing project aims to simplify and accelerate the creation of unit tests for Python code snippets by leveraging the power of Large Language Models (LLMs). It allows users to provide code, select an LLM, and receive generated test cases.

*   **Target Audience**: Developers, QA engineers, and students looking to automate unit test generation or explore AI applications in software testing.
*   **Key Features**:
    *   Automated unit test generation for Python code.
    *   Support for multiple LLMs (e.g., OpenAI models, Anthropic models, local models via Ollama).
    *   Choice of testing frameworks (e.g., pytest, unittest).
    *   Ability to provide code dependencies to inform test generation.
    *   Accessible via a backend API and a Command-Line Interface (CLI).
    *   A web interface for interactive use.

### 2. Getting Started

Before you begin, ensure you have the necessary prerequisites and understand the setup process.

*   **Prerequisites**: A detailed list of what you'll need.
    *   [See Full Prerequisites](./Prerequisites)
*   **Backend Installation & Setup**: Step-by-step instructions to get the backend running locally using Conda or Python venv, including critical environment variable configuration for LLM API keys.
    *   [Go to Backend Installation and Setup Guide](./Backend-Installation-and-Setup)
*   **Ollama Setup**: If you plan to use local models via Ollama.
    *   [Ollama Setup Information](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/Possible-Ways-to-run-Ollama)) 

### 3. Using the Application

Once set up, you can interact with the AI-Driven Testing tool in several ways:

*   **Via the Web Interface**: For an interactive, browser-based experience.
    *   [How to Start the Web Interface](./How-to-start-the-Webinterface-for-dummies) (This links to your existing page)
*   **Running the Backend API**: Learn how to start the core backend service.
    *   [See Running the Backend API](./Running-the-Backend-API)
*   **Using the Command-Line Interface (CLI)**: For developers who prefer terminal-based interaction with the backend.
    *   [Go to CLI Usage Guide](./CLI-Usage-Guide)
*   **Using the Backend API Directly**: For integrating the test generation capabilities into other applications or scripts.
    *   [Go to Backend API Reference](./Backend-API-Reference)

---

## Developer Guide

This section provides technical details about the project's architecture, components, and development practices for those looking to understand the internals or contribute.

### 1. System Architecture
An overview of the system's components and how they interact.
*   [View System Architecture](./Architecture) (This links to your existing page, which should be expanded)

### 2. Backend Core Components - Detailed Design
Dive deeper into the specific modules and logic within the backend:

*   **API Design (`main.py`)**: Understand the structure of the FastAPI application, its endpoints, and data models.
    *   [See API Design Details](./Backend-API-Design)
*   **LLM Manager (`llm_manager.py`)**: How the system creates and manages connections to different Large Language Models.
    *   [See LLM Manager Design](./LLM-Manager-Design)
*   **Model Configuration (`allowed_models.json`, `model_manager.py`)**: How LLM models are defined, listed, and loaded.
    *   [See Model Configuration Design](./Model-Configuration-Design)
*   **CLI Design (`cli.py`)**: The internal workings of the command-line interface.
    *   [See CLI Internals](./CLI-Design)
*   **Prompt Design (`prompt.txt`)**: How prompts are constructed to guide the LLMs in generating tests.
    *   [See Prompt Design Details](./Prompt-Design)
*   **Execution Flow (`execution.py`)**: *(If applicable, describe its role)*
    *   [See Execution Flow Details](./Execution-Flow-Design)
*   **Module System Internals (`module_manager.py`, `modules/base.py`)**: *(If applicable, describe the module system)*
    *   [See Module System Design](./Module-System-Design)

### 3. Language Models
Research, considerations, and performance related to the LLMs used in this project:

*   **Language Models Considered**: A list of LLMs evaluated.
    *   [See Language Models Considered](./Language-Models-Considered) (Links to your existing page)
*   **LLM Research**: Background research and documentation on LLMs.
    *   [See LLM Research](./LLM-Research) (Links to your existing page)
*   **LLMs Incompatible With Our Project**: Models evaluated but deemed unsuitable.
    *   [See Incompatible LLMs](./LLMs-Incompatible-With-Our-Project) (Links to your existing page)
*   **AI Model Benchmarks**: Standard benchmarks for LLM evaluation.
    *   [See AI Model Benchmarks](./AI-Model-Benchmarks) (Links to your existing page)

### 4. Build, Deployment, and CI/CD
Information on how to build the project, deploy it, and understand the continuous integration/continuous deployment pipelines.

*   [Go to Build and Deployment Guide](./Build-and-Deployment-Guide)
*   [Understand our CI/CD Pipeline (GitHub Actions)](./CLi-Pipline) (Links to your existing "CLI Pipeline" page, which should be expanded to cover GitHub Actions workflows)

### 5. Code Quality and Standards
*   **Code Complexity**: Metrics and definitions used for evaluating code complexity.
    *   [See Code Complexity](./Code-Complexity) (Links to your existing page)
*   **Contribution Guidelines**: (Consider adding a page for how to contribute, branching strategy, coding standards if not covered elsewhere)
    *   [See Contribution Guidelines](./Contributing)

---

This Wiki is actively maintained. Please refer to the individual linked pages for the most detailed and up-to-date information.
