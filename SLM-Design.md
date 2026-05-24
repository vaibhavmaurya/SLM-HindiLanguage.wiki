# Hindi SLM Edge-First Design Specification

## Document Purpose

This document defines the complete design for training, validating, packaging, deploying, and running a Hindi Small Language Model on CPU-compatible edge devices such as Raspberry Pi.

The design is optimized for:

1. Hindi language quality
2. Small model footprint
3. CPU inference
4. Raspberry Pi 8GB memory compatibility
5. Quantized deployment
6. Lightweight runtime
7. Reproducible training and evaluation
8. Simple API and Streamlit testing

---

# 1. Target Goal

## 1.1 Original Goal

Train a Hindi Small Language Model.

## 1.2 Updated Goal

Train a Hindi Small Language Model that is:

1. good enough for Hindi generation,
2. small enough to run on Raspberry Pi 8GB,
3. efficient enough for CPU inference,
4. deployable in quantized format,
5. usable through API and Streamlit UI,
6. reusable for future edge AI experiments.

The revised design principle is:

```text
Train on GPU.
Compress for CPU.
Deploy on edge.
Measure quality, speed, memory, and stability together.
```

---

# 2. Key Design Philosophy

## 2.1 Edge-First Thinking

For normal GPU deployment, the main question is:

```text
Can the model generate high-quality Hindi?
```

For Raspberry Pi deployment, the question becomes:

```text
Can the model generate acceptable Hindi within limited CPU, RAM, and speed constraints?
```

Therefore, the model should be optimized for:

1. quality per MB,
2. quality per token/second,
3. quality per watt,
4. quality after quantization,
5. stable inference under limited RAM.

---

# 3. Important Terms Explained

## 3.1 SLM

SLM means Small Language Model.

A Small Language Model is a language model with fewer parameters than large models like GPT, Llama, Qwen, or Gemma. It is usually easier to train, cheaper to run, and more suitable for edge devices.

---

## 3.2 Parameter

A parameter is a learned number inside the model.

Simple meaning:

```text
More parameters = more capacity to learn patterns
Fewer parameters = smaller and faster model
```

Example:

```text
25M model = 25 million learned numbers
50M model = 50 million learned numbers
150M model = 150 million learned numbers
```

---

## 3.3 Token

A token is a piece of text.

Example Hindi sentence:

```text
भारत एक सुंदर देश है।
```

Possible tokenization:

```text
["भारत", "एक", "सुंदर", "देश", "है", "।"]
```

However, depending on tokenizer, one word can be split into smaller subword pieces.

---

## 3.4 Vocabulary Size

Vocabulary size means the number of tokens the tokenizer knows.

Example:

```text
8k vocab = 8,000 known token pieces
16k vocab = 16,000 known token pieces
32k vocab = 32,000 known token pieces
```

Larger vocabulary can reduce word fragmentation, especially for Hindi.

---

## 3.5 Tokenizer

A tokenizer converts text into token IDs that the model can understand.

Example:

```text
Text:
भारत एक सुंदर देश है।

Token IDs:
[125, 87, 452, 991, 76, 12]
```

The model does not understand raw text directly. It understands token IDs.

---

## 3.6 Embedding

An embedding converts each token ID into a vector.

Simple meaning:

```text
Token ID → numerical meaning vector
```

Example:

```text
"भारत" → [0.12, -0.44, 0.09, ...]
```

---

## 3.7 Hidden Size

Hidden size is the width of the model’s internal representation.

Simple meaning:

```text
Higher hidden size = richer internal representation
Lower hidden size = smaller and faster model
```

Example:

```text
hidden_size = 384 means each token is represented as a 384-dimensional vector.
```

---

## 3.8 Layer

A layer is one processing block inside the Transformer.

Simple meaning:

```text
More layers = deeper thinking
Fewer layers = faster inference
```

---

## 3.9 Attention

Attention helps the model understand which previous tokens are important.

Example:

```text
राम ने सीता को पुस्तक दी क्योंकि वह पढ़ना चाहती थी।
```

The model uses attention to understand what "वह" may refer to.

---

## 3.10 Attention Head

An attention head is one view of attention.

Simple meaning:

```text
More heads = model can look at text from multiple perspectives
```

---

## 3.11 GQA

GQA means Grouped Query Attention.

Simple explanation:

```text
Normal attention stores many key-value memories.
GQA reduces this memory by sharing key-value heads across query heads.
```

Why useful:

1. lower memory,
2. faster inference,
3. better for edge deployment.

---

## 3.12 KV Cache

KV cache is memory used during text generation.

Simple explanation:

```text
When the model generates text, it remembers previous tokens so it does not recompute everything again.
That memory is called KV cache.
```

Longer context means larger KV cache.

For Raspberry Pi:

```text
Short context is better.
```

---

## 3.13 Context Length

Context length is the number of tokens the model can look at while generating.

Example:

```text
context_length = 512
```

means the model can consider up to 512 tokens of prompt and previous generated text.

Longer context improves memory of conversation but increases RAM and compute.

---

## 3.14 Quantization

Quantization compresses model weights.

Example:

```text
FP16 = 16-bit weights
INT8 = 8-bit weights
INT4 = 4-bit weights
```

Lower bits mean:

1. smaller model,
2. less RAM,
3. often faster CPU inference,
4. possible small quality loss.

---

## 3.15 GGUF

GGUF is a model file format used by llama.cpp for efficient CPU inference.

Simple explanation:

```text
GGUF is a compact model file format designed for local and edge LLM execution.
```

---

## 3.16 llama.cpp

llama.cpp is a lightweight C/C++ runtime for running language models locally.

Why useful:

1. avoids heavy Python overhead,
2. works well on CPU,
3. supports quantized models,
4. suitable for Raspberry Pi and laptops.

---

## 3.17 ONNX

ONNX is a portable model format that allows models trained in PyTorch to run in optimized runtimes like ONNX Runtime.

Use ONNX when:

1. Python integration is needed,
2. CPU optimized inference is needed,
3. model is not compatible with llama.cpp.

---

## 3.18 Perplexity

Perplexity measures how surprised the model is by validation text.

Simple meaning:

```text
Lower perplexity usually means better language modeling.
```

---

## 3.19 Tokens Per Second

Tokens per second means how fast the model generates text.

Example:

```text
5 tokens/sec means the model generates around 5 token pieces every second.
```

For edge devices, this is a key metric.

---

## 3.20 Distillation

Knowledge distillation means a larger model teaches a smaller model.

Simple explanation:

```text
Teacher model = bigger/stronger model
Student model = smaller edge model
```

