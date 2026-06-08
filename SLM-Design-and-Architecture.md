# Intelligent SLM Factory Design

## 1. Purpose

The Intelligent SLM Factory is a local-first system that builds a Small Language Model from scratch according to available hardware capacity.

The factory should be able to:

- Detect system capacity.
- Decide the feasible SLM architecture.
- Download the required dataset locally.
- Prepare and tokenize the dataset in a highly parallelized way.
- Train the model from scratch.
- Handle out-of-memory failures automatically.
- Evaluate the trained model.
- Export the model for edge inference.
- Generate all configuration files and reports.

Primary target use case:

```text
Build a Hindi SLM from scratch that can eventually run on Raspberry Pi 8GB.
```

---

# 2. Core Principles

## 2.1 Local-First Training

Training should never depend on a live remote dataset stream.

The dataset can be downloaded from Hugging Face or any other source, but the training process must always start from local files.

```text
Remote dataset source
        |
        v
Local raw dataset
        |
        v
Local cleaned/tokenized dataset
        |
        v
Training
```

Hard rule:

```text
The training stage must not call Hugging Face directly.
The training stage must read only from a registered local tokenized dataset.
```

---

## 2.2 Training From Scratch Only

The factory is not for fine-tuning an existing model.

In scope:

- Tokenizer loading from the approved Hugging Face tokenizer repository.
- Optional tokenizer retraining only for future tokenizer versions.
- Model architecture generation.
- Model weight initialization from scratch.
- Pretraining from local tokenized corpus.
- Evaluation.
- Quantization.
- Edge export.

Out of scope for MVP:

- LoRA.
- QLoRA.
- Fine-tuning.
- Instruction tuning.
- RLHF.
- DPO.
- Chat alignment.
- Human preference optimization.

---

## 2.3 Math-Led, Agent-Explained

The model shape should not be guessed by an LLM agent.

Architecture sizing must be calculated by deterministic tools.

Agents should:

- Call tools.
- Read outputs.
- Explain decisions.
- Validate configuration.
- Recover from errors.
- Generate reports.

Agents should not:

- Guess parameter count.
- Guess memory size.
- Directly train the model.
- Directly manipulate training data without tools.

---

## 2.4 Tokenized Dataset Is the Primary Training Artifact

The factory does not need to create cleaned Parquet by default.

Parquet can be optional for audit and inspection, but the main reusable training artifact should be the tokenized dataset.

Recommended data flow:

```text
Local raw dataset
        |
        v
Batch cleaning
        |
        v
Parallel tokenization
        |
        v
Local tokenized dataset
        |
        v
Training
```

---

# 3. High-Level Factory Architecture

```text
+--------------------------------------------------------------------------------------+
|                         Intelligent SLM Factory Orchestrator                          |
|--------------------------------------------------------------------------------------|
| User Intent:                                                                          |
|   "Build Hindi SLM for Raspberry Pi 8GB"                                             |
+------------------------------------------+-------------------------------------------+
                                           |
                                           v
+--------------------------------------------------------------------------------------+
| 1. SYSTEM PROFILING STAGE                                                             |
|--------------------------------------------------------------------------------------|
| Agent: Hardware & Math Planner                                                        |
| Tools:                                                                                |
|   - hw_profiler.py                                                                    |
|   - disk_profiler.py                                                                  |
|   - python_env_profiler.py                                                            |
| Output:                                                                               |
|   - system_profile.yaml                                                               |
|   - system_report.md                                                                  |
+------------------------------------------+-------------------------------------------+
                                           |
                                           v
+--------------------------------------------------------------------------------------+
| 2. ARCHITECTURE DEDUCTION STAGE                                                       |
|--------------------------------------------------------------------------------------|
| Agent: SLM Architecture Planner                                                       |
| Tools:                                                                                |
|   - nas_calculator.py                                                                 |
|   - parameter_counter.py                                                              |
|   - memory_estimator.py                                                               |
|   - kv_cache_estimator.py                                                             |
| Output:                                                                               |
|   - optimal_model_schema.yaml                                                         |
|   - model_size_breakdown.md                                                           |
|   - architecture_decision_report.md                                                   |
+------------------------------------------+-------------------------------------------+
                                           |
                                           v
+--------------------------------------------------------------------------------------+
| 3. LOCAL DATA ACQUISITION STAGE                                                       |
|--------------------------------------------------------------------------------------|
| Agent: Data Acquisition Agent                                                         |
| Tools:                                                                                |
|   - hf_downloader.py                                                                  |
|   - download_manifest_writer.py                                                       |
|   - checksum_validator.py                                                             |
| Output:                                                                               |
|   - local raw dataset                                                                 |
|   - raw_dataset_manifest.json                                                         |
+------------------------------------------+-------------------------------------------+
                                           |
                                           v
+--------------------------------------------------------------------------------------+
| 4. TOKENIZER TRAINING STAGE                                                           |
|--------------------------------------------------------------------------------------|
| Agent: Tokenizer Planner                                                              |
| Tools:                                                                                |
|   - tokenizer_corpus_sampler.py                                                       |
|   - tokenizer_trainer.py                                                              |
|   - tokenizer_validator.py                                                            |
| Output:                                                                               |
|   - tokenizer.json                                                                    |
|   - tokenizer_config.json                                                             |
|   - tokenizer_report.md                                                               |
+------------------------------------------+-------------------------------------------+
                                           |
                                           v
+--------------------------------------------------------------------------------------+
| 5. DATA CLEANING AND PARALLEL TOKENIZATION STAGE                                      |
|--------------------------------------------------------------------------------------|
| Agent: Data Quality Inspector                                                         |
| Tools:                                                                                |
|   - raw_dataset_loader.py                                                             |
|   - hindi_text_cleaner.py                                                             |
|   - language_filter.py                                                                |
|   - deduplicator.py                                                                   |
|   - parallel_tokenizer.py                                                             |
|   - tokenized_dataset_writer.py                                                       |
| Output:                                                                               |
|   - local tokenized train dataset                                                     |
|   - local tokenized validation dataset                                                |
|   - local tokenized test dataset                                                      |
|   - tokenized_dataset_manifest.json                                                   |
|   - data_quality_report.md                                                            |
+------------------------------------------+-------------------------------------------+
                                           |
                                           v
+--------------------------------------------------------------------------------------+
| 6. ADAPTIVE TRAINING STAGE                                                            |
|--------------------------------------------------------------------------------------|
| Agent: Training Orchestrator                                                          |
| Tools:                                                                                |
|   - trainer.py                                                                        |
|   - accelerate_launcher.py                                                            |
|   - checkpoint_manager.py                                                             |
|   - metrics_logger.py                                                                 |
|   - oom_recovery.py                                                                   |
| Output:                                                                               |
|   - checkpoints                                                                       |
|   - training logs                                                                     |
|   - training_report.md                                                                |
+------------------------------------------+-------------------------------------------+
                                           |
                                           v
+--------------------------------------------------------------------------------------+
| 7. EVALUATION STAGE                                                                   |
|--------------------------------------------------------------------------------------|
| Agent: Hindi Evaluation Agent                                                         |
| Tools:                                                                                |
|   - eval_perplexity.py                                                                |
|   - eval_hindi_prompts.py                                                             |
|   - eval_repetition.py                                                                |
|   - eval_script_quality.py                                                            |
| Output:                                                                               |
|   - evaluation_results.json                                                           |
|   - evaluation_report.md                                                              |
|   - sample_generations.md                                                             |
+------------------------------------------+-------------------------------------------+
                                           |
                                           v
+--------------------------------------------------------------------------------------+
| 8. EDGE EXPORT STAGE                                                                  |
|--------------------------------------------------------------------------------------|
| Agent: Quantization & Edge Packaging Agent                                            |
| Tools:                                                                                |
|   - hf_model_exporter.py                                                              |
|   - llama_cpp_converter.py                                                            |
|   - gguf_quantizer.py                                                                 |
|   - edge_memory_validator.py                                                          |
| Output:                                                                               |
|   - Hugging Face model folder                                                         |
|   - GGUF model                                                                        |
|   - quantized GGUF model                                                              |
|   - edge_deployment_report.md                                                         |
+--------------------------------------------------------------------------------------+
```

