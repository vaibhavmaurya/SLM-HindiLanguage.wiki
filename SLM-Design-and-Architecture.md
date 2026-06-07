<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Agentic Hindi SLM Training Platform Design</h1><h2>1. Objective</h2><p>Build a local-first agentic platform to train a small Hindi language model from scratch on a laptop and deploy the final quantized model on Raspberry Pi 8GB.</p><p>The platform will use OpenAI mini models as planner and orchestration agents. These agents will not train the SLM directly. They will inspect, reason, plan, validate, generate configuration, generate reports, and call local Python tools that perform the actual data processing, training, evaluation, and publishing.</p><h2>2. Key Goals</h2><ol><li><p>Inspect laptop/system configuration automatically.</p></li><li><p>Inspect and understand the Hindi tokenizer.</p></li><li><p>Decide the best SLM architecture based on system capability.</p></li><li><p>Generate a complete SLM block diagram.</p></li><li><p>Estimate SLM size in GB with complete parameter and memory breakdown.</p></li><li><p>Save model, training, data, and export configuration in YAML.</p></li><li><p>Download maximum 20GB Hindi corpus from Hugging Face.</p></li><li><p>Split data into train, validation, and test datasets.</p></li><li><p>Train the SLM based on generated configuration.</p></li><li><p>Show live training performance graph during training.</p></li><li><p>Test the Hindi SLM using generated Hindi prompts.</p></li><li><p>Verify generated responses using automated quality checks.</p></li><li><p>Push the model to Hugging Face.</p></li><li><p>Export edge-compatible artifacts for Raspberry Pi 8GB.</p></li></ol><h2>3. High-Level Architecture</h2><pre><code class="language-text">+----------------------------------------------------------------------------------+
|                         Agentic Hindi SLM Training Platform                       |
+----------------------------------------------------------------------------------+

        +---------------------------+
        | User / Developer          |
        | - Starts planner          |
        | - Reviews reports         |
        | - Approves training       |
        +-------------+-------------+
                      |
                      v
        +---------------------------+
        | OpenAI Mini Agent Layer    |
        | - Planner agents          |
        | - Validation agents       |
        | - Report agents           |
        | - YAML generation agents  |
        +-------------+-------------+
                      |
                      v
+----------------------------------------------------------------------------------+
|                                Local Tool Layer                                   |
|----------------------------------------------------------------------------------|
| System tools      | Tokenizer tools | Data tools | Training tools | Export tools  |
| psutil/torch      | tokenizers      | datasets   | PyTorch        | HF Hub/GGUF   |
| platform          | sentencepiece   | parquet    | transformers   | llama.cpp     |
+----------------------------------------------------------------------------------+
                      |
                      v
+----------------------------------------------------------------------------------+
|                                  Artifacts                                        |
|----------------------------------------------------------------------------------|
| system_profile.yaml                                                              |
| tokenizer_profile.yaml                                                           |
| model_recommendation.yaml                                                        |
| training_config.yaml                                                             |
| data_plan.yaml                                                                   |
| model_planning_report.md                                                         |
| training_report.md                                                               |
| evaluation_report.md                                                             |
| model.safetensors                                                                |
| tokenizer.json                                                                   |
| hindi-slm-small-v001-q4_k_m.gguf                                                  |
+----------------------------------------------------------------------------------+
</code></pre><h2>4. Important Design Principle</h2><p>OpenAI mini models should be used as reasoning and planning agents, not as the training engine.</p><p>The actual SLM training should happen locally using Python, PyTorch, Hugging Face Transformers, Hugging Face Datasets, and the trained Hindi tokenizer.</p><pre><code class="language-text">OpenAI mini model role:
- Inspect tool outputs
- Reason over hardware limits
- Recommend model shape
- Generate configuration
- Generate reports
- Generate test prompts
- Review evaluation output

Local Python role:
- Read system configuration
- Download dataset
- Tokenize data
- Train model
- Save checkpoints
- Run evaluation
- Convert/export model
</code></pre><h2>5. OpenAI Mini Model Suitability</h2><p>OpenAI mini models are enough for the agent layer because the agents are not doing heavy numerical training.</p><p>They are doing:</p><pre><code class="language-text">- Structured planning
- Configuration generation
- YAML generation
- Report generation
- Prompt generation
- Decision support
- Quality review
- Validation
</code></pre><p>Recommended model usage:</p><pre><code class="language-yaml">openai_agent_models:
  default_agent_model: "gpt-5.4-mini"
  low_cost_agent_model: "gpt-5.4-nano"
  reasoning_heavy_fallback: "gpt-5.5"