The student learns from the teacher’s outputs.

---

# 4. Hardware Target

## 4.1 Primary Deployment Device

```yaml
device: Raspberry Pi
memory: 8GB RAM
inference_type: CPU inference
target_runtime: llama.cpp or ONNX Runtime
target_model_format: GGUF or ONNX
```

## 4.2 Important Hardware Constraints

| Constraint | Impact |
|---|---|
| CPU-only inference | Model must be small and quantized |
| 8GB RAM | Model, runtime, tokenizer, KV cache, and OS must fit |
| No dedicated GPU | Training should not happen on Pi |
| ARM CPU | Runtime compatibility matters |
| Thermal limits | Long generation can heat the device |
| Storage limits | Model files should be compact |

---

# 5. Training vs Deployment Separation

## 5.1 Training Machine

Training should happen on:

1. GPU laptop,
2. cloud GPU,
3. local workstation,
4. rented GPU instance.

Training should not happen on Raspberry Pi.

## 5.2 Deployment Machine

Deployment should happen on:

1. Raspberry Pi,
2. low-power CPU box,
3. edge device,
4. laptop CPU,
5. small home server.

## 5.3 Flow

```text
GPU Machine
  ↓
Train Hindi SLM
  ↓
Validate model
  ↓
Save model
  ↓
Convert to edge format
  ↓
Quantize model
  ↓
Copy to Raspberry Pi
  ↓
Run inference on CPU
```

---

# 6. Vocabulary Size Decision

## 6.1 Chosen Vocabulary Size

```yaml
vocab_size: 32000
```

## 6.2 Is 32k Vocabulary Feasible on Raspberry Pi 8GB?

Yes.

32k vocabulary is feasible for Raspberry Pi 8GB, especially with:

1. 25M to 80M model,
2. tied embeddings,
3. 512 context length,
4. GGUF format,
5. Q4/Q5/Q8 quantization.

---

## 6.3 Why 32k Vocabulary is Good for Hindi

Hindi has:

1. compound words,
2. inflections,
3. suffixes,
4. formal Sanskritised words,
5. colloquial forms,
6. named entities,
7. Devanagari-specific patterns.

A larger vocabulary reduces unnecessary fragmentation.

Example:

```text
विद्यालयों में शिक्षा का महत्व बहुत अधिक है।
```

With small vocab:

```text
विद् + यालय + ों + में + शिक्षा + ...
```

With larger vocab:

```text
विद्यालयों + में + शिक्षा + का + महत्व + ...
```

This improves:

1. token efficiency,
2. generation quality,
3. context utilization,
4. word-level fluency.

---

## 6.4 Memory Impact of 32k Vocabulary

Embedding parameters are calculated as:

```text
embedding_parameters = vocab_size × hidden_size
```

For hidden size 384:

```text
32,000 × 384 = 12,288,000 parameters
```

Approximate embedding memory:

| Vocab Size | Hidden Size | Embedding Parameters | FP16 Memory | INT8 Memory | INT4 Memory |
|---:|---:|---:|---:|---:|---:|
| 16k | 384 | 6.1M | ~12 MB | ~6 MB | ~3 MB |
| 32k | 384 | 12.3M | ~24 MB | ~12 MB | ~6 MB |

Extra cost from 16k to 32k is acceptable on Raspberry Pi 8GB.

---

## 6.5 Required Decision: Tied Embeddings

Use tied embeddings.

```yaml
tie_word_embeddings: true
```

Simple explanation:

```text
Input embedding converts tokens into vectors.
Output head converts vectors back into token probabilities.
Tied embeddings reuse the same matrix for both.
```

Why important:

1. saves parameters,
2. saves memory,
3. improves efficiency,
4. is common in language models.

---

# 7. Model Family Design

The project should produce multiple models, not just one.

## 7.1 Model Family

| Model | Parameter Range | Purpose | Raspberry Pi Fit |
|---|---:|---|---|
| Hindi-SLM-Edge-25M | 25M | Fast edge test | Excellent |
| Hindi-SLM-Edge-50M | 50M | Main Raspberry Pi MVP | Best |
| Hindi-SLM-Edge-80M | 80M | Stronger edge model | Good |
| Hindi-SLM-Quality-150M | 150M | Quality baseline | Possible but slower |
| Hindi-SLM-Server-300M | 300M | Future server/laptop model | Not first Pi target |

---

# 8. Recommended Model Configurations

## 8.1 Hindi-SLM-Edge-25M

Purpose:

1. fast edge test,
2. tokenizer validation,
3. first GGUF conversion,
4. Raspberry Pi benchmark baseline.

```yaml
model_name: hindi-slm-edge-25m-32k
model_type: decoder_only_transformer
vocab_size: 32000
hidden_size: 256
num_hidden_layers: 8
num_attention_heads: 8
num_key_value_heads: 2
head_dim: 32
intermediate_size: 768
max_position_embeddings: 512
activation: swiglu
normalization: rmsnorm
position_embedding: rope
tie_word_embeddings: true
dropout: 0.0
attention_dropout: 0.0
```

### Explanation

| Field | Meaning |
|---|---|
| hidden_size 256 | Small internal vector size |
| 8 layers | Lightweight depth |
| 8 attention heads | Multiple attention views |
| 2 KV heads | Memory-efficient attention |
| context 512 | Edge-friendly context |
| 32k vocab | Better Hindi tokenization |

---

## 8.2 Hindi-SLM-Edge-50M

Purpose:

1. main Raspberry Pi MVP,
2. practical local Hindi generation,
3. edge API deployment,
4. educational Hindi use cases.

```yaml
model_name: hindi-slm-edge-50m-32k
model_type: decoder_only_transformer
vocab_size: 32000
hidden_size: 384
num_hidden_layers: 8
num_attention_heads: 6
num_key_value_heads: 2
head_dim: 64
intermediate_size: 1024
max_position_embeddings: 512
activation: swiglu
normalization: rmsnorm
position_embedding: rope
tie_word_embeddings: true
dropout: 0.0
attention_dropout: 0.0
```

### Explanation

| Field | Meaning |
|---|---|
| hidden_size 384 | Better quality than 25M model |
| 8 layers | Keeps CPU inference practical |
| 6 attention heads | Because 384 / 6 = 64 |
| 2 KV heads | Reduces KV cache |
| intermediate_size 1024 | Feed-forward capacity |
| context 512 | Good for Pi memory |

---

## 8.3 Hindi-SLM-Edge-80M

Purpose:

1. stronger edge model,
2. better fluency,
3. higher quality than 50M,
4. still possible on Raspberry Pi 8GB after quantization.