---

# 4. Factory State Machine

The orchestrator should maintain the complete state of the SLM build.

```yaml
states:
  - INIT
  - USER_INTENT_CAPTURED
  - SYSTEM_PROFILED
  - ARCHITECTURE_PLANNED
  - RAW_DATA_DOWNLOADED
  - TOKENIZER_TRAINED
  - DATA_TOKENIZED
  - TRAINING_STARTED
  - TRAINING_FAILED_RECOVERABLE
  - TRAINING_FAILED_NON_RECOVERABLE
  - TRAINING_COMPLETED
  - MODEL_EVALUATED
  - MODEL_EXPORTED
  - FACTORY_COMPLETED
```

Each state transition should be logged.

```json
{
  "timestamp": "2026-06-07T10:00:00Z",
  "state": "ARCHITECTURE_PLANNED",
  "artifact": "optimal_model_schema.yaml",
  "decision": "Selected 10-layer 512-hidden GQA model for Raspberry Pi 8GB target"
}
```

---

# 5. User Intent Configuration

The user intent should be captured in a YAML file.

File:

```text
configs/user_intent.yaml
```

Example:

```yaml
intent:
  language: "Hindi"
  training_mode: "from_scratch"
  target_device: "raspberry_pi_8gb"
  model_goal: "small_cpu_friendly_language_model"

constraints:
  max_download_size_gb: 20
  local_training_only: true
  allow_remote_streaming: false
  allow_finetuning: false
  allow_lora: false
  allow_qlora: false

preferred_output:
  export_huggingface_model: true
  export_gguf: true
  quantization:
    primary: "Q4_K_M"
    optional:
      - "Q5_K_M"

reporting:
  generate_markdown_reports: true
  generate_yaml_configs: true
  generate_factory_trace: true
```

---

# 6. Stage 1: System Profiling

## 6.1 Purpose

The system profiling stage detects the machine capacity and classifies the training environment.

It should check:

- Operating system.
- Python version.
- CPU model.
- CPU cores.
- RAM.
- GPU availability.
- VRAM.
- CUDA availability.
- Disk capacity.
- Disk write speed.
- Installed package versions.

---

## 6.2 Tools

```text
hw_profiler.py
disk_profiler.py
python_env_profiler.py
```

---

## 6.3 Output

File:

```text
configs/system_profile.yaml
```

Example:

```yaml
system:
  os: "linux"
  python_version: "3.11"
  cpu_model: "detected_cpu"
  physical_cores: 8
  logical_cores: 16
  total_ram_gb: 32
  available_ram_gb: 24
  disk_free_gb: 250

gpu:
  available: true
  name: "detected_gpu"
  vram_gb: 8
  cuda_available: true
  cuda_version: "detected_cuda_version"

training_tier:
  tier_name: "local_gpu_small"
  max_recommended_params_million: 150
  recommended_context_length: 512
  max_context_length: 1024
  gradient_checkpointing_required: true
  recommended_precision: "bf16_or_fp16"
```

---

# 7. Stage 2: Architecture Deduction

## 7.1 Purpose

The architecture deduction stage calculates the best model shape based on:

- Available RAM.
- Available VRAM.
- Target inference device.
- Target context length.
- Tokenizer vocabulary size.
- Training feasibility.
- KV cache memory.
- Quantized model size.

---

## 7.2 Tools

```text
nas_calculator.py
parameter_counter.py
memory_estimator.py
kv_cache_estimator.py
```

The name `nas_calculator.py` does not mean full neural architecture search.