</code></pre><p>Use mini model for:</p><pre><code class="language-text">- System configuration interpretation
- Tokenizer analysis
- SLM architecture recommendation
- Data planning
- Training configuration generation
- Evaluation prompt generation
- Report writing
- YAML validation
</code></pre><p>Use stronger fallback model only if:</p><pre><code class="language-text">- The planner gives inconsistent architecture
- YAML validation fails repeatedly
- Model size estimation has conflicting outputs
- The system needs deep troubleshooting
</code></pre><p>Recommended environment setting:</p><pre><code class="language-bash">export OPENAI_AGENT_MODEL="gpt-5.4-mini"
export OPENAI_FALLBACK_MODEL="gpt-5.5"
</code></pre><h2>6. Agent List</h2><h2>6.1 System Configuration Agent</h2><p>Purpose:</p><pre><code class="language-text">Detect the laptop/system capability.
</code></pre><p>Responsibilities:</p><pre><code class="language-text">- Detect OS
- Detect CPU model
- Detect physical CPU cores
- Detect logical CPU cores
- Detect RAM
- Detect available RAM
- Detect disk space
- Detect GPU availability
- Detect GPU VRAM
- Detect CUDA availability
- Detect PyTorch version
- Detect Python version
- Estimate local training capability
</code></pre><p>Output files:</p><pre><code class="language-text">slm_training/configs/system_profile.yaml
slm_training/reports/system_report.md
</code></pre><h2>6.2 Tokenizer Analysis Agent</h2><p>Purpose:</p><pre><code class="language-text">Understand the Hindi tokenizer and ensure it is compatible with SLM training.
</code></pre><p>Responsibilities:</p><pre><code class="language-text">- Read tokenizer.json
- Read tokenizer_config.json
- Detect tokenizer type
- Detect vocabulary size
- Detect special tokens
- Detect Hindi/Devanagari compatibility
- Confirm tokenizer is frozen for model training
- Estimate embedding parameter count
</code></pre><p>Output files:</p><pre><code class="language-text">slm_training/configs/tokenizer_profile.yaml
slm_training/reports/tokenizer_report.md
</code></pre><h2>6.3 SLM Planner Agent</h2><p>Purpose:</p><pre><code class="language-text">Decide the SLM architecture based on laptop/system capability, tokenizer profile, and Raspberry Pi deployment target.
</code></pre><p>Responsibilities:</p><pre><code class="language-text">- Read system_profile.yaml
- Read tokenizer_profile.yaml
- Choose model tier
- Choose model hidden size
- Choose number of layers
- Choose number of attention heads
- Choose number of key/value heads
- Choose context length
- Estimate parameter count
- Estimate model size in GB
- Estimate training memory requirement
- Estimate inference memory requirement
- Generate SLM block diagram
- Save model recommendation YAML
- Save architecture report
</code></pre><p>Output files:</p><pre><code class="language-text">slm_training/configs/model_recommendation.yaml
slm_training/reports/model_planning_report.md
slm_training/reports/slm_block_diagram.md
</code></pre><h2>6.4 Data Management Agent</h2><p>Purpose:</p><pre><code class="language-text">Plan and prepare Hindi training data with a hard 20GB download cap.
</code></pre><p>Responsibilities:</p><pre><code class="language-text">- Read dataset source from repo configuration
- Connect to Hugging Face dataset
- Download maximum 20GB only
- Use streaming or shard-aware download
- Validate Hindi text field
- Remove empty records
- Remove very short records
- Remove extremely long invalid records
- Split into train, validation, and test
- Save data manifest
</code></pre><p>Output files:</p><pre><code class="language-text">slm_training/configs/data_plan.yaml
slm_training/data/processed/data_manifest.json
slm_training/data/processed/train.parquet
slm_training/data/processed/validation.parquet
slm_training/data/processed/test.parquet
</code></pre><h2>6.5 Training Agent</h2><p>Purpose:</p><pre><code class="language-text">Train the Hindi SLM based on planner-generated configuration.
</code></pre><p>Responsibilities:</p><pre><code class="language-text">- Read model_recommendation.yaml
- Read training_config.yaml
- Build model
- Load tokenizer
- Load tokenized dataset
- Start training
- Save checkpoints
- Log training metrics
- Generate live graph data
- Save training report
</code></pre><p>Output files:</p><pre><code class="language-text">slm_training/artifacts/checkpoints/
slm_training/logs/metrics.jsonl
slm_training/logs/tensorboard/
slm_training/reports/training_report.md
</code></pre><h2>6.6 Evaluation Agent</h2><p>Purpose:</p><pre><code class="language-text">Test the trained Hindi SLM.
</code></pre><p>Responsibilities:</p><pre><code class="language-text">- Generate Hindi test prompts
- Run model inference
- Check Hindi script quality
- Check repetition
- Check output length
- Check tokenizer decode quality
- Calculate test loss
- Calculate perplexity
- Produce evaluation summary
</code></pre><p>Output files:</p><pre><code class="language-text">slm_training/reports/evaluation_report.md
slm_training/reports/evaluation_results.json
</code></pre><h2>6.7 Publishing Agent</h2><p>Purpose:</p><pre><code class="language-text">Push the final model to Hugging Face and create Raspberry Pi compatible artifacts.
</code></pre><p>Responsibilities:</p><pre><code class="language-text">- Save Hugging Face compatible model
- Save tokenizer with model
- Save model card
- Save training configuration
- Save evaluation results
- Push to Hugging Face Hub
- Convert to GGUF
- Quantize to Q4_K_M and Q5_K_M
- Generate edge deployment report
</code></pre><p>Output files:</p><pre><code class="language-text">slm_training/artifacts/huggingface_model/
slm_training/artifacts/gguf/hindi-slm-small-v001-q4_k_m.gguf
slm_training/artifacts/gguf/hindi-slm-small-v001-q5_k_m.gguf
slm_training/reports/edge_deployment_report.md
</code></pre><h2>7. Repository Structure</h2><pre><code class="language-text">SLM-HindiLanguage/
├── data_ingestion/
├── tokenizer_training/
├── slm_training/
│   ├── agents/
│   │   ├── system_config_agent.py
│   │   ├── tokenizer_analysis_agent.py
│   │   ├── slm_planner_agent.py
│   │   ├── data_management_agent.py
│   │   ├── training_agent.py
│   │   ├── evaluation_agent.py
│   │   └── publishing_agent.py
│   │
│   ├── configs/
│   │   ├── openai_agent_config.yaml
│   │   ├── system_profile.yaml
│   │   ├── tokenizer_profile.yaml
│   │   ├── model_recommendation.yaml
│   │   ├── training_config.yaml
│   │   ├── data_plan.yaml
│   │   └── export_config.yaml
│   │
│   ├── src/
│   │   ├── common/
│   │   │   ├── yaml_utils.py
│   │   │   ├── json_utils.py
│   │   │   ├── logging_utils.py
│   │   │   └── report_writer.py
│   │   │
│   │   ├── system/
│   │   │   ├── system_profiler.py
│   │   │   └── gpu_profiler.py
│   │   │
│   │   ├── tokenizer/
│   │   │   ├── tokenizer_loader.py
│   │   │   ├── tokenizer_inspector.py
│   │   │   └── tokenizer_report.py
│   │   │
│   │   ├── model/
│   │   │   ├── model_config_builder.py
│   │   │   ├── parameter_estimator.py
│   │   │   ├── memory_estimator.py
│   │   │   ├── hindi_slm_model.py
│   │   │   └── block_diagram_generator.py
│   │   │
│   │   ├── data/
│   │   │   ├── hf_dataset_downloader.py
│   │   │   ├── dataset_limiter.py
│   │   │   ├── dataset_cleaner.py
│   │   │   ├── split_builder.py
│   │   │   ├── data_manifest_builder.py
│   │   │   └── tokenized_dataset_builder.py
│   │   │
│   │   ├── training/
│   │   │   ├── train.py
│   │   │   ├── callbacks.py
│   │   │   ├── metrics_logger.py
│   │   │   ├── tensorboard_logger.py
│   │   │   └── live_dashboard.py
│   │   │
│   │   ├── evaluation/
│   │   │   ├── test_prompt_generator.py
│   │   │   ├── inference_runner.py
│   │   │   ├── evaluator.py
│   │   │   ├── hindi_quality_checks.py
│   │   │   └── perplexity_calculator.py
│   │   │
│   │   └── export/
│   │       ├── save_hf_model.py
│   │       ├── push_to_hf.py
│   │       ├── convert_to_gguf.py
│   │       └── quantize_for_edge.py
│   │
│   ├── data/
│   │   ├── raw/
│   │   ├── processed/
│   │   └── tokenized/
│   │
│   ├── artifacts/
│   │   ├── checkpoints/
│   │   ├── huggingface_model/
│   │   └── gguf/
│   │
│   ├── logs/
│   │   ├── metrics.jsonl
│   │   └── tensorboard/
│   │
│   ├── reports/
│   │   ├── system_report.md
│   │   ├── tokenizer_report.md
│   │   ├── model_planning_report.md
│   │   ├── slm_block_diagram.md
│   │   ├── training_report.md
│   │   ├── evaluation_report.md
│   │   └── edge_deployment_report.md
│   │
│   ├── run_planner.py
│   ├── run_data_management.py
│   ├── run_training.py
│   ├── run_dashboard.py
│   ├── run_evaluation.py
│   └── run_publish.py
│
├── CORPUS_HANDOFF.md
├── TOKENIZER_HANDOFF.md
└── SLM_AGENTIC_DESIGN.md
</code></pre><h2>8. OpenAI Mini Agent Configuration</h2><p>Create this file:</p><pre><code class="language-text">slm_training/configs/openai_agent_config.yaml
</code></pre><pre><code class="language-yaml">openai:
  default_model: "gpt-5.4-mini"
  low_cost_model: "gpt-5.4-nano"
  fallback_model: "gpt-5.5"

  usage_policy:
    use_default_model_for:
      - "system report interpretation"
      - "tokenizer interpretation"
      - "model planning"
      - "data planning"
      - "training configuration generation"
      - "evaluation prompt generation"
      - "report generation"

    use_low_cost_model_for:
      - "YAML formatting"
      - "simple validation"
      - "test prompt variation generation"

    use_fallback_model_for:
      - "architecture conflict resolution"
      - "failed YAML repair"
      - "complex troubleshooting"

  guardrails:
    require_json_schema_output: true
    require_yaml_validation: true
    require_human_approval_before_training: true
    require_human_approval_before_hf_push: true
    do_not_upload_local_sensitive_files: true
