# Finetuning
Fine-tuning a large language model (LLM) means starting with a pre-trained model (GPT, Llama, Mistral, etc.) and training it further on your own data so the model better matches your needs (tone, domain jargon, task format, etc.).  Conceptually you are “refining” an already fluent model rather than teaching it language from scratch.

---

## 1 Choose a fine-tuning strategy

| Strategy | Updated parameters | Typical GPU RAM | Strengths | Trade-offs | Popular libs / tools |
|----------|--------------------|-------------------|-----------|------------|----------------------|
| LoRA / Q-LoRA | 0.1 – 1 % | 6 – 24 GB | Cheap, fast, works on consumer GPUs, keeps base weights frozen | Slight quality gap vs. full SFT on some tasks. | Hugging Face PEFT, bitsandbytes |
| Adapters / Prefix-Tuning | 0.1 – 1 % | 6 – 24 GB | Very small add-on weights (can be swaped/combined at runtime) | Prefix-tuning inserts fixed tokens before each prompt, reducing the available context.. | HF PEFT, AdapterHub |
| Full fine-tune (supervised fine-tune, SFT) | 100 % | ≈ 2 GB × (model B-params) (70 B → 140 GB) | Maximum quality; can alter every weight. | Expensive; risk of over-fitting or catastrophic forgetting. | HF Trainer, DeepSpeed |
| Continue pre-training (domain-adaptive pre-training, DAPT) | 100 % | Same as SFT but often sharded across many GPUs | Best when data is unlabeled but domain-specific (legal corpora, medical papers). | Requires lots of compute. | DeepSpeed-Megatron, MosaicML, Megatron-LM |

---

## 2 Collect & prepare training data

Data type        | Typical size | Format
-----------------|--------------|--------
Instruction → answer pairs | 500 – 20 k rows | JSONL, CSV
Chat transcripts          | 1 k – 100 k turns | OpenAI “messages” or Alpaca format
Domain texts (DAPT)       | 10 M + tokens    | Plain text, one doc per line

Best practices  
- Curate *high-quality* answers – the model will copy them.  
- Deduplicate, remove copyrighted or PII content.  
- Keep the input/output style identical to production prompts.  
- For classification tasks store *both* the raw text and the desired label.

---

## 3. Select a fine-tuning framework

**For beginners:** Hugging Face Transformers
- Most popular, best documentation
- Works with almost all models
- Built-in LoRA support via PEFT

**For speed:** Unsloth  
- 2-5x faster training
- Great for consumer GPUs
- Simple setup

**For GPT models:** OpenAI API
- No local setup needed
- Just upload data and pay per token
- Limited to OpenAI's models

**For large-scale:** DeepSpeed
- Multi-GPU distributed training
- Complex but powerful
- Overkill for most projects

### Recommendation
Start with **Hugging Face Transformers** unless you have specific needs. It handles 90% of use cases and has the best learning resources.

---

## 4. Configure training hyperparameters

Fine-tuning requires setting several key parameters that control how the model learns from your data.

### Essential parameters

**Learning rate** (how fast the model learns)
- Full fine-tuning: 1e-5 to 5e-5 (small steps to avoid breaking existing knowledge)
- LoRA: 1e-4 to 3e-4 (can be more aggressive since base model stays frozen)
- Too high → model forgets everything, too low → barely learns anything

**Batch size** (how many examples to process at once)
- Start with 1-4 per GPU (limited by memory)
- Use gradient accumulation to simulate larger batches: `effective_batch = batch_size × accumulation_steps`

**Epochs** (how many times to see the entire dataset)
- Usually 1-3 epochs is enough
- More epochs risk overfitting (memorizing instead of learning)

**Sequence length** (maximum input/output length)
- Match your expected use case (512 for short tasks, 2048+ for long documents)
- Longer sequences need more GPU memory

### LoRA-specific settings
- **Rank**: 8-16 for most tasks (cheap), 32-64 for complex domains (expensive)
- **Alpha**: Usually 2× the rank (r=16 → alpha=32)

The key is starting conservative and adjusting based on results – you can always retrain with different settings if needed.

---

## 5. **Run and Monitor Fine-tuning**
- **Weights:** The model continues training on your dataset, adjusting its weights slightly.
- **Loss curve:** Should decrease smoothly (spikes = learning rate too high)
- **GPU memory:** Watch for OOM errors → reduce batch size or sequence length
- **Validation metrics:** Check performance on held-out data every few hundred steps (Is the model actually learning?)

What happens during training:

- The model continues training on your dataset, adjusting its weights slightly
- Loss curve should decrease smoothly (spikes = learning rate too high)
- GPU memory usage stays constant
- Validation metrics show if the model is actually learning

Key metrics to watch:

- Training loss: Should go down over time
- Validation loss: Should also decrease but may plateau (if it goes up = overfitting)
- Perplexity: Lower is better (measures how "surprised" the model is by test data)
- Task-specific metrics: Accuracy, F1, BLEU, etc. depending on your use case

Common issues:

- Loss explodes → reduce learning rate
- Loss plateaus immediately → increase learning rate or check data format
- OOM errors → reduce batch size, sequence length, or use gradient checkpointing
- Model outputs garbage → check data preprocessing, ensure correct tokenizer

---