It means deterministic architecture sizing.

---

## 7.3 Architecture Variables

```text
V = vocabulary size
H = hidden size
L = number of transformer layers
A = number of attention heads
K = number of key/value heads
D = head dimension
I = intermediate size
S = context length
```

Where:

```text
D = H / A
```

---

## 7.4 Decoder-Only Transformer Design

Recommended base architecture:

```yaml
architecture:
  type: "decoder_only_transformer"
  attention: "grouped_query_attention"
  positional_encoding: "rope"
  normalization: "rmsnorm"
  mlp: "swiglu"
  activation: "silu"
  tie_word_embeddings: true
```

---

## 7.5 Parameter Calculation

Embedding parameters:

```text
embedding_params = V * H
```

If embeddings are tied:

```text
lm_head_params = 0
```

If embeddings are not tied:

```text
lm_head_params = V * H
```

Attention parameters for GQA:

```text
head_dim = H / A

q_params = H * H
k_params = H * (K * head_dim)
v_params = H * (K * head_dim)
o_params = H * H

attention_params_per_layer = q_params + k_params + v_params + o_params
```

MLP parameters for SwiGLU:

```text
mlp_params_per_layer = 3 * H * I
```

RMSNorm parameters:

```text
norm_params_per_layer = 2 * H
```

Total block parameters:

```text
block_params_per_layer =
  attention_params_per_layer
  + mlp_params_per_layer
  + norm_params_per_layer
```

Total model parameters:

```text
total_params =
  embedding_params
  + L * block_params_per_layer
  + lm_head_params
```

---

## 7.6 KV Cache Calculation

KV cache matters during inference, especially on Raspberry Pi.

Formula:

```text
kv_cache_bytes =
  2 * L * S * K * head_dim * bytes_per_element
```

Where:

```text
2 = key cache + value cache
L = number of layers
S = context length
K = number of key/value heads
head_dim = hidden_size / attention_heads
bytes_per_element = 2 for fp16
```

GQA reduces KV cache size because it reduces the number of key/value heads.

---

## 7.7 Recommended Model Tiers

| Tier | Params | Hidden Size | Layers | Heads | KV Heads | Context | Use Case |
|---|---:|---:|---:|---:|---:|---:|---|
| nano | 15M-35M | 256-384 | 6-8 | 4-6 | 2 | 256-512 | Very small CPU test |
| micro | 40M-80M | 512 | 8-10 | 8 | 2 | 512 | Raspberry Pi experiment |
| small | 90M-160M | 512-768 | 10-14 | 8-12 | 2-4 | 512-1024 | Stronger local Hindi model |
| medium-local | 180M-300M | 768-1024 | 14-18 | 12-16 | 4 | 1024 | Good GPU laptop |

---

## 7.8 Recommended MVP Architecture

For the first Hindi SLM Factory version:

```yaml
model:
  architecture: "decoder_only_transformer"
  training_mode: "from_scratch"
  language: "Hindi"

tokenizer:
  vocab_size: 32000

transformer:
  hidden_size: 512
  num_layers: 10
  num_attention_heads: 8
  num_key_value_heads: 2
  head_dim: 64
  intermediate_size: 1536
  max_position_embeddings: 512

attention:
  type: "grouped_query_attention"
  rope: true

mlp:
  type: "swiglu"
  activation: "silu"

normalization:
  type: "rmsnorm"
  epsilon: 0.000001

regularization:
  dropout: 0.0
  attention_dropout: 0.0

embeddings:
  tie_word_embeddings: true
```

---

## 7.9 Expected Benefits of This Shape

```text
- Small enough for local training experiments.
- 32k vocabulary is suitable for Hindi tokenizer experiments.
- GQA keeps KV cache smaller.
- 512 context length keeps training memory manageable.
- Tied embeddings reduce total parameter count.
- Q4_K_M GGUF should be realistic for Raspberry Pi 8GB inference.
```

---

# 8. Stage 3: Local Data Acquisition

## 8.1 Purpose

Download the required dataset locally and register it before any cleaning or tokenization.

The factory should not stream the dataset during training.

---

## 8.2 Tools

```text
hf_downloader.py
download_manifest_writer.py
checksum_validator.py
```

---

## 8.3 Download Policy

```yaml
download_policy:
  mode: "local_download_only"
  streaming_allowed: false
  max_download_size_gb: 20
  resume_download: true
  verify_files_after_download: true
  allow_training_without_local_data: false
```

---

## 8.4 Raw Data Storage

```text
data/
  raw/
    huggingface/
      ai4bharat_sangraha/
        verified_hin/
          snapshot_v001/
            files...
            dataset_info.json
            download_manifest.json
```

---

## 8.5 Raw Dataset Manifest

File:

```text
data/manifests/raw_dataset_manifest.json
```

Example:

```json
{
  "dataset_name": "ai4bharat/sangraha",
  "subset": "verified/hin",
  "split": "train",
  "download_mode": "local_download_only",
  "streaming_allowed": false,
  "max_download_size_gb": 20,
  "local_path": "data/raw/huggingface/ai4bharat_sangraha/verified_hin/snapshot_v001",
  "download_completed": true,
  "checksum_validation_completed": true
}
```

---

# 9. Stage 4: Tokenizer Acquisition, Freezing, and Validation

## 9.1 Purpose

Use the approved Hindi tokenizer as the fixed tokenizer for the SLM factory.

Approved tokenizer:

```text
vaibhavmaurya/hindi-slm-tokenizer-v001
```

The model is still trained from scratch. Using an already published tokenizer does not mean using pretrained model weights. The tokenizer only defines how text is converted into token IDs.

The tokenizer must be downloaded locally, validated, frozen, and reused consistently across data tokenization, model configuration, training, evaluation, and export.

Hard rule:

```text
The training stage must not dynamically change or retrain the tokenizer.
The tokenizer version must be fixed before the tokenized dataset is created.
```