</code></pre><h2>9. SLM Block Diagram</h2><p>The SLM Planner Agent should generate this block diagram automatically and save it as:</p><pre><code class="language-text">slm_training/reports/slm_block_diagram.md
</code></pre><h2>9.1 Logical SLM Block Diagram</h2><pre><code class="language-text">Input Hindi Text
      |
      v
+-------------------------+
| Hindi Tokenizer         |
| - Unigram tokenizer     |
| - Vocab size: 32,000    |
| - Output: token IDs     |
+------------+------------+
             |
             v
+-------------------------+
| Token Embedding Layer   |
| Shape: vocab_size x d   |
| Example: 32,000 x 512   |
+------------+------------+
             |
             v
+-------------------------+
| Positional Encoding     |
| RoPE                    |
| Context length: 512     |
+------------+------------+
             |
             v
+--------------------------------------------------+
| Transformer Block 1                              |
| - RMSNorm                                        |
| - Causal Self-Attention                          |
| - Grouped Query Attention                        |
| - Residual Connection                            |
| - RMSNorm                                        |
| - SwiGLU Feed Forward Network                    |
| - Residual Connection                            |
+----------------------+---------------------------+
                       |
                       v
+--------------------------------------------------+
| Transformer Block 2                              |
| Same structure as Block 1                        |
+----------------------+---------------------------+
                       |
                       v
                 ... repeated ...
                       |
                       v