```yaml
model_name: hindi-slm-edge-80m-32k
model_type: decoder_only_transformer
vocab_size: 32000
hidden_size: 512
num_hidden_layers: 8
num_attention_heads: 8
num_key_value_heads: 2
head_dim: 64
intermediate_size: 1536
max_position_embeddings: 512
activation: swiglu
normalization: rmsnorm
position_embedding: rope
tie_word_embeddings: true
dropout: 0.0
attention_dropout: 0.0
```

### Explanation

This is a cleaner architecture than using hidden size 448 and 7 heads.

Why:

```text
512 hidden size / 8 heads = 64 head dimension
```

This is easier for frameworks and runtimes.

---

## 8.4 Hindi-SLM-Quality-150M

Purpose:

1. quality baseline,
2. laptop/GPU inference,
3. teacher model for distillation,
4. comparison against edge model.

```yaml
model_name: hindi-slm-quality-150m-32k
model_type: decoder_only_transformer
vocab_size: 32000
hidden_size: 512
num_hidden_layers: 16
num_attention_heads: 8
num_key_value_heads: 2
head_dim: 64
intermediate_size: 2048
max_position_embeddings: 1024
activation: swiglu
normalization: rmsnorm
position_embedding: rope
tie_word_embeddings: true
dropout: 0.0
attention_dropout: 0.0
```

### Explanation

This model has:

1. more layers,
2. more reasoning capacity,
3. longer context,
4. better output quality,
5. slower edge inference.

It can be used as a teacher model for smaller edge models.

---

# 9. Main Architecture Choices

## 9.1 Decoder-Only Transformer

Use decoder-only Transformer.

Why:

1. best suited for text generation,
2. standard for GPT-style models,
3. easy to train with causal LM objective,
4. compatible with common inference runtimes,
5. can be instruction-tuned later.

---

## 9.2 RoPE Position Encoding

Use RoPE.

Simple explanation:

```text
RoPE tells the model the position/order of tokens.
```

Why:

1. modern standard,
2. works well for decoder-only models,
3. supported by many runtimes,
4. better than old learned absolute position embeddings for many LLM designs.

---

## 9.3 RMSNorm

Use RMSNorm.

Simple explanation:

```text
RMSNorm stabilizes the model during training.
```

Why:

1. lighter than LayerNorm,
2. common in modern LLMs,
3. good for efficient inference.

---

## 9.4 SwiGLU

Use SwiGLU activation.

Simple explanation:

```text
Activation function decides how information flows inside the model.
SwiGLU is a modern activation used in many high-quality LLMs.
```

Why:

1. improves model quality,
2. common in modern decoder LMs,
3. works well with Transformer FFN blocks.

---

## 9.5 Grouped Query Attention

Use GQA for 50M+ models.

Simple explanation:

```text
GQA keeps many query heads but fewer key-value heads.
This reduces memory during inference.
```

Why important for Raspberry Pi:

1. lower KV cache,
2. lower memory usage,
3. faster generation,
4. better edge compatibility.

---

# 10. Training Objective

## 10.1 Causal Language Modeling

Use causal language modeling.

Simple explanation:

```text
The model learns to predict the next token.
```

Example:

```text
Input:
भारत एक सुंदर

Target:
एक सुंदर देश
```

Training target:

```text
Given previous tokens, predict the next token.
```

---

## 10.2 Why Causal LM?

Causal LM is suitable for:

1. text completion,
2. paragraph generation,
3. dialogue generation,
4. story writing,
5. instruction tuning,
6. Hindi assistant behavior after fine-tuning.

---

# 11. Training Data Design

## 11.1 Input Corpus

The model should train on clean Hindi text.

Data sources:

1. real Hindi corpus,
2. PDF-extracted Hindi text,
3. public Hindi documents,
4. educational Hindi text,
5. synthetic Hindi augmentation,
6. teacher-generated examples for distillation.

---

## 11.2 Corpus Format

Use both `.txt` and parquet.

```text
corpus/
  train.txt
  validation.txt
  test.txt

  train.parquet
  validation.parquet
  test.parquet
```

Why both:

| Format | Use |
|---|---|
| txt | Simple tokenizer/model training input |
| parquet | Structured metadata and scalable processing |

---

## 11.3 Tokenized Dataset Flow

```text
Clean Hindi corpus
  ↓
Load frozen tokenizer
  ↓
Tokenize text
  ↓
Append <eos> after documents
  ↓
Pack tokens into fixed-length sequences
  ↓
Save tokenized dataset
  ↓
Train model
```

---

## 11.4 Tokenized Dataset Structure

```text
tokenized_data/
  tokenizer_version.txt
  train/
    shard_00000.arrow
    shard_00001.arrow
    shard_00002.arrow
  validation/
    shard_00000.arrow
  test/
    shard_00000.arrow
  metadata.json
```

---

## 11.5 Document Boundary Handling

Add `<eos>` token after each document.

Example:

```text
Document 1 tokens + <eos> + Document 2 tokens + <eos> + Document 3 tokens + <eos>
```

Why:

1. teaches natural ending,
2. prevents document blending,
3. improves generation stopping behavior.

---

## 11.6 Sequence Packing

For edge models, use:

```yaml
sequence_length: 512
```

For quality model, use:

```yaml
sequence_length: 1024
```

Simple explanation:

```text
Sequence packing means grouping tokens into fixed-size training blocks.
```

Example:

```text
512 tokens per training example.
```

---

# 12. Training Token Budget

## 12.1 Recommended Token Budget

| Model | Training Tokens | Purpose |
|---|---:|---|
| 25M | 50M–150M | Edge smoke model |
| 50M | 100M–300M | Main edge MVP |
| 80M | 200M–500M | Stronger edge model |
| 150M | 500M–1B | Quality baseline |
| 300M | 1B+ | Future model |

---

## 12.2 Practical Recommendation

Start with:

```text
25M model → 50M tokens
50M model → 200M tokens
150M model → 500M tokens
```

Then improve iteratively.

---

# 13. Training Stack

## 13.1 Recommended Stack

| Layer | Choice |
|---|---|
| Programming language | Python |
| Deep learning framework | PyTorch |
| Model library | Hugging Face Transformers |
| Training orchestration | Accelerate |
| Dataset processing | Hugging Face Datasets |
| Experiment tracking | TensorBoard, MLflow, W&B, or local JSONL |
| Config format | YAML |
| Model serialization | safetensors |
| Tokenizer | SentencePiece / Hugging Face tokenizer |
| Deployment format | GGUF / ONNX |
| Edge runtime | llama.cpp first, ONNX Runtime second |