---

## 9.2 Tools

```text
tokenizer_downloader.py
tokenizer_validator.py
tokenizer_registry.py
tokenizer_reporter.py
```

Optional future tools:

```text
tokenizer_corpus_sampler.py
tokenizer_trainer.py
```

These optional tools should be used only when creating a future tokenizer version such as `hindi-slm-tokenizer-v002`.

---

## 9.3 Tokenizer Source Configuration

```yaml
tokenizer_source:
  provider: "huggingface"
  repo_id: "vaibhavmaurya/hindi-slm-tokenizer-v001"
  revision: "main"
  download_mode: "local_download_only"
  use_fast_tokenizer: true
  trust_remote_code: false
```

Recommended local path:

```yaml
tokenizer:
  name: "hindi-slm-tokenizer-v001"
  source_repo: "vaibhavmaurya/hindi-slm-tokenizer-v001"
  local_path: "artifacts/tokenizer/hindi-slm-tokenizer-v001"
  frozen: true
```

---

## 9.4 Tokenizer Design Assumption

The factory should expect the tokenizer to be a Hindi-focused tokenizer with approximately 32k vocabulary.

```yaml
tokenizer_assumption:
  vocab_size: 32000
  language: "Hindi"
  script: "Devanagari"
  use_case: "from_scratch_hindi_slm_pretraining"
```

If the downloaded tokenizer has a different vocabulary size, the architecture calculator must use the actual tokenizer vocabulary size instead of assuming 32000.

Hard rule:

```text
The model embedding size must match the actual tokenizer vocabulary size.
```

---

## 9.5 Special Tokens

The tokenizer validator must confirm the availability of required special tokens.

```yaml
required_special_tokens:
  pad_token: "<pad>"
  bos_token: "<bos>"
  eos_token: "<eos>"
  unk_token: "<unk>"
```

If the tokenizer uses different token strings, the factory should not silently override them. It should read the tokenizer metadata and write the actual values into `tokenizer_config.yaml`.

---

## 9.6 Tokenizer Artifacts

```text
artifacts/
  tokenizer/
    hindi-slm-tokenizer-v001/
      tokenizer.json
      tokenizer_config.json
      special_tokens_map.json
      tokenizer_registry.json
      tokenizer_report.md
```

---

## 9.7 Tokenizer Registry

File:

```text
configs/tokenizer_config.yaml
```

Example:

```yaml
tokenizer:
  name: "hindi-slm-tokenizer-v001"
  provider: "huggingface"
  repo_id: "vaibhavmaurya/hindi-slm-tokenizer-v001"
  revision: "main"
  local_path: "artifacts/tokenizer/hindi-slm-tokenizer-v001"
  frozen: true
  use_fast_tokenizer: true

vocabulary:
  vocab_size: 32000
  use_actual_vocab_size_from_tokenizer: true

special_tokens:
  pad_token: "<pad>"
  bos_token: "<bos>"
  eos_token: "<eos>"
  unk_token: "<unk>"

training_contract:
  tokenizer_can_be_changed_after_tokenization: false
  model_embedding_size_must_match_vocab_size: true
```

---

## 9.8 Tokenizer Validation

The tokenizer should be validated for:

- Actual vocabulary size.
- Required special tokens.
- Unknown token rate.
- Devanagari character handling.
- Hindi sentence compression ratio.
- Average tokens per sentence.
- Decode correctness.
- Whitespace handling.
- Mixed Hindi-English handling.

Example validation output:

```yaml
tokenizer_validation:
  repo_id: "vaibhavmaurya/hindi-slm-tokenizer-v001"
  local_path: "artifacts/tokenizer/hindi-slm-tokenizer-v001"
  vocab_size: 32000
  unk_token_rate: 0.001
  average_tokens_per_sentence: 18.5
  devanagari_coverage: 0.995
  decode_roundtrip_passed: true
  special_tokens_valid: true
  tokenizer_frozen: true
```

---

# 10. Stage 5: Data Cleaning and Parallel Tokenization

## 10.1 Purpose

Prepare the final local tokenized dataset used for training.

This is one of the most important stages of the factory.

The factory should:

- Read local raw files.
- Clean text batch-wise.
- Validate Hindi quality.
- Remove noise.
- Deduplicate records.
- Tokenize in parallel.
- Save tokenized shards locally.
- Generate a manifest.

---

## 10.2 Tools

```text
raw_dataset_loader.py
hindi_text_cleaner.py
language_filter.py
deduplicator.py
parallel_tokenizer.py
tokenized_dataset_writer.py
dataset_manifest_writer.py
```

---

## 10.3 Cleaned Parquet Policy

Cleaned Parquet is optional, not mandatory.

```yaml
cleaned_parquet_layer:
  enabled: false
  reason: "Parquet is not mandatory for SLM pretraining. Tokenized dataset is the primary reusable training artifact."
  enable_when:
    - "need_data_quality_audit"
    - "need_sql_style_inspection"
    - "need_reuse_for_multiple_tokenizers"
    - "need_manual_sampling"
```

---

## 10.4 Cleaning Rules

```yaml
cleaning:
  unicode_normalization: "NFKC"
  normalize_whitespace: true
  remove_empty_text: true
  remove_too_short_text: true
  min_chars: 50
  max_chars: 8000
  devanagari_ratio_min: 0.60
  remove_duplicate_exact: true
  remove_duplicate_near: true
  remove_url_heavy_records: true
  remove_code_heavy_records: true
  remove_table_noise: true
  remove_html_tags: true
  remove_control_characters: true
```

---

## 10.5 Parallel Tokenization

Tokenization should be highly parallelized.

```yaml
parallel_tokenization:
  enabled: true
  num_proc: "auto"
  batch_size: 1000
  sequence_length: 512
  pack_sequences: true
  add_eos_token: true
  remove_original_text_after_tokenization: true
```