+--------------------------------------------------+
| Transformer Block 8                              |
| Same structure as Block 1                        |
+----------------------+---------------------------+
                       |
                       v
+-------------------------+
| Final RMSNorm           |
+------------+------------+
             |
             v
+-------------------------+
| LM Head                 |
| Projects hidden state   |
| back to vocab logits    |
| Uses tied embeddings    |
+------------+------------+
             |
             v
+-------------------------+
| Next Token Prediction   |
| Softmax over 32k tokens |
+-------------------------+
</code></pre><h2>9.2 Single Transformer Block Diagram</h2><pre><code class="language-text">Input Hidden State
        |
        v
+--------------------+
| RMSNorm            |
+---------+----------+
          |
          v
+--------------------+
| Causal Attention   |
| Q, K, V projection |
| RoPE on Q and K    |
| Mask future tokens |
+---------+----------+
          |
          v
+--------------------+
| Output Projection  |
+---------+----------+
          |
          v
+--------------------+
| Residual Add       |
+---------+----------+
          |
          v
+--------------------+
| RMSNorm            |
+---------+----------+
          |
          v
+--------------------+
| SwiGLU FFN         |
| Gate projection    |
| Up projection      |
| Down projection    |
+---------+----------+
          |
          v
+--------------------+
| Residual Add       |
+---------+----------+
          |
          v
Output Hidden State
</code></pre><h2>10. Recommended SLM Architecture</h2><h2>10.1 Recommended First Model</h2><pre><code class="language-yaml">model:
  name: "hindi-slm-small-v001"
  architecture: "decoder_only_transformer"
  transformer_style: "llama_style"

  tokenizer:
    type: "unigram"
    vocab_size: 32000
    language: "Hindi"
    script: "Devanagari"

  dimensions:
    hidden_size: 512
    intermediate_size: 1376
    num_hidden_layers: 8
    num_attention_heads: 8
    num_key_value_heads: 4
    head_dim: 64
    max_position_embeddings: 512

  components:
    positional_encoding: "rope"
    normalization: "rmsnorm"
    activation: "swiglu"
    attention_type: "causal_self_attention"
    kv_attention_type: "grouped_query_attention"
    tie_word_embeddings: true

  estimated_parameters: 39592448