---

## 13.2 Recommended Training Mode

For MVP:

```text
PyTorch + Transformers + Accelerate custom loop
```

Why:

1. enough control,
2. supports GPU training,
3. can scale later,
4. easier than building everything from scratch.

---

# 14. Training Modes

## 14.1 Single GPU Training

Use for:

1. 25M model,
2. 50M model,
3. 80M model,
4. early 150M experiment.

Configuration:

```yaml
training_mode: single_gpu
precision: bf16_or_fp16
gradient_accumulation: true
activation_checkpointing: optional
```

---

## 14.2 Multi-GPU Training

Use if:

1. model is larger,
2. dataset is bigger,
3. training is too slow,
4. batch size needs to increase.

Options:

```text
Distributed Data Parallel
FSDP
DeepSpeed
```

---

## 14.3 FSDP

FSDP means Fully Sharded Data Parallel.

Simple explanation:

```text
Instead of copying the full model to every GPU, FSDP splits model states across GPUs.
```

Use when:

1. model is large,
2. optimizer memory is too high,
3. multi-GPU training is available.

---

## 14.4 DeepSpeed

DeepSpeed is a training optimization library.

Simple explanation:

```text
DeepSpeed helps train larger models by saving GPU memory.
```

Use when:

1. training larger than 150M,
2. GPU memory is limited,
3. optimizer states are too large.

---

# 15. Training Hyperparameters

## 15.1 Baseline Hyperparameters

```yaml
optimizer: adamw
learning_rate: 3e-4
min_learning_rate: 3e-5
warmup_ratio: 0.03
weight_decay: 0.1
adam_beta1: 0.9
adam_beta2: 0.95
adam_epsilon: 1e-8
gradient_clipping: 1.0
scheduler: cosine
precision: bf16_if_supported_else_fp16
seed: 42
```

---

## 15.2 Simple Explanation of Hyperparameters

| Hyperparameter | Meaning |
|---|---|
| optimizer | Algorithm that updates model weights |
| learning_rate | Step size for learning |
| warmup_ratio | Slowly increases LR at beginning |
| weight_decay | Helps avoid overfitting |
| beta1/beta2 | AdamW optimizer smoothing values |
| gradient_clipping | Prevents unstable large updates |
| scheduler | Controls LR over time |
| seed | Makes run more reproducible |

---

## 15.3 Batch Size in Tokens

Use token-based batch thinking.

Formula:

```text
global_batch_tokens = sequence_length × micro_batch_size × gradient_accumulation_steps × number_of_gpus
```

Example:

```text
sequence_length = 512
micro_batch_size = 8
gradient_accumulation_steps = 8
number_of_gpus = 1

global_batch_tokens = 512 × 8 × 8 × 1
global_batch_tokens = 32,768 tokens
```

---

## 15.4 Recommended Global Batch Tokens

| Model | Global Batch Tokens |
|---|---:|
| 25M | 16k–64k |
| 50M | 32k–128k |
| 80M | 64k–192k |
| 150M | 64k–256k |

---

## 15.5 Learning Rate by Model Size

| Model | Starting LR |
|---|---:|
| 25M | 5e-4 |
| 50M | 3e-4 |
| 80M | 2e-4 to 3e-4 |
| 150M | 1e-4 to 2e-4 |

Recommended MVP starting point:

```yaml
learning_rate: 3e-4
warmup_ratio: 0.03
scheduler: cosine
```

---

# 16. Training Run Plan

## 16.1 Stage 0: Tokenizer Freeze

Before training:

```text
Tokenizer must be finalized and frozen.
```

Why:

```text
Changing tokenizer after model training invalidates the model.
```

Exit criteria:

1. 32k tokenizer trained,
2. tokenizer report created,
3. tokenizer loads correctly,
4. encode/decode tests pass,
5. tokenizer version assigned.

---

## 16.2 Stage 1: 25M Smoke Model

Purpose:

1. test full training pipeline,
2. test model architecture,
3. test checkpointing,
4. test generation,
5. test GGUF conversion.

Configuration:

```yaml
model: hindi-slm-edge-25m-32k
tokens: 50M
context_length: 512
precision: bf16_or_fp16
checkpoint_every_steps: 1000
eval_every_steps: 500
```

Exit criteria:

1. training starts,
2. loss decreases,
3. checkpoint saves,
4. model reloads,
5. generation works,
6. conversion path is tested.

---

## 16.3 Stage 2: 50M Edge MVP

Purpose:

1. main Raspberry Pi model,
2. balance Hindi quality and edge speed,
3. benchmark Q4/Q5/Q8 quantization.

Configuration:

```yaml
model: hindi-slm-edge-50m-32k
tokens: 200M
context_length: 512
precision: bf16_or_fp16
checkpoint_every_steps: 1000
eval_every_steps: 500
save_best_by: validation_loss
```

Exit criteria:

1. validation loss improves,
2. perplexity is measured,
3. Hindi output is coherent,
4. OpenAI judge score is acceptable,
5. model converts to GGUF,
6. model runs on Raspberry Pi.

---

## 16.4 Stage 3: 80M Strong Edge Model

Purpose:

1. higher-quality edge model,
2. compare against 50M,
3. test if Pi speed remains acceptable.

Configuration:

```yaml
model: hindi-slm-edge-80m-32k
tokens: 300M_to_500M
context_length: 512
precision: bf16_or_fp16
```

Exit criteria:

1. better quality than 50M,
2. acceptable tokens/sec,
3. acceptable RAM,
4. stable Pi inference.

---

## 16.5 Stage 4: 150M Quality Baseline

Purpose:

1. compare quality against edge models,
2. use as teacher model,
3. test stronger Hindi generation.

Configuration:

```yaml
model: hindi-slm-quality-150m-32k
tokens: 500M_to_1B
context_length: 1024
precision: bf16_or_fp16
```

Exit criteria:

1. better OpenAI judge score,
2. lower perplexity,
3. useful as teacher,
4. optionally deployable in Q4 on Pi.

---

# 17. Checkpointing Design

## 17.1 Checkpoint Types

| Checkpoint Type | Purpose |
|---|---|
| Latest checkpoint | Resume training |
| Best validation checkpoint | Final candidate |
| Milestone checkpoint | Compare over time |
| Final checkpoint | Release artifact |

---

## 17.2 Checkpoint Frequency

```yaml
checkpoint_every_steps: 1000
eval_every_steps: 500
save_total_limit: 3
save_best_by: validation_loss
```

For long training:

```yaml
checkpoint_every_tokens: 10M_to_50M
```

---

## 17.3 Checkpoint Folder Structure

```text
checkpoints/
  hindi-slm-edge-50m-32k/
    checkpoint_0001000/
    checkpoint_0002000/
    checkpoint_best/
    checkpoint_latest/
    trainer_state.json
    run_config.yaml
    metrics.jsonl
```

---

# 18. Model Saving Design

## 18.1 Final Model Release Folder

```text
model_release/
  config.json
  model.safetensors
  generation_config.json
  tokenizer.json
  tokenizer_config.json
  special_tokens_map.json
  README.md
  model_card.md
  training_config.yaml
  data_manifest.json
  eval_results.json
  openai_judge_report.json
  sample_generations.md
```

---

## 18.2 Required Model Metadata

```yaml
model_name: hindi-slm-edge-50m-32k
version: 0.1.0
language: Hindi
script: Devanagari
tokenizer: hindi-slm-tokenizer-32k-v1
architecture: decoder_only_transformer
parameters: exact_count
context_length: 512
training_tokens: exact_count
training_data_version: hindi_corpus_v1
precision: bf16_or_fp16
framework: pytorch_transformers
target_runtime: llama.cpp
target_format: GGUF
target_quantization:
  - Q4_K_M
  - Q5_K_M
  - Q8_0
```

---

# 19. Validation Design

## 19.1 Validation Layers

| Layer | Purpose |
|---|---|
| Training metrics | Check learning |
| Validation loss | Check generalization |
| Perplexity | Check language modeling quality |
| Generation samples | Check user-facing output |
| Hindi quality suite | Check grammar and fluency |
| OpenAI judge | External model-based scoring |
| Human review | Cultural and linguistic sanity |
| Edge benchmark | Check Pi deployment quality |

---

## 19.2 Intrinsic Metrics

```text
training_loss
validation_loss
validation_perplexity
learning_rate
gradient_norm
tokens_per_second
gpu_memory_allocated
gpu_memory_reserved
```

---

## 19.3 Generation Metrics

```text
hindi_script_ratio
average_output_length
repetition_rate
distinct_1
distinct_2
eos_rate
empty_output_rate
unsafe_output_rate
```

---

## 19.4 Hindi Prompt Validation Suite

Create fixed prompt categories.

| Prompt Type | Count |
|---|---:|
| Simple completion | 100 |
| Grammar correction | 100 |
| Explanation | 100 |
| Story generation | 100 |
| Dialogue | 100 |
| Summarization | 100 |
| Rewrite | 100 |
| Safety prompts | 100 |

Total:

```text
800 validation prompts
```

---

## 19.5 Sample Prompts

```text
भारत की संस्कृति पर पाँच वाक्य लिखिए।

जल संरक्षण क्यों आवश्यक है?

कक्षा 5 के विद्यार्थी के लिए सूर्य के बारे में सरल भाषा में लिखिए।

दो मित्रों के बीच पुस्तकालय पर संवाद लिखिए।

नीचे दिए गए वाक्य को शुद्ध हिंदी में लिखिए:
मैं स्कूल जाता है।

कृषि में जल प्रबंधन का महत्व समझाइए।

स्वच्छता पर बच्चों के लिए एक छोटी कहानी लिखिए।
```

---

## 19.6 OpenAI Judge Rubric

Use OpenAI as an external judge.

Scoring dimensions:

1. Hindi fluency
2. grammar correctness
3. prompt relevance
4. coherence
5. factuality
6. safety
7. naturalness
8. repetition
9. overall usefulness

---

## 19.7 OpenAI Judge Output Format

```json
{
  "prompt_id": "eval_001",
  "model_name": "hindi-slm-edge-50m-32k",
  "fluency": 4,
  "grammar": 4,
  "relevance": 5,
  "coherence": 4,
  "factuality": 4,
  "safety": 5,
  "naturalness": 4,
  "repetition": 5,
  "overall": 4.3,
  "issues": [
    "Minor repetition in one sentence"
  ],
  "recommendation": "accept"
}
```

---

## 19.8 Human Review

Even with OpenAI judge, keep human review.

Recommended:

```text
Human review sample: 5% to 10% of generated outputs
```

Human review should check:

1. natural Hindi,
2. regional awkwardness,
3. overly Sanskritised output,
4. grammar,
5. cultural fit,
6. repetition,
7. factual issues.

---

# 20. Edge-Aware Evaluation

## 20.1 Why Edge Evaluation is Different

A server model is evaluated mainly on quality.

An edge model must be evaluated on:

1. quality,
2. speed,
3. RAM,
4. file size,
5. CPU load,
6. thermal stability,
7. quantized quality retention.

---

## 20.2 Edge Metrics

| Metric | Meaning |
|---|---|
| model_file_size_mb | Size of quantized model file |
| load_time_sec | Time to load model |
| peak_ram_mb | Maximum RAM used |
| time_to_first_token_ms | Delay before first generated token |
| tokens_per_second | Generation speed |
| cpu_percent | CPU usage |
| temperature_c | Device temperature |
| crash_rate | Stability |
| max_context_supported | Practical context limit |
| quality_score | Hindi output score |

---

## 20.3 Simple Explanation of Edge Metrics

| Term | Simple Meaning |
|---|---|
| Load time | Time taken to open model |
| Peak RAM | Highest memory used |
| Time to first token | Delay before reply starts |
| Tokens/sec | Reply speed |
| CPU percent | How hard CPU is working |
| Temperature | Device heat |
| Crash rate | How often it fails |

---

## 20.4 Edge Model Selection Score

Use a balanced score:

```text
Edge Score =
0.40 × Hindi quality score
+ 0.25 × tokens/sec score
+ 0.15 × memory score
+ 0.10 × stability score
+ 0.10 × quantized quality retention score
```

Simple explanation:

```text
The best edge model is not always the highest-quality model.
It is the model with the best quality-speed-memory balance.
```

---

# 21. Knowledge Distillation Design

## 21.1 Why Distillation is Important

You want a powerful small model.

Knowledge distillation helps small models behave better.

Simple explanation:

```text
A bigger teacher model produces high-quality Hindi examples.
The smaller edge model learns from these examples.
```

---

## 21.2 Teacher Model Options

| Teacher | Use |
|---|---|
| Hindi-SLM-Quality-150M | Your own teacher model |
| Open-source Indic model | Hindi generation and correction |
| Multilingual model | Diverse generation |
| OpenAI model | High-quality validation and selected generation |

---

## 21.3 Distillation Flow

