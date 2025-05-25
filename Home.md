Welcome to the amos2025ss04-ai-driven-testing wiki!

## Wiki Pages

### Architecture
- [Architecture](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/Architecture)  
  Overview of the system architecture and component interactions.

- [CLi Pipeline](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/CLi-Pipline)  
  Overview over the continous integration pipeline for the project.

- [Docker Runner](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/Docker-Runner)  
  A Utility enabling docker containers to run sequentially on python

- [Ollama Setup Information](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/Possible-Ways-to-run-Ollama)\
  Possible ways to use Ollama to run LLMs


### Metrics
- [Code Complexity](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/Code-Complexity)  
  Description of the code complexity metrics that will be used for evaluation.

### Language Models Considered
A list of all language models evaluated for use in the project.

- [DeepCoder](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/DeepCoder)  
- [DeepSeek-Coder V1](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/DeepSeek%E2%80%90Coder-V1)  
- [Google Gemma 3](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/Google-Gemma-3)  
- [Mistral AI](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/Mistral-AI)  
- [Phi-4 Mini](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/Phi4%E2%80%90Mini)  
- [Qwen 2.5 Coder](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/Qwen-2.5-Coder)  
- [StarCoder](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/StarCoder)  

### General LLM Information

- [LLM Research](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/LLM-Research)  
  Background research and documentation on large language models.

- [LLMs Incompatible With Our Project](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/LLMs-incompatibility-with-our-project)  
  Overview of models that were evaluated but deemed unsuitable.

- [AI-Model Benchmarks](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/AI%E2%80%90Model-Benchmark)  
  Standard Benchmarks used to evaluate LLMs

- [Docker Performance](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/Docker-Performance)\
  Performance of different docker configurations when running LLMs

### User Guide

Introduction to the project's purpose from a user's perspective.
Requirements: (Docker, Python/Conda).
Setup Instructions:
- Cloning the repository.
- Setting up the Conda environment.
- Ensuring Docker is running.
Using the Command-Line Interface (main.py)

### Developer Guide

(more detailed code design aspects.)  
Sub-sections:  
Backend Core Components Detailed Design:  
LLMManager (llm_manager.py)  
Execution Flow (execution.py)  
API Design (api.py)  
CLI Design (cli.py)  
Model Configuration (allowed_models.json, model_manager.py): How models are defined and loaded.  

Module System Internals:  
ModuleBase (modules/base.py): The abstract base class contract.
Module Manager (module_manager.py): Module loading (dynamic import, naming conventions), application logic.

Guide on How to Create a New Module:
(Steps involved.
Using example_logger.py as the primary code example.
Referencing metrics_collector.py for a more complex example.
Re-emphasize the prompt_data/response_data dictionary contracts.)

### Integration Considerations

- [Robot Framework](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/Robot-Framework)  
  Information about potential integration with the Robot Framework.

### Project Contribution Infos

- [How to be an AMOS Release Manager](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/How-to-be-a-Release-Manager)  
  How to do the weekly release

The wiki is actively maintained. Additional content may be added as the project evolves.