</code></pre><h2>10.2 Why This Architecture Is Suitable</h2><pre><code class="language-text">1. It is small enough to train on a laptop.
2. It is large enough to learn basic Hindi language patterns.
3. It uses 32k tokenizer vocabulary, which is suitable for Hindi.
4. It uses tied embeddings to reduce model size.
5. It uses GQA-style key/value heads to reduce inference memory.
6. It uses 512 context length to keep training practical.
7. It can be quantized for Raspberry Pi 8GB deployment.
8. It can be exported to Hugging Face and GGUF.
</code></pre><h2>11. SLM Parameter Breakdown</h2><h2>11.1 Architecture Values</h2><pre><code class="language-yaml">vocab_size: 32000
hidden_size: 512
intermediate_size: 1376
num_hidden_layers: 8
num_attention_heads: 8
num_key_value_heads: 4
head_dim: 64
max_position_embeddings: 512
tie_word_embeddings: true
</code></pre><h2>11.2 Parameter Calculation</h2><h2>11.2.1 Token Embedding</h2><p>Formula:</p><pre><code class="language-text">vocab_size x hidden_size
</code></pre><p>Calculation:</p><pre><code class="language-text">32,000 x 512 = 16,384,000 parameters
</code></pre><h2>11.2.2 Attention Parameters Per Layer</h2><p>The model uses grouped-query attention.</p><pre><code class="language-text">Q projection = hidden_size x hidden_size
K projection = hidden_size x num_key_value_heads x head_dim
V projection = hidden_size x num_key_value_heads x head_dim
O projection = hidden_size x hidden_size
</code></pre><p>Calculation:</p><pre><code class="language-text">Q projection = 512 x 512 = 262,144
K projection = 512 x 4 x 64 = 131,072
V projection = 512 x 4 x 64 = 131,072
O projection = 512 x 512 = 262,144
</code></pre><p>Total attention parameters per layer:</p><pre><code class="language-text">262,144 + 131,072 + 131,072 + 262,144 = 786,432
</code></pre><h2>11.2.3 Feed Forward Parameters Per Layer</h2><p>SwiGLU uses three projection matrices:</p><pre><code class="language-text">Gate projection = hidden_size x intermediate_size
Up projection = hidden_size x intermediate_size
Down projection = intermediate_size x hidden_size
</code></pre><p>Calculation:</p><pre><code class="language-text">Gate projection = 512 x 1376 = 704,512
Up projection   = 512 x 1376 = 704,512
Down projection = 1376 x 512 = 704,512
</code></pre><p>Total FFN parameters per layer:</p><pre><code class="language-text">704,512 + 704,512 + 704,512 = 2,113,536
</code></pre><h2>11.2.4 Normalization Parameters Per Layer</h2><p>Each Transformer block has two RMSNorm layers.</p><pre><code class="language-text">RMSNorm 1 = 512
RMSNorm 2 = 512
</code></pre><p>Total norm parameters per layer:</p><pre><code class="language-text">512 + 512 = 1,024
</code></pre><h2>11.2.5 Total Parameters Per Transformer Layer</h2><pre><code class="language-text">Attention parameters = 786,432
FFN parameters       = 2,113,536
Norm parameters      = 1,024
</code></pre><p>Total per layer:</p><pre><code class="language-text">786,432 + 2,113,536 + 1,024 = 2,900,992
</code></pre><h2>11.2.6 Total Transformer Block Parameters</h2><pre><code class="language-text">2,900,992 x 8 = 23,207,936
</code></pre><h2>11.2.7 Final RMSNorm</h2><pre><code class="language-text">512 parameters
</code></pre><h2>11.2.8 LM Head</h2><p>Because the model uses tied embeddings:</p><pre><code class="language-text">LM head parameters = 0 additional parameters
</code></pre><p>If embeddings were not tied:</p><pre><code class="language-text">LM head = 32,000 x 512 = 16,384,000 additional parameters
</code></pre><h2>11.3 Total Model Parameters</h2><pre><code class="language-text">Token embedding              = 16,384,000
Transformer blocks           = 23,207,936
Final RMSNorm                = 512
Additional LM head           = 0
------------------------------------------------
Total trainable parameters   = 39,592,448
</code></pre><p>Important note:</p><pre><code class="language-text">The earlier broad estimate of 55M-70M assumes larger FFN size, untied LM head, or slightly deeper model.
With the current efficient 8-layer, 512-hidden, tied-embedding design, the model is approximately 39.6M parameters.
</code></pre><h2>12. Model Size in GB</h2><h2>12.1 Weight Size by Precision</h2><p>Formula:</p><pre><code class="language-text">model_size_bytes = number_of_parameters x bytes_per_parameter
model_size_gb = model_size_bytes / 1024^3
</code></pre><p>Parameters:</p><pre><code class="language-text">39,592,448
</code></pre>
Precision | Bytes per Parameter | Approx Size
-- | -- | --
FP32 | 4 bytes | 0.147 GB
FP16 / BF16 | 2 bytes | 0.074 GB
INT8 | 1 byte | 0.037 GB
INT4 | 0.5 byte | 0.018 GB

<p>Recommendation:</p><pre><code class="language-text">Do not start with this model.
Use it as v002 only after v001 pipeline is stable.
</code></pre><h2>16. Model Recommendation YAML</h2><p>Create this file:</p><pre><code class="language-text">slm_training/configs/model_recommendation.yaml
</code></pre><pre><code class="language-yaml">recommendation:
  selected_model: "hindi-slm-small-v001"
  selected_tier: "small"
  target_training_device: "laptop"
  target_inference_device: "raspberry_pi_8gb"

  decision_summary:
    - "The model must be trainable on a laptop."
    - "The model must be deployable on Raspberry Pi 8GB."
    - "The tokenizer vocabulary size is 32000."
    - "The first model should prioritize successful end-to-end training."
    - "The model should be exportable to Hugging Face and GGUF."

  rejected_options:
    - model: "hindi-slm-micro-v001"
      reason: "Too small to learn useful Hindi generation patterns."
    - model: "hindi-slm-300m-v001"
      reason: "Too expensive for laptop training from scratch."
    - model: "hindi-slm-1b-v001"
      reason: "Not suitable for laptop training or Raspberry Pi 8GB deployment."