---

## 10.6 Tokenized Storage Format

Recommended MVP format:

```yaml
tokenized_storage:
  format: "huggingface_arrow"
  save_to_disk: true
```

Recommended future optimization:

```yaml
future_tokenized_storage:
  format: "bin_idx_or_memmap"
  reason: "Useful for very fast GPT-style pretraining dataloaders"
```

---

## 10.7 Tokenized Dataset Directory

```text
data/
  tokenized/
    hindi-slm-tokenizer-v001/
      hindi_corpus_v001/
        train/
          data-00000-of-00064.arrow
          data-00001-of-00064.arrow
          dataset_info.json
          state.json

        validation/
          data-00000-of-00001.arrow
          dataset_info.json
          state.json

        test/
          data-00000-of-00001.arrow
          dataset_info.json
          state.json
```

---

## 10.8 Tokenized Dataset Manifest

File:

```text
data/manifests/tokenized_dataset_manifest.json
```

Example:

```json
{
  "dataset_version": "hindi_corpus_v001",
  "tokenizer_version": "hindi-slm-tokenizer-v001",
  "source_manifest": "data/manifests/raw_dataset_manifest.json",
  "format": "huggingface_arrow",
  "sequence_length": 512,
  "pack_sequences": true,
  "train_path": "data/tokenized/hindi-slm-tokenizer-v001/hindi_corpus_v001/train",
  "validation_path": "data/tokenized/hindi-slm-tokenizer-v001/hindi_corpus_v001/validation",
  "test_path": "data/tokenized/hindi-slm-tokenizer-v001/hindi_corpus_v001/test",
  "training_allowed": true
}
```

---

# 11. Stage 6: Adaptive Training

## 11.1 Purpose

Train the SLM from scratch using the local tokenized dataset.

The training stage should be adaptive. If the system runs out of memory, the agent should inspect the error and adjust the training configuration.

---

## 11.2 Tools

```text
trainer.py
accelerate_launcher.py
checkpoint_manager.py
metrics_logger.py
oom_recovery.py
```

---

## 11.3 Training Data Contract

The trainer must read only from:

```text
data/manifests/tokenized_dataset_manifest.json
```

The trainer must not read from:

```text
- Hugging Face remote dataset
- internet stream
- raw text directly
- unregistered local files
```

---

## 11.4 Training Configuration

File:

```text
configs/training_config.yaml
```

Example:

```yaml
training:
  mode: "from_scratch"
  framework: "pytorch_transformers_accelerate"

model_config:
  path: "configs/optimal_model_schema.yaml"

tokenizer:
  repo_id: "vaibhavmaurya/hindi-slm-tokenizer-v001"
  path: "artifacts/tokenizer/hindi-slm-tokenizer-v001"
  frozen: true

training_data:
  source_type: "local_tokenized_dataset"
  dataset_manifest: "data/manifests/tokenized_dataset_manifest.json"
  train_path: "data/tokenized/hindi-slm-tokenizer-v001/hindi_corpus_v001/train"
  validation_path: "data/tokenized/hindi-slm-tokenizer-v001/hindi_corpus_v001/validation"

network_dependency:
  require_internet_for_training: false
  allow_huggingface_streaming: false
  allow_remote_dataset_loading: false

hyperparameters:
  precision: "bf16_or_fp16"
  max_steps: 50000
  per_device_train_batch_size: 2
  gradient_accumulation_steps: 16
  effective_batch_size: 32
  learning_rate: 0.0003
  weight_decay: 0.1
  warmup_steps: 1000
  lr_scheduler: "cosine"
  gradient_checkpointing: true
  max_grad_norm: 1.0

logging:
  logging_steps: 10
  eval_steps: 1000
  save_steps: 1000

checkpointing:
  output_dir: "artifacts/checkpoints/hindi_slm_v001"
  save_total_limit: 5
  resume_from_checkpoint: true

dataloader:
  num_workers: 2
  pin_memory: true
```

---

## 11.5 OOM Recovery Loop

```text
Training starts
        |
        v
OOM error detected?
        |
        +-- No
        |     |
        |     v
        |   Continue training
        |
        +-- Yes
              |
              v
        Capture stack trace
              |
              v
        OOM Recovery Agent reads:
          - stack trace
          - system profile
          - model schema
          - training config
          - last checkpoint
              |
              v
        Apply safe downgrade:
          1. reduce per-device batch size
          2. increase gradient accumulation
          3. enable gradient checkpointing
          4. reduce dataloader workers
          5. reduce context length
          6. reduce model tier only if absolutely required
              |
              v
        Save updated training_config.yaml
              |
              v
        Resume from latest checkpoint
```

---

## 11.6 OOM Retry Policy

```yaml
oom_retry_policy:
  enabled: true
  max_retries: 5
  retry_steps:
    - name: "reduce_batch_size"
      action: "per_device_train_batch_size = max(1, per_device_train_batch_size / 2)"

    - name: "enable_gradient_checkpointing"
      action: "gradient_checkpointing = true"

    - name: "reduce_dataloader_workers"
      action: "num_workers = max(0, num_workers - 1)"

    - name: "reduce_context_length"
      action: "sequence_length = sequence_length / 2"

    - name: "reduce_model_tier"
      action: "recalculate model with smaller hidden size or fewer layers"
```

---

# 12. Stage 7: Evaluation

## 12.1 Purpose

Evaluate whether the model learned useful Hindi language patterns.

Evaluation should not depend only on subjective manual reading.

It should include:

- Validation loss.
- Test loss.
- Perplexity.
- Hindi script quality.
- Repetition score.
- Basic completion quality.
- Tokenizer decode quality.
- Sample generations.

---

## 12.2 Tools

```text
eval_perplexity.py
eval_hindi_prompts.py
eval_repetition.py
eval_script_quality.py
eval_tokenizer_decode.py
```

---

