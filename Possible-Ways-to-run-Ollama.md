## Ollama Integration – Project Notes

### Running Ollama in Docker vs Natively

| Aspect | Docker | Native |
|--------|--------|--------|
| **GPU Access** | Requires explicit allowance using `nvidia-container-toolkit` | Direct access |
| **Model Storage** | Must mount volume to persist models | Stored directly in filesystem |
| **Port Mapping** | Must be configured explicitly | Automatically handled by host |
| **Environment Consistency** | Fully containerized and reproducible | Dependent on correct host configuration |
| **Model Isolation** | Each model in its own container | All models coexist |
| **Performance** | Slightly slower due to container overhead | Generally faster |

---

### Ollama Settings and Capabilities

#### Modelfile
- Defines and builds a configured model.
- Combines a base model and settings into a custom tag:  
  Example: `llama3:8b` + custom settings → `llama3:mycustomllm`

#### API Endpoints

##### `POST /api/generate`
- One-time prompt execution.
- Key request parameters:
  - `format`: Forces output format (e.g., JSON); useful for structured responses but limited in complexity.
  - `options.seed`: Enables deterministic responses for reproducibility.
  - `options.num_ctx`: Defines context window size (token memory).
  - `options.temperature`: Controls response creativity (`0` is deterministic, higher values increase variation).
  - `options.num_predict`: Sets maximum number of output tokens.
  - Sending an empty request preloads the model without generating output.

##### `POST /api/chat`
- Similar to `generate`, but supports multi-turn interaction.
- Accepts a `messages` array representing prior dialogue.
- Can be configured with callable tools (e.g., functions).

---

### Performance and Scaling Considerations

- **Quantization**: Simple to apply, may improve performance slightly. Real-world benefits are uncertain.
- **Concurrency**: Ollama supports multiple parallel requests within a single container.  
  Environment variables to adjust behavior:
  - `OLLAMA_NUM_PARALLEL`
  - `OLLAMA_MAX_LOADED_MODELS`
  - `OLLAMA_MAX_QUEUE`
- Spawning separate containers per request may offer simpler scaling and isolation.
- Built-in performance benchmarks are only available when running Ollama natively (not via Docker).

---

### Additional Resources

- Example usage and API documentation (not yet reviewed):  
  [https://github.com/ollama/ollama-python/tree/main/examples](https://github.com/ollama/ollama-python/tree/main/examples)
- `POST /api/show` provides metadata for the currently loaded model.

---

### Summary

- Docker ensures consistency and separation of environments, but requires setup for GPU usage and volume management.
- Native installation offers slightly better performance but may be less manageable at scale.
- The API is flexible, and several parameters (e.g., seed, temperature, context window) allow detailed control over behavior.
- Consider container-per-request architecture for better parallelization and modularity.
