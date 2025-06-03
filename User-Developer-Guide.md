### User Guide

Introduction to the project's purpose from a user's perspective.

Prerequisites:
Python 3.12 
Conda 
Pip 
Docker
LLM API Keys or a running Ollama instance.


Backend Installation and Setup

Setup Instructions:
- Cloning the repository.
- Setting up the Conda environment.
- Ensuring Docker is running.
Using the Command-Line Interface (main.py)

### Developer Guide

#### Sub-sections:  
Backend Core Components Detailed Design:  
LLMManager (llm_manager.py)  
Execution Flow (execution.py)  
API Design (api.py)  
CLI Design (cli.py)  
Model Configuration (allowed_models.json, model_manager.py): How models are defined and loaded.  

#### Module System Internals:  
ModuleBase (modules/base.py): The abstract base class contract.
Module Manager (module_manager.py): Module loading (dynamic import, naming conventions), application logic.