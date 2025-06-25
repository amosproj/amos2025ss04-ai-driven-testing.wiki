# 1. Why Hugging Face Beats Kaggle

When selecting a dataset platform for training Large Language Models (LLMs) on HPC infrastructure, HuggingFace emerges as the superior choice over Kaggle. This section outlines the key differences and explains why HuggingFace aligns better with professional ML development requirements.

## Platform Comparison

| Aspect | Kaggle | HuggingFace |
|--------|--------|-------------|
| **Download Method** | ZIP/CSV files | Streaming API |
| **Dataset Size** | Usually < 10GB | Up to TB scale |
| **Licensing** | Often unclear, optional | Explicitly filtered, mandatory |
| **Preprocessing** | Optional, often missing | Mandatory field |
| **Updates** | Rare, Snapshots | Regular, Continuous versioning |
| **Integration** | Pandas/Manual | Native `datasets` library |
| **Memory Efficiency** | Load entire dataset | Stream on-demand |

##  HPC Optimization
- **Streaming**: Process data without downloading entire dataset
- **Memory Efficiency**: Load only required batches into memory
- **Checkpoint Support**: Resume interrupted training seamlessly

## Quick-Start

### Dependencies
```python
pip install datasets huggingface_hub
```

### Authenticate
1. Create Huggingface account at https://huggingface.co/
2. Create Huggingface token at https://huggingface.co/settings/tokens
3. Run ```huggingface-cli login``` and paste your personal access token

### Code Example
```python
from datasets import load_dataset

dataset = load_dataset("code_search_net", "python", # Example Dataset and Programming Language 
                      split="train[:10]", # First 10 % for this demo
                      trust_remote_code=True)
    
print(f"Loaded {len(dataset)} examples")
    
if len(dataset) > 0:
   example = dataset[0]
   print(f"\nAvailable fields: {list(example.keys())}")
```

## Conclusion

While Kaggle serves well for exploratory data analysis and competitions, HuggingFace provides the infrastructure, legal clarity, and technical capabilities required for training production-grade LLMs on HPC systems. The streaming capabilities alone make it indispensable for handling the massive datasets needed for effective code generation models.

---

# 2. Datasets for Python

| Dataset | Größe | Beschreibung | Vorteile | Nachteile | Link |
|---------|-------|--------------|----------|-----------|------|
| **The Stack** | ~6TB (3TB Python) | Deduplizierte Open-Source Code von GitHub | - Sehr groß<br>- Permissive Lizenzen<br>- Gut gefiltert | - Benötigt viel Speicher<br>- Preprocessing nötig | [HuggingFace](https://huggingface.co/datasets/bigcode/the-stack) |
| **CodeParrot** | ~50GB | Python Code von GitHub | - Fokus auf Python<br>- Vorverarbeitet<br>- Mittlere Größe | - Kleiner als The Stack<br>- Weniger divers | [HuggingFace](https://huggingface.co/datasets/codeparrot/github-code) |
| **GitHub Code** | ~1TB | Rohe GitHub Repositories | - Sehr umfangreich<br>- Viele Sprachen | - Nicht gefiltert<br>- Duplikate<br>- Lizenzprobleme | [HuggingFace](https://huggingface.co/datasets/codeparrot/github-code) |
| **CodeSearchNet** | ~2GB | Code + Natürliche Sprache Dokumentation | - Code-Doku Paare<br>- Gut für Code-Verständnis<br>- Strukturiert | - Relativ klein<br>- Nur 6 Sprachen | [GitHub](https://github.com/github/CodeSearchNet) |
| **CodeXGLUE** | Variiert | Sammlung von Code-Tasks | - Vielfältige Tasks<br>- Benchmark Suite<br>- Gut dokumentiert | - Verschiedene Größen<br>- Komplex zu nutzen | [GitHub](https://github.com/microsoft/CodeXGLUE) |
| **The Stack v2** | ~900GB<br>(~200GB Python) | Deduplizierter Code aus 600+ Sprachen mit permissiven Lizenzen | - Neueste Version (2024)<br>- Bessere Lizenzfilterung<br>- Höhere Qualität<br>- Opt-out respektiert | - Sehr groß<br>- Download kann dauern<br>- Benötigt viel RAM | [HuggingFace](https://huggingface.co/datasets/bigcode/the-stack-v2) |
| **StarCoder Data** | ~35GB<br>(Python-Anteil) | Trainingsdaten des StarCoder-Modells | - Von BigCode kuratiert<br>- Bewährte Qualität<br>- Direkt trainingsfertig | - Subset von The Stack<br>- Weniger aktuell | [HuggingFace](https://huggingface.co/datasets/bigcode/starcoderdata) |
| **CodeParrot** | ~50GB | Python-Code von populären GitHub-Repos (>100 Stars) | - Nur Python<br>- Qualitätsfilter<br>- Einfach zu nutzen | - Älter (2021)<br>- Kleinere Coverage<br>- Weniger Features | [HuggingFace](https://huggingface.co/datasets/codeparrot/github-code) |
| **Python Code Instructions** | ~1.2GB | 18k Instruction-Response Paare für Python | - Instruction-tuning ready<br>- Alpaca-Format<br>- Direkt nutzbar | - Relativ klein<br>- Synthetische Daten<br>- Begrenzte Vielfalt | [HuggingFace](https://huggingface.co/datasets/iamtarun/python_code_instructions_18k_alpaca) |
| **CodeSearchNet** | ~5GB<br>(Python) | Funktionen mit Docstrings aus 6 Sprachen | - Code-Dokumentation Paare<br>- Saubere Struktur<br>- Multi-modal Training | - Älter (2019)<br>- Nur Funktionen<br>- Kleinerer Umfang | [HuggingFace](https://huggingface.co/datasets/code_search_net) |