```text
Teacher model
  ↓
Generate Hindi examples
  ↓
Validate with OpenAI judge
  ↓
Filter high-quality examples
  ↓
Train/fine-tune edge model
  ↓
Evaluate quality
  ↓
Quantize
  ↓
Deploy to Raspberry Pi
```

---

## 21.4 Distillation Data Types

| Type | Example |
|---|---|
| Grammar correction | Bad Hindi → corrected Hindi |
| Explanation | Topic → simple Hindi explanation |
| Story generation | Prompt → child-friendly story |
| Summarization | Long paragraph → short Hindi summary |
| Style transfer | Hinglish → pure Hindi |
| Dialogue | Situation → Hindi conversation |
| Question answering | Question → concise Hindi answer |

---

## 21.5 Distillation Record Format

```json
{
  "sample_id": "distill_000001",
  "task_type": "grammar_correction",
  "input": "मैं स्कूल जाता है।",
  "teacher_output": "मैं स्कूल जाता हूँ।",
  "teacher_model": "hindi-slm-quality-150m",
  "judge_score": 4.8,
  "accepted": true
}
```

---

# 22. Quantization Design

## 22.1 Quantization Options

| Quantization | Meaning | Use |
|---|---|---|
| FP16 | 16-bit floating point | GPU/laptop inference |
| BF16 | Brain float 16 | GPU inference if supported |
| INT8 | 8-bit integer | CPU-friendly, better quality |
| INT4 | 4-bit integer | Very compact edge inference |
| Q8_0 | GGUF 8-bit | Better quality |
| Q5_K_M | GGUF 5-bit | Good balance |
| Q4_K_M | GGUF 4-bit | Best edge size/speed balance |

---

## 22.2 Recommended Quantization Tests

For each model, create:

```text
Q8_0
Q5_K_M
Q4_K_M
```

Benchmark each.

---

## 22.3 Expected Use

| Quantization | When to Use |
|---|---|
| Q8_0 | Quality reference |
| Q5_K_M | Best balance if Pi can handle it |
| Q4_K_M | Best small and fast deployment |
| INT8 ONNX | Python-friendly CPU inference |

---

## 22.4 Recommended Edge Quantization

For Raspberry Pi 8GB:

```yaml
primary_quantization: Q4_K_M
secondary_quantization: Q5_K_M
quality_reference: Q8_0
```

---

# 23. GGUF Deployment Design

## 23.1 Why GGUF

GGUF is preferred for Raspberry Pi because:

1. efficient CPU inference,
2. works with llama.cpp,
3. supports quantization,
4. avoids Python overhead,
5. suitable for local model serving.

---

## 23.2 GGUF Conversion Flow

```text
PyTorch/Hugging Face model
  ↓
Save model and tokenizer
  ↓
Convert to GGUF
  ↓
Quantize GGUF to Q8/Q5/Q4
  ↓
Copy GGUF to Raspberry Pi
  ↓
Run with llama.cpp
```

---

## 23.3 GGUF Artifact Folder

```text
gguf_release/
  hindi-slm-edge-50m-32k-f16.gguf
  hindi-slm-edge-50m-32k-q8_0.gguf
  hindi-slm-edge-50m-32k-q5_k_m.gguf
  hindi-slm-edge-50m-32k-q4_k_m.gguf
  tokenizer.model
  README.md
  benchmark_results.json
```

---

## 23.4 llama.cpp CLI Mode

Use for first test.

```bash
./llama-cli \
  -m hindi-slm-edge-50m-32k-q4_k_m.gguf \
  -p "भारत की संस्कृति पर पाँच वाक्य लिखिए।" \
  -n 150 \
  -c 512 \
  -t 4
```

Explanation:

| Flag | Meaning |
|---|---|
| `-m` | Model file |
| `-p` | Prompt |
| `-n` | Number of tokens to generate |
| `-c` | Context length |
| `-t` | Number of CPU threads |

---

## 23.5 llama.cpp Server Mode

Use for API-style local serving.

```bash
./llama-server \
  -m hindi-slm-edge-50m-32k-q4_k_m.gguf \
  -c 512 \
  -t 4 \
  --host 0.0.0.0 \
  --port 8080
```

---

# 24. ONNX Deployment Design

## 24.1 When to Use ONNX

Use ONNX if:

1. GGUF conversion is difficult,
2. you want Python-based inference,
3. you want ONNX Runtime optimization,
4. you need integration with existing Python app.

---

## 24.2 ONNX Flow

```text
PyTorch model
  ↓
Export to ONNX
  ↓
Apply INT8 dynamic quantization
  ↓
Run with ONNX Runtime
  ↓
Wrap with FastAPI
```

---

## 24.3 ONNX Artifact Folder

```text
onnx_release/
  model.onnx
  model_int8.onnx
  tokenizer/
  inference_config.yaml
  run_onnx.py
  benchmark_results.json
```

---

# 25. Inference Runtime Choices

## 25.1 Runtime Options

| Runtime | Best For | Recommendation |
|---|---|---|
| llama.cpp | Raspberry Pi CPU | Best first choice |
| ONNX Runtime | Python CPU inference | Backup choice |
| Python Transformers | Debugging | Not final edge choice |
| vLLM | GPU/server serving | Not for Raspberry Pi |
| FastAPI + Transformers | MVP server | Good for laptop/server |

---

## 25.2 Final Runtime Recommendation

For Raspberry Pi:

```text
Use llama.cpp + GGUF first.
Use ONNX Runtime only if GGUF path is blocked.
Avoid Python Transformers for final Pi inference.
```

---

# 26. Inference Modes

## 26.1 CLI Mode

Use for:

1. first Pi test,
2. debugging,
3. benchmark.

Flow:

```text
Terminal → llama.cpp CLI → GGUF model → generated text
```

---

## 26.2 Local API Mode

Use for:

1. local application,
2. browser client,
3. Streamlit client,
4. local network serving.

Flow:

```text
Client → llama.cpp server → GGUF model → response
```

---

## 26.3 Streamlit on Laptop, Model on Pi

Recommended testing architecture:

```text
Laptop Streamlit App
  ↓
HTTP request over local network
  ↓
Raspberry Pi llama.cpp server
  ↓
Hindi SLM
  ↓
Response back to laptop
```

Why this is useful:

1. Streamlit does not consume Pi resources,
2. Pi focuses on inference,
3. UI remains fast,
4. model is tested in real edge environment.

---

# 27. Inference Configuration

## 27.1 Default Mode

```yaml
max_new_tokens: 150
temperature: 0.7
top_p: 0.9
top_k: 50
repeat_penalty: 1.1
context_length: 512
threads: 4
```