## 12.3 Evaluation Metrics

```yaml
evaluation_metrics:
  loss:
    - validation_loss
    - test_loss

  language_modeling:
    - perplexity

  script_quality:
    - devanagari_ratio
    - non_hindi_noise_ratio

  generation_quality:
    - repetition_score
    - average_generation_length
    - eos_token_usage
    - prompt_completion_relevance

  tokenizer_quality:
    - decode_roundtrip_success
    - unknown_token_rate
```

---

## 12.4 Hindi Prompt Evaluation

Example prompts:

```yaml
test_prompts:
  - prompt: "भारत की राजधानी"
    expected_behavior: "Should complete naturally in Hindi."

  - prompt: "मैं आज स्कूल नहीं गया क्योंकि"
    expected_behavior: "Should continue with grammatically plausible Hindi."

  - prompt: "एक छोटे से गाँव में एक किसान रहता था"
    expected_behavior: "Should continue a simple Hindi story."

  - prompt: "तीन वाक्यों में बारिश के बारे में लिखिए।"
    expected_behavior: "Should produce around three Hindi sentences."

  - prompt: "स्वास्थ्य के लिए योग क्यों अच्छा है?"
    expected_behavior: "Should answer in simple Hindi."
```

---

## 12.5 Evaluation Output

```text
reports/
  evaluation_report.md

artifacts/
  evaluation/
    evaluation_results.json
    sample_generations.md
```

---

# 13. Stage 8: Edge Export

## 13.1 Purpose

Export the trained model into formats suitable for local and edge inference.

Primary export targets:

- Hugging Face model folder.
- Safetensors.
- GGUF.
- Quantized GGUF.

---

## 13.2 Tools

```text
hf_model_exporter.py
llama_cpp_converter.py
gguf_quantizer.py
edge_memory_validator.py
```

---

## 13.3 Export Flow

```text
Training checkpoint
        |
        v
Final Hugging Face model
        |
        v
Safetensors export
        |
        v
GGUF conversion
        |
        v
Q4_K_M quantization
        |
        v
Q5_K_M optional quantization
        |
        v
Raspberry Pi memory validation
```

---

## 13.4 Export Artifacts

```text
artifacts/
  huggingface_model/
    config.json
    model.safetensors
    tokenizer.json
    tokenizer_config.json
    special_tokens_map.json
    generation_config.json

  gguf/
    hindi-slm-v001-f16.gguf
    hindi-slm-v001-q4_k_m.gguf
    hindi-slm-v001-q5_k_m.gguf

  edge/
    edge_deployment_report.md
```

---

## 13.5 Edge Validation

The edge validator should estimate:

- Quantized model size.
- Runtime memory.
- KV cache memory.
- Prompt context memory.
- Safe context length.
- Expected tokens per second.
- Whether Raspberry Pi 8GB can run the model.

Example output:

```yaml
edge_validation:
  target_device: "raspberry_pi_8gb"
  quantization: "Q4_K_M"
  model_file: "artifacts/gguf/hindi-slm-v001-q4_k_m.gguf"
  estimated_model_size_gb: 0.12
  estimated_kv_cache_mb: 1.25
  recommended_context_length: 512
  max_context_length: 1024
  status: "pass"
```

---

# 14. Agent Design

## 14.1 Agent Registry

```yaml
agents:
  - name: "Hardware & Math Planner"
    responsibility:
      - profile system
      - classify hardware tier
      - trigger architecture calculator

  - name: "SLM Architecture Planner"
    responsibility:
      - calculate model shape
      - estimate parameters
      - estimate memory
      - generate architecture report

  - name: "Data Acquisition Agent"
    responsibility:
      - download dataset locally
      - validate local files
      - write raw dataset manifest

  - name: "Tokenizer Planner"
    responsibility:
      - prepare tokenizer training sample
      - train tokenizer
      - validate tokenizer

  - name: "Data Quality Inspector"
    responsibility:
      - clean local dataset
      - validate Hindi quality
      - run deduplication
      - tokenize in parallel
      - write tokenized dataset manifest

  - name: "Training Orchestrator"
    responsibility:
      - start training
      - monitor logs
      - recover from OOM
      - resume checkpoints

  - name: "Hindi Evaluation Agent"
    responsibility:
      - run evaluation
      - generate sample outputs
      - create evaluation report

  - name: "Quantization & Edge Packaging Agent"
    responsibility:
      - export Hugging Face model
      - convert to GGUF
      - quantize GGUF
      - validate edge readiness

  - name: "Report Agent"
    responsibility:
      - compile final factory report
      - summarize all decisions
      - list artifacts
```

---

# 15. Tool Design

## 15.1 Profiling Tools

```text
tools/profiling/hw_profiler.py
tools/profiling/disk_profiler.py
tools/profiling/python_env_profiler.py
```

Responsibilities:

- Detect CPU.
- Detect RAM.
- Detect GPU.
- Detect VRAM.
- Detect CUDA.
- Detect disk capacity.
- Detect installed Python packages.

---

## 15.2 Architecture Tools

```text
tools/architecture/nas_calculator.py
tools/architecture/parameter_counter.py
tools/architecture/memory_estimator.py
tools/architecture/kv_cache_estimator.py
```

Responsibilities:

- Calculate feasible model shapes.
- Estimate parameter count.
- Estimate training memory.
- Estimate inference memory.
- Estimate KV cache memory.
- Produce `optimal_model_schema.yaml`.

---

## 15.3 Data Tools

```text
tools/data/hf_downloader.py
tools/data/raw_dataset_loader.py
tools/data/hindi_text_cleaner.py
tools/data/language_filter.py
tools/data/deduplicator.py
tools/data/parallel_tokenizer.py
tools/data/tokenized_dataset_writer.py
tools/data/dataset_manifest_writer.py
```

Responsibilities:

- Download local dataset.
- Read local dataset.
- Clean text.
- Filter Hindi quality.
- Deduplicate text.
- Tokenize in parallel.
- Save tokenized dataset.
- Write manifest.

---

## 15.4 Tokenizer Tools

```text
tools/tokenizer/tokenizer_corpus_sampler.py
tools/tokenizer/tokenizer_trainer.py
tools/tokenizer/tokenizer_validator.py
```

Responsibilities:

- Create tokenizer training corpus sample.
- Train Hindi tokenizer.
- Validate tokenizer quality.
- Save tokenizer artifacts.

---

## 15.5 Training Tools

```text
tools/training/trainer.py
tools/training/accelerate_launcher.py
tools/training/checkpoint_manager.py
tools/training/metrics_logger.py
tools/training/oom_recovery.py
```

Responsibilities:

- Initialize model from scratch.
- Load local tokenized dataset.
- Train model.
- Save checkpoints.
- Log metrics.
- Recover from OOM.

---

## 15.6 Evaluation Tools

```text
tools/evaluation/eval_perplexity.py
tools/evaluation/eval_hindi_prompts.py
tools/evaluation/eval_repetition.py
tools/evaluation/eval_script_quality.py
tools/evaluation/eval_tokenizer_decode.py
```

Responsibilities:

- Calculate validation loss.
- Calculate perplexity.
- Generate Hindi text samples.
- Detect repetition.
- Validate script quality.
- Validate tokenizer decode behavior.

---

## 15.7 Export Tools

```text
tools/export/hf_model_exporter.py
tools/export/llama_cpp_converter.py
tools/export/gguf_quantizer.py
tools/export/edge_memory_validator.py
```

Responsibilities:

- Export Hugging Face model.
- Convert model to GGUF.
- Quantize GGUF.
- Validate target edge device memory.

---

# 16. Configuration Files

The factory should generate and maintain these configuration files.

```text
configs/
  user_intent.yaml
  system_profile.yaml
  optimal_model_schema.yaml
  data_plan.yaml
  tokenizer_config.yaml
  training_config.yaml
  evaluation_config.yaml
  export_config.yaml
```

---

## 16.1 `optimal_model_schema.yaml`

```yaml
model:
  name: "hindi-slm-v001"
  architecture: "decoder_only_transformer"
  training_mode: "from_scratch"
  language: "Hindi"

tokenizer:
  repo_id: "vaibhavmaurya/hindi-slm-tokenizer-v001"
  vocab_size: 32000
  tokenizer_path: "artifacts/tokenizer/hindi-slm-tokenizer-v001"
  frozen: true

transformer:
  hidden_size: 512
  num_layers: 10
  num_attention_heads: 8
  num_key_value_heads: 2
  head_dim: 64
  intermediate_size: 1536
  max_position_embeddings: 512

attention:
  type: "grouped_query_attention"
  rope: true

normalization:
  type: "rmsnorm"
  epsilon: 0.000001

mlp:
  type: "swiglu"
  activation: "silu"

embeddings:
  tie_word_embeddings: true

parameter_estimate:
  total_params_million: 68
  embedding_params_million: 16.38
  transformer_params_million: 51.5

target:
  training_tier: "local_gpu_small"
  inference_target: "raspberry_pi_8gb"
  quantization_target: "Q4_K_M"
```

---

## 16.2 `data_plan.yaml`

```yaml
data_source:
  provider: "huggingface"
  dataset_name: "ai4bharat/sangraha"
  subset: "verified/hin"
  split: "train"

download_policy:
  mode: "local_download_only"
  streaming_allowed: false
  max_download_size_gb: 20
  resume_download: true
  verify_files_after_download: true

raw_storage:
  keep_raw_download: true
  raw_dataset_dir: "data/raw/huggingface/ai4bharat_sangraha/verified_hin/snapshot_v001"

cleaning:
  unicode_normalization: "NFKC"
  normalize_whitespace: true
  min_chars: 50
  max_chars: 8000
  devanagari_ratio_min: 0.60
  remove_duplicates_exact: true
  remove_duplicates_near: true
  remove_url_heavy_records: true
  remove_code_heavy_records: true
  remove_table_noise: true

cleaned_text_storage:
  persist_cleaned_text: false
  optional_format_if_enabled: "jsonl.zst"

parquet_storage:
  enabled: false
  reason: "Not required by default. Tokenized dataset is the main training artifact."

tokenized_storage:
  enabled: true
  format: "huggingface_arrow"
  tokenized_dataset_dir: "data/tokenized/hindi-slm-tokenizer-v001/hindi_corpus_v001"
  save_to_disk: true

parallel_tokenization:
  enabled: true
  num_proc: "auto"
  batch_size: 1000
  sequence_length: 512
  pack_sequences: true
  add_eos_token: true
  remove_original_text_after_tokenization: true

splits:
  train: 0.98
  validation: 0.01
  test: 0.01
```

---

## 16.3 `training_config.yaml`

```yaml
training:
  mode: "from_scratch"
  framework: "pytorch_transformers_accelerate"
  seed: 42

model:
  config_path: "configs/optimal_model_schema.yaml"

tokenizer:
  repo_id: "vaibhavmaurya/hindi-slm-tokenizer-v001"
  path: "artifacts/tokenizer/hindi-slm-tokenizer-v001"
  frozen: true

training_data:
  source_type: "local_tokenized_dataset"
  dataset_manifest: "data/manifests/tokenized_dataset_manifest.json"

hyperparameters:
  precision: "bf16_or_fp16"
  max_steps: 50000
  per_device_train_batch_size: 2
  gradient_accumulation_steps: 16
  learning_rate: 0.0003
  weight_decay: 0.1
  warmup_steps: 1000
  lr_scheduler: "cosine"
  gradient_checkpointing: true
  max_grad_norm: 1.0

checkpointing:
  output_dir: "artifacts/checkpoints/hindi_slm_v001"
  save_steps: 1000
  save_total_limit: 5
  resume_from_checkpoint: true

evaluation:
  eval_steps: 1000

logging:
  logging_steps: 10
  metrics_file: "logs/metrics.jsonl"

network_dependency:
  require_internet_for_training: false
  allow_huggingface_streaming: false
  allow_remote_dataset_loading: false
```