model:
  name: "hindi-slm-small-v001"
  architecture: "decoder_only_transformer"
  transformer_style: "llama_style"
  vocab_size: 32000
  hidden_size: 512
  intermediate_size: 1376
  num_hidden_layers: 8
  num_attention_heads: 8
  num_key_value_heads: 4
  head_dim: 64
  max_position_embeddings: 512
  rope_theta: 10000
  rms_norm_eps: 0.000001
  activation_function: "swiglu"
  normalization: "rmsnorm"
  attention_type: "causal_self_attention"
  tie_word_embeddings: true
  use_cache: true
  initializer_range: 0.02

parameter_estimate:
  token_embedding_parameters: 16384000
  attention_parameters_per_layer: 786432
  ffn_parameters_per_layer: 2113536
  norm_parameters_per_layer: 1024
  total_parameters_per_layer: 2900992
  total_transformer_block_parameters: 23207936
  final_norm_parameters: 512
  lm_head_additional_parameters: 0
  total_trainable_parameters: 39592448

model_size_estimate:
  fp32_gb: 0.147
  fp16_gb: 0.074
  bf16_gb: 0.074
  int8_gb: 0.037
  int4_gb: 0.018
  expected_gguf_q4_k_m_gb: 0.025
  expected_gguf_q5_k_m_gb: 0.035

training_memory_estimate:
  parameter_training_memory_fp32_adamw_gb: 0.59
  activation_memory_gb_range: "0.5-2.0"
  framework_overhead_gb_range: "1.0-2.0"
  expected_total_training_memory_gb_range: "2.5-6.5"
  minimum_laptop_ram_gb: 16
  preferred_laptop_ram_gb: 32
  preferred_gpu_vram_gb: 8

edge_inference_estimate:
  target_device: "raspberry_pi_8gb"
  recommended_quantization: "q4_k_m"
  context_length: 512
  kv_cache_gb: 0.004
  practical_runtime_memory_gb_range: "1.5-3.0"
  expected_result: "safe_for_raspberry_pi_8gb"
</code></pre><h2>17. Data Management Design</h2><h2>17.1 Data Source</h2><pre><code class="language-yaml">data_source:
  provider: "huggingface"
  dataset_name: "ai4bharat/sangraha"
  subset: "verified/hin"
  split: "train"
  language: "Hindi"
</code></pre><h2>17.2 Download Policy</h2><pre><code class="language-yaml">download_policy:
  max_download_size_gb: 20
  streaming: true
  stop_when_limit_reached: true
  save_download_manifest: true
  allow_resume: true
</code></pre><p>Important rule:</p><pre><code class="language-text">The data management agent must never download more than 20GB.
</code></pre><h2>17.3 Split Policy</h2><p>Recommended split:</p><pre><code class="language-yaml">split_policy:
  train: 0.97
  validation: 0.02
  test: 0.01
  split_level: "document"
  random_seed: 42
</code></pre><p>Why:</p><pre><code class="language-text">- 97% training gives maximum data to the model.
- 2% validation gives a better signal during training.
- 1% test is enough for final held-out evaluation.
</code></pre><h2>17.4 Data Plan YAML</h2><p>Create:</p><pre><code class="language-text">slm_training/configs/data_plan.yaml
</code></pre><pre><code class="language-yaml">data_plan:
  source:
    provider: "huggingface"
    dataset_name: "ai4bharat/sangraha"
    subset: "verified/hin"
    split: "train"

  download:
    max_size_gb: 20
    mode: "streaming"
    stop_when_limit_reached: true
    output_dir: "slm_training/data/raw"

  cleaning:
    text_field: "final_text"
    remove_empty_text: true
    min_text_length_chars: 20
    max_text_length_chars: 20000
    normalize_unicode: true
    retain_devanagari_text: true

  splitting:
    train_ratio: 0.97
    validation_ratio: 0.02
    test_ratio: 0.01
    random_seed: 42
    split_level: "document"

  output:
    processed_dir: "slm_training/data/processed"
    train_file: "train.parquet"
    validation_file: "validation.parquet"
    test_file: "test.parquet"
    manifest_file: "data_manifest.json"
</code></pre><h2>18. Training Design</h2><h2>18.1 Training Config YAML</h2><p>Create:</p><pre><code class="language-text">slm_training/configs/training_config.yaml
</code></pre><pre><code class="language-yaml">training:
  model_name: "hindi-slm-small-v001"
  output_dir: "slm_training/artifacts/checkpoints/hindi-slm-small-v001"

  dataset:
    train_file: "slm_training/data/processed/train.parquet"
    validation_file: "slm_training/data/processed/validation.parquet"
    text_field: "final_text"

  tokenizer:
    path: "tokenizer_training/artifacts/tokenizer.json"
    vocab_size: 32000
    frozen: true

  sequence:
    max_length: 512
    packing: true

  optimization:
    optimizer: "adamw"
    learning_rate: 0.0003
    weight_decay: 0.1
    warmup_ratio: 0.03
    lr_scheduler_type: "cosine"

  batch:
    per_device_train_batch_size: 2
    per_device_eval_batch_size: 2
    gradient_accumulation_steps: 16

  runtime:
    precision: "auto"
    gradient_checkpointing: true
    dataloader_num_workers: 2
    seed: 42

  checkpointing:
    save_steps: 500
    save_total_limit: 3
    resume_from_checkpoint: true

  evaluation:
    eval_steps: 250
    metric_for_best_model: "eval_loss"

  logging:
    logging_steps: 10
    log_file: "slm_training/logs/metrics.jsonl"
    tensorboard_dir: "slm_training/logs/tensorboard"