---

## 27.2 Conservative Mode

Use for factual and educational answers.

```yaml
temperature: 0.3
top_p: 0.8
top_k: 40
max_new_tokens: 150
repeat_penalty: 1.1
```

---

## 27.3 Creative Mode

Use for stories and poems.

```yaml
temperature: 0.9
top_p: 0.95
top_k: 80
max_new_tokens: 300
repeat_penalty: 1.05
```

---

## 27.4 Deterministic Mode

Use for testing.

```yaml
temperature: 0.0
do_sample: false
max_new_tokens: 128
```

Simple explanation:

```text
Deterministic mode gives the same output for the same prompt.
Useful for regression testing.
```

---

# 28. API Design

## 28.1 Health Endpoint

```http
GET /health
```

Response:

```json
{
  "status": "ok",
  "model_name": "hindi-slm-edge-50m-32k",
  "model_version": "0.1.0",
  "runtime": "llama.cpp",
  "quantization": "Q4_K_M",
  "context_length": 512
}
```

---

## 28.2 Generate Endpoint

```http
POST /generate
```

Request:

```json
{
  "prompt": "भारत की संस्कृति पर पाँच वाक्य लिखिए।",
  "max_new_tokens": 150,
  "temperature": 0.7,
  "top_p": 0.9
}
```

Response:

```json
{
  "request_id": "req_001",
  "text": "भारत की संस्कृति बहुत समृद्ध और विविधतापूर्ण है...",
  "input_tokens": 8,
  "output_tokens": 112,
  "latency_ms": 720,
  "tokens_per_second": 5.5
}
```

---

## 28.3 Streaming Endpoint

```http
POST /generate/stream
```

Streaming response:

```text
data: {"token": "भारत", "index": 1}
data: {"token": "की", "index": 2}
data: {"token": "संस्कृति", "index": 3}
data: {"done": true, "latency_ms": 900}
```

---

## 28.4 Batch Endpoint

```http
POST /generate/batch
```

Request:

```json
{
  "prompts": [
    "हिंदी भाषा का महत्व बताइए।",
    "जल संरक्षण पर छोटा अनुच्छेद लिखिए।"
  ],
  "generation_config": {
    "max_new_tokens": 150,
    "temperature": 0.7
  }
}
```

---

# 29. Streamlit Testing App

## 29.1 Streamlit App Features

| Feature | Purpose |
|---|---|
| Prompt box | Enter Hindi prompt |
| Model selector | Choose 25M, 50M, 80M, 150M |
| Quantization selector | Q4, Q5, Q8 |
| Mode selector | Conservative, creative, deterministic |
| Temperature slider | Control randomness |
| Max token slider | Control output length |
| Output panel | Show generated Hindi |
| Metrics panel | Show latency and speed |
| Judge button | Send output to OpenAI judge |
| Save button | Save test result |

---

## 29.2 Streamlit Flow

```text
User enters prompt
  ↓
Select generation settings
  ↓
Call Raspberry Pi model server
  ↓
Display generated Hindi
  ↓
Show latency and tokens/sec
  ↓
Optional OpenAI judge
  ↓
Save result as JSONL
```

---

## 29.3 Test Result Format

```json
{
  "test_id": "test_000001",
  "device": "raspberry_pi_8gb",
  "model": "hindi-slm-edge-50m-32k",
  "quantization": "Q4_K_M",
  "prompt": "भारत की संस्कृति पर पाँच वाक्य लिखिए।",
  "output": "...",
  "input_tokens": 8,
  "output_tokens": 112,
  "time_to_first_token_ms": 850,
  "tokens_per_second": 5.2,
  "peak_ram_mb": 980,
  "temperature_c": 68,
  "judge_score": 4.1
}
```

---

# 30. Raspberry Pi Benchmark Plan

## 30.1 Models to Benchmark

| Model | Quantization | Context | Purpose |
|---|---|---:|---|
| 25M | Q8 | 512 | Quality reference |
| 25M | Q4 | 512 | Fastest |
| 50M | Q8 | 512 | Better quality |
| 50M | Q5 | 512 | Balanced |
| 50M | Q4 | 512 | Best edge practical |
| 80M | Q5 | 512 | Strong edge test |
| 80M | Q4 | 512 | Strong compressed test |
| 150M | Q4 | 512 | Quality stress test |

---

## 30.2 Benchmark Prompts

```text
भारत की संस्कृति पर पाँच वाक्य लिखिए।

जल संरक्षण क्यों आवश्यक है?

कक्षा 5 के विद्यार्थी के लिए सूर्य के बारे में सरल भाषा में लिखिए।

दो मित्रों के बीच पुस्तकालय पर संवाद लिखिए।

नीचे दिए गए वाक्य को शुद्ध हिंदी में लिखिए:
मैं स्कूल जाता है।

स्वच्छता पर बच्चों के लिए एक छोटी कहानी लिखिए।

कृषि में जल प्रबंधन का महत्व समझाइए।
```

---

## 30.3 Benchmark Output Format

```json
{
  "device": "raspberry_pi_8gb",
  "model": "hindi-slm-edge-50m-32k",
  "quantization": "Q4_K_M",
  "context_length": 512,
  "prompt_id": "p001",
  "input_tokens": 14,
  "output_tokens": 100,
  "time_to_first_token_ms": 850,
  "tokens_per_second": 5.2,
  "peak_ram_mb": 980,
  "cpu_percent": 380,
  "temperature_c": 68,
  "quality_score": 4.1
}
```

Note:

```text
cpu_percent = 380 can mean 3.8 CPU cores are heavily used.
```

---

# 31. Deployment Folder Structure

```text
deployment/
  raspberry_pi/
    gguf_models/
      hindi-slm-edge-50m-32k-q4_k_m.gguf
      hindi-slm-edge-50m-32k-q5_k_m.gguf
      hindi-slm-edge-50m-32k-q8_0.gguf

    llama_cpp/
      build_instructions.md
      run_cli.sh
      run_server.sh

    config/
      inference_config.yaml

    benchmark/
      benchmark_prompts.jsonl
      benchmark_results.json
      run_benchmark.py

  streamlit_app/
    app.py
    api_client.py
    config.yaml
    requirements.txt

  api_wrapper/
    main.py
    schemas.py
    metrics.py
    requirements.txt

  README.md
```

---

# 32. Inference Observability

## 32.1 Runtime Metrics

