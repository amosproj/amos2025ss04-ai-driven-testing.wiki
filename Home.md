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

### Integration Considerations

- [Robot Framework](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/Robot-Framework)  
  Information about potential integration with the Robot Framework.

### Project Contribution Infos

- [How to be an AMOS Release Manager](https://github.com/amosproj/amos2025ss04-ai-driven-testing/wiki/How-to-be-a-Release-Manager)  
  How to do the weekly release

The wiki is actively maintained. Additional content may be added as the project evolves.


# How to start the Webinterface for dummies:
### Backend
1. Open a terminal
2. Navigate to backend `cd backend`
3. start `uvicorn api:app --reload`
- You should receive a similar message:

> `INFO:     Will watch for changes in these directories: ['/.../amos2025ss04-ai-driven-testing-3/backend']`
> `INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)`
> `INFO:     Started reloader process [23228] using WatchFiles`
> `INFO:     Started server process [23230]`
> `INFO:     Waiting for application startup.`
> `INFO:     Application startup complete.`

### Frontend
1. Open a terminal
2. Navigate to frontend `cd frontend`
3. Update with `npm install` 
- here you will see some processing and finally a message similar to this (not with the exact numbers.):
> `up to date, audited 1473 packages in 4s`
> `361 packages are looking for funding`
> `run `npm fund` for details`
> `8 vulnerabilities (2 moderate, 6 high)`
> `To address all issues (including breaking changes), run:`
> `npm audit fix --force`
> `Run `npm audit` for details.`

4. start with `npm start`
- The terminal should display a success message:

> `Compiled successfully!`
> `You can now view frontend in the browser.`
> `Local:            http://localhost:3000`
> `On Your Network:  http://...:3000`
> `Note that the development build is not optimized.`
> `To create a production build, use npm run build.`
> `webpack compiled successfully`
> `Files successfully emitted, waiting for typecheck results...`
> `Issues checking in progress...`
> `No issues found.`

5. If the frontend is run after the backend is already on, the site to interact with the llms will automatically open in a browser. If not, the user can enter `http://localhost:3000/` to reach the site.

6. (If you end the process with a `strg + C `command, make sure to run 3 and 4 of this section, since if only 4 is run, some errors may occur.