---

# 17. Repository Structure

```text
SLM-HindiLanguage/
  slm_factory/
    orchestrator/
      factory_orchestrator.py
      state_manager.py
      agent_registry.py
      tool_registry.py

    agents/
      hardware_math_planner.py
      architecture_planner.py
      data_acquisition_agent.py
      tokenizer_planner.py
      data_quality_inspector.py
      training_orchestrator.py
      evaluation_agent.py
      quantization_agent.py
      report_agent.py

    tools/
      profiling/
        hw_profiler.py
        disk_profiler.py
        python_env_profiler.py

      architecture/
        nas_calculator.py
        parameter_counter.py
        memory_estimator.py
        kv_cache_estimator.py

      data/
        hf_downloader.py
        raw_dataset_loader.py
        hindi_text_cleaner.py
        language_filter.py
        deduplicator.py
        parallel_tokenizer.py
        tokenized_dataset_writer.py
        dataset_manifest_writer.py

      tokenizer/
        tokenizer_corpus_sampler.py
        tokenizer_trainer.py
        tokenizer_validator.py

      training/
        trainer.py
        accelerate_launcher.py
        checkpoint_manager.py
        metrics_logger.py
        oom_recovery.py

      evaluation/
        eval_perplexity.py
        eval_hindi_prompts.py
        eval_repetition.py
        eval_script_quality.py
        eval_tokenizer_decode.py

      export/
        hf_model_exporter.py
        llama_cpp_converter.py
        gguf_quantizer.py
        edge_memory_validator.py

    configs/
      user_intent.yaml
      system_profile.yaml
      optimal_model_schema.yaml
      data_plan.yaml
      tokenizer_config.yaml
      training_config.yaml
      evaluation_config.yaml
      export_config.yaml

    data/
      raw/
      tokenized/
      manifests/

    artifacts/
      tokenizer/
      checkpoints/
      huggingface_model/
      gguf/
      evaluation/

    reports/
      system_report.md
      architecture_decision_report.md
      model_size_breakdown.md
      tokenizer_report.md
      data_quality_report.md
      training_report.md
      evaluation_report.md
      edge_deployment_report.md
      final_factory_report.md

    logs/
      factory_trace.jsonl
      metrics.jsonl
      errors.jsonl
      tensorboard/
```

---

# 18. MVP Scope

## 18.1 In Scope

```text
- Hindi SLM from scratch
- Local dataset download
- No remote streaming during training
- Hardware profiling
- Deterministic model architecture calculation
- Fixed tokenizer: `vaibhavmaurya/hindi-slm-tokenizer-v001`
- Local raw dataset registration
- Batch-wise data cleaning
- Highly parallel tokenization
- Tokenized dataset persistence
- PyTorch + Transformers + Accelerate training
- OOM recovery loop
- Checkpoint resume
- Validation loss and perplexity
- Hindi prompt evaluation
- Hugging Face model export
- GGUF export
- Q4_K_M quantization
- Raspberry Pi 8GB validation
- Markdown reports
- YAML configs
```

---

## 18.2 Out of Scope

```text
- Streaming dataset into training
- Fine-tuning existing models
- LoRA
- QLoRA
- RLHF
- DPO
- Instruction tuning
- Chat alignment
- Multi-GPU distributed training
- Large-scale pretraining above 300M parameters
- Production model serving
- Advanced data governance
- Data classification
- Model safety alignment
- Human preference collection
```

---

# 19. Recommended First Factory Build

```yaml
first_factory_build:
  language: "Hindi"
  training_mode: "from_scratch"
  target_device: "raspberry_pi_8gb"
  max_download_size_gb: 20

tokenizer:
  repo_id: "vaibhavmaurya/hindi-slm-tokenizer-v001"
  vocab_size: 32000
  frozen: true

model:
  architecture: "decoder_only_transformer"
  hidden_size: 512
  num_layers: 10
  num_attention_heads: 8
  num_key_value_heads: 2
  intermediate_size: 1536
  context_length: 512
  attention_type: "GQA"
  norm: "RMSNorm"
  mlp: "SwiGLU"
  rope: true
  tie_word_embeddings: true

training:
  framework: "PyTorch + Hugging Face Transformers + Accelerate"
  precision: "bf16_or_fp16"
  gradient_checkpointing: true
  local_tokenized_dataset_only: true

export:
  huggingface_model: true
  gguf: true
  quantization: "Q4_K_M"
```

---

# 20. Final Design Summary

The SLM Factory should be designed as a local-first, hardware-aware, from-scratch model-building system.

The most important design decisions are:

```text
1. Always download data locally.
2. Never stream data into training.
3. Do not create cleaned Parquet by default.
4. Persist the tokenized dataset as the main training artifact.
5. Use deterministic tools to calculate model architecture.
6. Use agents only for orchestration, validation, explanation, and recovery.
7. Use GQA to reduce KV cache for edge inference.
8. Use `vaibhavmaurya/hindi-slm-tokenizer-v001` as the fixed tokenizer for the first version.
9. Train using PyTorch + Transformers + Accelerate.
10. Export to GGUF and quantize for Raspberry Pi 8GB.
```

The final factory flow should be:

```text
User intent
  -> system profiling
  -> model architecture deduction
  -> local dataset download
  -> tokenizer download and validation from vaibhavmaurya/hindi-slm-tokenizer-v001
  -> data cleaning
  -> parallel tokenization
  -> local tokenized dataset storage
  -> from-scratch model training
  -> evaluation
  -> GGUF export
  -> Raspberry Pi validation
  -> final report
```