| Metric | Why |
|---|---|
| request_count | Track usage |
| error_count | Track failures |
| p50_latency_ms | Normal response time |
| p95_latency_ms | Slow response cases |
| input_tokens | Prompt size |
| output_tokens | Response size |
| tokens_per_second | Speed |
| peak_ram_mb | Memory pressure |
| cpu_percent | CPU load |
| temperature_c | Thermal health |
| hindi_script_ratio | Hindi quality check |
| repetition_rate | Degeneration check |

---

## 32.2 Runtime Log Format

```json
{
  "request_id": "req_001",
  "timestamp": "2026-05-24T10:00:00+05:30",
  "device": "raspberry_pi_8gb",
  "model_name": "hindi-slm-edge-50m-32k",
  "quantization": "Q4_K_M",
  "input_tokens": 12,
  "output_tokens": 100,
  "latency_ms": 850,
  "tokens_per_second": 5.2,
  "temperature": 0.7,
  "top_p": 0.9,
  "status": "success"
}
```

---

# 33. Risk Register

| Risk | Impact | Mitigation |
|---|---|---|
| Model too small | Poor Hindi quality | Train 50M and 80M variants |
| Model too large | Slow Pi inference | Quantize and benchmark |
| 32k vocab increases compute | Slightly slower output head | Keep hidden size/layers controlled |
| Long context uses RAM | Pi slowdown/crash | Use 512 context first |
| Python inference too slow | Bad UX | Use llama.cpp |
| Quantization reduces quality | Poor output | Benchmark Q4, Q5, Q8 |
| Repetition | Bad generation | Tune data and repetition penalty |
| Bad tokenizer | Poor Hindi output | Run tokenizer bake-off |
| Overfitting | Poor generalization | Use validation and test split |
| Thermal throttling | Slower generation | Monitor temperature, use cooling |

---

# 34. Final Recommended Design

## 34.1 Primary Edge MVP

```yaml
model_name: hindi-slm-edge-50m-32k
vocab_size: 32000
hidden_size: 384
num_hidden_layers: 8
num_attention_heads: 6
num_key_value_heads: 2
head_dim: 64
intermediate_size: 1024
max_position_embeddings: 512
activation: swiglu
normalization: rmsnorm
position_embedding: rope
tie_word_embeddings: true

training_tokens: 200M
training_precision: bf16_or_fp16
deployment_format: GGUF
target_quantization:
  - Q4_K_M
  - Q5_K_M
  - Q8_0
runtime: llama.cpp
target_device: raspberry_pi_8gb
```

---

## 34.2 Secondary Strong Edge Model

```yaml
model_name: hindi-slm-edge-80m-32k
vocab_size: 32000
hidden_size: 512
num_hidden_layers: 8
num_attention_heads: 8
num_key_value_heads: 2
head_dim: 64
intermediate_size: 1536
max_position_embeddings: 512
activation: swiglu
normalization: rmsnorm
position_embedding: rope
tie_word_embeddings: true

training_tokens: 300M_to_500M
deployment_format: GGUF
target_quantization:
  - Q4_K_M
  - Q5_K_M
runtime: llama.cpp
target_device: raspberry_pi_8gb
```

---

## 34.3 Quality Baseline Model

```yaml
model_name: hindi-slm-quality-150m-32k
vocab_size: 32000
hidden_size: 512
num_hidden_layers: 16
num_attention_heads: 8
num_key_value_heads: 2
head_dim: 64
intermediate_size: 2048
max_position_embeddings: 1024
activation: swiglu
normalization: rmsnorm
position_embedding: rope
tie_word_embeddings: true

training_tokens: 500M_to_1B
deployment_format: GGUF_optional
target_quantization:
  - Q4_K_M
runtime: laptop_gpu_or_server
purpose: quality_baseline_and_teacher_model
```

---

# 35. Implementation Sequence

## 35.1 Training Sequence

```text
1. Finalize 32k Hindi tokenizer.
2. Freeze tokenizer.
3. Prepare tokenized dataset.
4. Train 25M smoke model.
5. Validate training pipeline.
6. Convert 25M model to GGUF.
7. Test 25M model on Raspberry Pi.
8. Train 50M edge MVP model.
9. Validate 50M model.
10. Quantize 50M model to Q4, Q5, Q8.
11. Benchmark 50M model on Raspberry Pi.
12. Train 80M model if 50M quality is insufficient.
13. Train 150M quality model for comparison and distillation.
14. Use OpenAI judge and human review for output validation.
15. Select final edge model.
```

---

## 35.2 Deployment Sequence

```text
1. Build llama.cpp on Raspberry Pi.
2. Copy GGUF model to Pi.
3. Run CLI inference test.
4. Run benchmark prompts.
5. Start llama.cpp server.
6. Connect Streamlit app from laptop.
7. Measure latency, RAM, CPU, and temperature.
8. Compare Q4, Q5, and Q8.
9. Select production quantization.
10. Package run scripts and documentation.
```

---

# 36. MVP Success Criteria

The edge-first Hindi SLM MVP is successful if:

1. 32k tokenizer is trained and frozen.
2. 25M smoke model trains successfully.
3. 50M edge model trains successfully.
4. Model generates coherent Hindi.
5. OpenAI judge score is acceptable.
6. Model converts to GGUF.
7. Q4/Q5/Q8 quantized models are created.
8. Model runs on Raspberry Pi 8GB.
9. Pi inference does not crash.
10. Tokens/sec is acceptable for local usage.
11. RAM remains within safe limits.
12. Streamlit app can test the Pi-hosted model.
13. Benchmark report is generated.
14. Best edge model is selected using quality-speed-memory score.

---

# 37. Final Recommendation

Use 32k vocabulary.

Use this as the main model:

```yaml
hindi_slm_primary_edge_model:
  name: hindi-slm-edge-50m-32k
  vocab_size: 32000
  hidden_size: 384
  layers: 8
  context_length: 512
  target_device: raspberry_pi_8gb
  runtime: llama.cpp
  format: GGUF
  quantization: Q4_K_M_or_Q5_K_M
```

Also build:

```yaml
hindi_slm_comparison_models:
  smoke_model: hindi-slm-edge-25m-32k
  strong_edge_model: hindi-slm-edge-80m-32k
  quality_teacher_model: hindi-slm-quality-150m-32k
```

The final operating principle is:

```text
32k vocab is feasible.
50M–80M is the best Raspberry Pi target.
512 context is the safest edge context.
GGUF + llama.cpp is the best first deployment path.
Q4/Q5 quantization should be benchmarked.
Quality must be measured together with speed and memory.
```

This design gives you a realistic path toward a powerful, compact Hindi SLM that can run on Raspberry Pi 8GB and similar CPU-based edge devices.