</code></pre><h2>18.2 Live Training Graph</h2><p>The Training Agent should write metrics continuously to:</p><pre><code class="language-text">slm_training/logs/metrics.jsonl
</code></pre><p>Example:</p><pre><code class="language-json">{"step": 10, "train_loss": 9.12, "learning_rate": 0.00005, "tokens_per_second": 320}
{"step": 20, "train_loss": 8.94, "learning_rate": 0.00008, "tokens_per_second": 335}
{"step": 250, "eval_loss": 7.81, "perplexity": 2463.7}
</code></pre><p>A dashboard should read this file and show live graphs.</p><p>Recommended graphs:</p><pre><code class="language-text">1. Training loss by step
2. Validation loss by step
3. Perplexity by evaluation step
4. Learning rate by step
5. Tokens per second by step
6. CPU/GPU memory usage by step
</code></pre><p>Dashboard options:</p><pre><code class="language-text">Primary: TensorBoard
Optional: Streamlit dashboard
</code></pre><h2>19. Evaluation Design</h2><h2>19.1 Evaluation Categories</h2><pre><code class="language-yaml">evaluation_categories:
  - "basic_hindi_completion"
  - "grammar_continuation"
  - "story_continuation"
  - "factual_hindi_response"
  - "devanagari_script_quality"
  - "repetition_detection"
  - "tokenizer_decode_quality"
  - "held_out_test_perplexity"
</code></pre><h2>19.2 Example Test Prompts</h2><pre><code class="language-yaml">test_prompts:
  - category: "basic_hindi_completion"
    prompt: "भारत की राजधानी"
    expected_behavior: "Should complete in Hindi and likely mention दिल्ली or नई दिल्ली."

  - category: "grammar_continuation"
    prompt: "मैं आज स्कूल नहीं गया क्योंकि"
    expected_behavior: "Should produce a grammatically plausible Hindi continuation."

  - category: "story_continuation"
    prompt: "एक छोटे से गाँव में एक किसान रहता था"
    expected_behavior: "Should continue a simple Hindi story."

  - category: "language_quality"
    prompt: "हिंदी भाषा भारत में"
    expected_behavior: "Should produce coherent Hindi text."

  - category: "instruction_following"
    prompt: "तीन वाक्यों में बारिश के बारे में लिखिए।"
    expected_behavior: "Should produce around three Hindi sentences."
</code></pre><h2>19.3 Automated Evaluation Checks</h2><pre><code class="language-yaml">automated_checks:
  devanagari_ratio:
    description: "Measures how much output is in Devanagari script."
    target: "&gt;= 0.80"

  repetition_score:
    description: "Detects repeated phrases or token loops."
    target: "&lt;= 0.15"

  min_output_length:
    description: "Detects very short or broken output."
    target: "&gt;= 10 tokens"

  max_output_length:
    description: "Avoids uncontrolled long output."
    target: "&lt;= configured max_new_tokens"

  tokenizer_roundtrip:
    description: "Checks whether encode/decode is stable."
    target: "pass"

  test_perplexity:
    description: "Language modeling quality on held-out test set."
    target: "Track improvement across versions"
</code></pre><h2>20. Publishing Design</h2><h2>20.1 Hugging Face Output Format</h2><p>The final model should be published with this structure:</p><pre><code class="language-text">huggingface_repo/
├── config.json
├── generation_config.json
├── model.safetensors
├── tokenizer.json
├── tokenizer_config.json
├── special_tokens_map.json
├── training_config.yaml
├── model_recommendation.yaml
├── evaluation_results.json
├── README.md
└── gguf/
    ├── hindi-slm-small-v001-q4_k_m.gguf
    └── hindi-slm-small-v001-q5_k_m.gguf
</code></pre><h2>20.2 Export Config YAML</h2><p>Create:</p><pre><code class="language-text">slm_training/configs/export_config.yaml
</code></pre><pre><code class="language-yaml">export:
  model_name: "hindi-slm-small-v001"
  hf_repo_id: "your-hf-username/hindi-slm-small-v001"

  local_model_dir: "slm_training/artifacts/huggingface_model"
  gguf_output_dir: "slm_training/artifacts/gguf"

  include_files:
    - "config.json"
    - "generation_config.json"
    - "model.safetensors"
    - "tokenizer.json"
    - "tokenizer_config.json"
    - "special_tokens_map.json"
    - "training_config.yaml"
    - "model_recommendation.yaml"
    - "evaluation_results.json"
    - "README.md"

  quantization:
    enabled: true
    formats:
      - "q4_k_m"
      - "q5_k_m"

  target_edge_device:
    name: "raspberry_pi_8gb"
    preferred_format: "gguf"
    preferred_quantization: "q4_k_m"
</code></pre><h2>21. End-to-End Execution Flow</h2><h2>21.1 Step 1: Run Planner</h2><pre><code class="language-bash">python slm_training/run_planner.py
</code></pre><p>Expected outputs:</p><pre><code class="language-text">system_profile.yaml
tokenizer_profile.yaml
model_recommendation.yaml
model_planning_report.md
slm_block_diagram.md
</code></pre><h2>21.2 Step 2: Run Data Management</h2><pre><code class="language-bash">python slm_training/run_data_management.py
</code></pre><p>Expected outputs:</p><pre><code class="language-text">train.parquet
validation.parquet
test.parquet
data_manifest.json
data_plan.yaml
</code></pre><h2>21.3 Step 3: Run Training</h2><pre><code class="language-bash">python slm_training/run_training.py
</code></pre><p>Expected outputs:</p><pre><code class="language-text">checkpoints/
metrics.jsonl
tensorboard logs
training_report.md
</code></pre><h2>21.4 Step 4: Run Live Dashboard</h2><pre><code class="language-bash">python slm_training/run_dashboard.py
</code></pre><p>Or:</p><pre><code class="language-bash">tensorboard --logdir slm_training/logs/tensorboard
</code></pre><h2>21.5 Step 5: Run Evaluation</h2><pre><code class="language-bash">python slm_training/run_evaluation.py
</code></pre><p>Expected outputs:</p><pre><code class="language-text">evaluation_report.md
evaluation_results.json
</code></pre><h2>21.6 Step 6: Publish</h2><pre><code class="language-bash">python slm_training/run_publish.py
</code></pre><p>Expected outputs:</p><pre><code class="language-text">Hugging Face model repo
GGUF Q4_K_M model
GGUF Q5_K_M model
edge_deployment_report.md
</code></pre><h2>22. Human Approval Gates</h2><p>Even though agents can automate planning, some steps should require approval.</p><pre><code class="language-yaml">approval_gates:
  before_data_download:
    required: true
    reason: "Avoid accidental large dataset download."

  before_training:
    required: true
    reason: "Training can consume significant compute."

  before_huggingface_push:
    required: true
    reason: "Publishing makes artifacts public or shared."

  before_overwriting_existing_model:
    required: true
    reason: "Avoid losing previous trained artifacts."
</code></pre><h2>23. MVP Scope</h2><h2>23.1 In Scope</h2><pre><code class="language-text">- OpenAI mini based planning agents
- System configuration extraction
- Tokenizer analysis
- SLM architecture recommendation
- Block diagram generation
- Model size and memory breakdown
- YAML generation
- 20GB Hindi data cap
- Train/validation/test split
- Local SLM training
- Live training graph
- Hindi evaluation prompts
- Automated evaluation checks
- Hugging Face publishing
- GGUF export for Raspberry Pi
</code></pre><h2>23.2 Out of Scope for MVP</h2><pre><code class="language-text">- Large model training above 300M parameters
- Distributed training
- Multi-GPU training
- RLHF
- DPO
- Instruction tuning
- Chat fine-tuning
- Advanced safety alignment
- Production API hosting
- Full MLOps platform
</code></pre><h2>24. Recommended MVP Model</h2><pre><code class="language-yaml">final_recommendation:
  model_name: "hindi-slm-small-v001"
  architecture: "decoder_only_transformer"
  tokenizer: "Hindi Unigram 32k"
  parameters: 39592448
  parameter_size: "approximately 39.6M"
  context_length: 512
  layers: 8
  hidden_size: 512
  attention_heads: 8
  key_value_heads: 4
  ffn_size: 1376
  fp32_size_gb: 0.147
  fp16_size_gb: 0.074
  q4_size_gb: 0.025
  laptop_training: "feasible"
  raspberry_pi_8gb_deployment: "feasible"
</code></pre><h2>25. Final Recommendation</h2><p>Start with this version:</p><pre><code class="language-text">Hindi SLM v001
- Decoder-only Transformer
- Hindi Unigram tokenizer
- 32k vocabulary
- 8 layers
- 512 hidden size
- 1376 FFN size
- 8 attention heads
- 4 key/value heads
- 512 context length
- ~39.6M parameters
- ~0.074 GB FP16 model
- ~0.025 GB Q4 GGUF model
- 20GB maximum Hindi corpus
- Laptop-trainable
- Raspberry Pi 8GB deployable
</code></pre><p>Then move to v002 only after the complete pipeline works:</p><pre><code class="language-text">Hindi SLM v002
- 12 layers
- 768 hidden size
- 2048 FFN size
- 1024 context length
- ~95M to 120M parameters
- Better Hindi quality
- Slower training
- Still possible on Raspberry Pi after quantization
</code></pre><p>The best approach is to first build a successful end-to-end SLM factory, not to chase model size immediately.</p><p>A working 39.6M parameter model with good data, proper tokenizer, clean training loop, evaluation, and edge export is much more valuable than an unfinished 300M parameter model.</p></body></html><!--EndFragment-->
</body>
</html>