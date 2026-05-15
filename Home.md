# Hindi SLM MVP Design Specification

## Document Purpose

This document defines the MVP design for building a Hindi Small Language Model lifecycle across four independent but connected workstreams:

1. Data ingestion and corpus management
2. Tokenizer training and publishing
3. Hindi SLM training, validation, and model saving
4. Model API deployment and Streamlit testing application

The MVP intentionally avoids heavy data governance. However, it still keeps minimum metadata and reproducibility controls so that the corpus, tokenizer, model, and deployment artifacts can be rebuilt and validated.

---

# 0. End-to-End MVP Architecture

```text
PDF / Web / Existing Hindi Corpus / Synthetic Hindi Corpus
        ↓
Data Ingestion + Extraction + Cleaning
        ↓
Clean Hindi Corpus
        ↓
.txt + parquet datasets
        ↓
Tokenizer Training
        ↓
Published Hindi Tokenizer
        ↓
SLM Pretraining
        ↓
Validation: intrinsic metrics + OpenAI external judge
        ↓
Saved Model Artifact
        ↓
FastAPI / vLLM API Deployment
        ↓
Streamlit Testing App
```

---

# 1. Design Document: Data Ingestion and Corpus Management

## 1.1 Objective

Build a clean, large Hindi text corpus that can be used for:

1. Tokenizer training
2. SLM pretraining
3. Validation split creation
4. Future instruction-tuning dataset creation
5. Synthetic data augmentation
6. Quality benchmarking

The MVP corpus should be simple, structured, reproducible, and easy to expand.

---

## 1.2 MVP Corpus Strategy

The corpus should not be fully synthetic. Synthetic data is useful, but it should not be the main pretraining corpus.

| Corpus Type | Suggested Share | Purpose |
|---|---:|---|
| Real Hindi text | 70–85% | Ground model in natural Hindi |
| Extracted PDF text | 10–20% | Formal Hindi, educational Hindi, long-form prose |
| Synthetic Hindi text | 5–15% | Style balancing, grammar examples, controlled Q&A, simple stories |

Synthetic data should be used for augmentation, not as the full base corpus.

---

## 1.3 Why Synthetic Data Should Not Be the Full Corpus

If the SLM is trained mostly on generated text, it may learn:

1. The teacher model’s writing style
2. Repetitive structure
3. Hallucinated facts
4. Unnatural Hindi patterns
5. Over-polished formal Hindi
6. Limited vocabulary diversity
7. Hidden biases of the teacher model

```text
Use real Hindi text as the foundation.
Use synthetic Hindi text as a controlled supplement.
Use OpenAI or other strong models for validation and augmentation, not as the only data source.
```

---

## 1.4 Recommended Data Sources for MVP

| Source Category | Example Sources | Use |
|---|---|---|
| Existing open Hindi corpus | AI4Bharat IndicCorp, public Hindi datasets | Base pretraining data |
| Hindi Wikipedia-style content | Encyclopedic Hindi | General knowledge and formal structure |
| Public Hindi PDFs | Books, reports, educational material, public-domain documents | Long-form Hindi |
| Government/public content | Hindi public information pages, reports, circulars | Formal administrative Hindi |
| Synthetic corpus | Teacher model generated Hindi | Controlled style and task augmentation |
| Conversational Hindi | Hindi dialogue datasets or generated dialogues | Future chat/instruction tuning |

---

## 1.5 PDF Data Sources

For MVP, collect textual Hindi PDFs from:

1. Hindi grammar books
2. School-level Hindi books
3. Public-domain Hindi literature
4. Government reports in Hindi
5. Public information documents
6. Agriculture, health, science, education, and social-awareness PDFs
7. Hindi essays and speeches
8. Children’s stories and simple prose
9. Hindi newspapers or magazine PDFs where usage is acceptable
10. Domain-specific PDFs if the SLM should specialize later

For MVP, avoid scanned PDFs unless needed. Digital PDFs are easier to extract.

---

## 1.6 PDF Extraction Approach

Preferred extraction flow:

```text
PDF file
  ↓
Detect digital PDF vs scanned PDF
  ↓
Digital PDF → PyMuPDF / pdfplumber extraction
Scanned PDF → OCR fallback
  ↓
Page-level text extraction
  ↓
Paragraph segmentation
  ↓
Text normalization
  ↓
Hindi quality filtering
  ↓
Deduplication
  ↓
Save as parquet and txt
```

---

## 1.7 Data Folder Structure

```text
data/
  raw/
    pdf/
    web/
    datasets/
    synthetic/

  extracted/
    pdf_text/
    web_text/

  normalized/
    normalized_text.parquet

  filtered/
    hindi_clean.parquet
    hindi_clean.txt

  splits/
    train.parquet
    validation.parquet
    test.parquet
    train.txt
    validation.txt
    test.txt

  reports/
    corpus_profile.json
    cleaning_report.md
    sample_audit.csv
    rejected_samples.csv

  configs/
    ingestion_config.yaml
    cleaning_config.yaml
    synthetic_generation_config.yaml
```

---

## 1.8 Corpus Parquet Schema

```text
document_id           string
source_type           string   # pdf, web, dataset, synthetic
source_name           string
source_url_or_path    string
page_number           int/null
paragraph_id          string
text                  string
language              string   # hi
script_ratio          float
char_count            int
word_count            int
token_count_estimate  int
quality_score         float
dedup_hash            string
teacher_model         string/null
prompt_template_id    string/null
validation_score      float/null
accepted_or_rejected  string/null
created_at            timestamp
```

---

## 1.9 Minimum Metadata to Maintain

Even though heavy governance is out of scope for MVP, maintain basic metadata.

| Metadata | Why Required |
|---|---|
| source_type | To distinguish PDF, web, dataset, and synthetic text |
| source_name | To trace where text came from |
| document_id | To deduplicate and split properly |
| paragraph_id | To debug bad samples |
| quality_score | To filter poor text |
| synthetic marker | To prevent synthetic text from dominating |
| teacher_model | To trace generated samples |
| split name | To prevent train/test leakage |

---

## 1.10 Text Normalization Rules

Apply the following normalization:

1. Unicode normalization
2. Whitespace cleanup
3. Repeated punctuation cleanup
4. Page header/footer removal
5. Page number removal
6. Broken line joining
7. Paragraph segmentation
8. Hindi punctuation normalization
9. Excessive symbol removal
10. Optional removal of URLs and emails

---

## 1.11 Hindi Quality Filtering

Do not blindly remove all English characters. Hindi text often contains English names, acronyms, brand names, units, dates, or technical words.

Use quality scoring instead.

| Check | Example Rule |
|---|---|
| Devanagari ratio | Keep if Devanagari character ratio is above 70% |
| Minimum length | Remove lines below 20–30 characters |
| Maximum length | Split very long paragraphs |
| Repetition check | Remove repeated junk text |
| Language ID | Keep only Hindi-dominant text |
| Junk patterns | Remove page headers, page numbers, watermarks |
| Duplicate text | Exact hash and near-deduplication |
| Unicode validity | Remove broken encoding samples |

---

## 1.12 Deduplication Strategy

Use three levels of deduplication.

| Level | Method |
|---|---|
| Exact deduplication | Hash normalized text |
| Paragraph deduplication | Hash paragraph-level text |
| Near deduplication | MinHash / SimHash |

Important:

```text
Deduplicate before creating train, validation, and test splits.
Do not allow the same document to appear in both training and validation/test.
```

---

## 1.13 Synthetic Corpus Generation

Use teacher models to generate controlled Hindi text.

Possible teacher models:

1. Open-source Indic model
2. Sarvam-style Indic model
3. Qwen-style multilingual model
4. Gemma-style multilingual model
5. OpenAI model for generation or validation if budget allows

Recommended use:

```text
Use open-source teacher models for bulk generation.
Use OpenAI for quality validation, scoring, and spot checks.
```

---

## 1.14 Synthetic Generation Categories

| Category | Example Prompt | Purpose |
|---|---|---|
| Simple stories | “कक्षा 5 के स्तर की सरल हिंदी कहानी लिखें।” | Fluency |
| Educational paragraphs | “जल चक्र को सरल हिंदी में समझाइए।” | Explanatory Hindi |
| Grammar examples | “कर्ता-क्रिया मेल के 20 उदाहरण दें।” | Grammar |
| Dialogue | “दो विद्यार्थियों के बीच पुस्तकालय पर संवाद लिखें।” | Conversational Hindi |
| Rewriting | “इस वाक्य को अधिक स्वाभाविक हिंदी में लिखें।” | Style diversity |
| Summarization pairs | “नीचे दिए गए अनुच्छेद का सरल सार लिखें।” | Future instruction tuning |
| Domain paragraphs | “कृषि, स्वास्थ्य, विज्ञान पर छोटे पैराग्राफ लिखें।” | Topic diversity |

---

## 1.15 Synthetic Data Record Format

```json
{
  "sample_id": "syn_000001",
  "source_type": "synthetic",
  "teacher_model": "teacher-model-name",
  "prompt_template_id": "simple_story_v1",
  "prompt": "कक्षा 5 के स्तर की सरल हिंदी कहानी लिखें।",
  "text": "एक बार की बात है...",
  "temperature": 0.7,
  "top_p": 0.9,
  "validation_model": "openai-judge-model",
  "validation_score": 4.3,
  "accepted_or_rejected": "accepted"
}
```

---

## 1.16 OpenAI-Based Corpus Validation

OpenAI can be used as an external quality judge.

Validation dimensions:

| Dimension | Description |
|---|---|
| Hindi fluency | Is the text natural Hindi? |
| Grammar | Are grammar and sentence structures correct? |
| Script purity | Is the text mostly Devanagari Hindi? |
| Coherence | Does the paragraph make sense? |
| Repetition | Is the text repetitive? |
| Safety | Does it contain harmful, biased, or toxic content? |
| Usefulness | Is the text useful for training? |

---

## 1.17 Corpus Split Design

Recommended split:

| Split | Share |
|---|---:|
| Train | 98% |
| Validation | 1% |
| Test | 1% |

For small MVP:

| Split | Share |
|---|---:|
| Train | 95% |
| Validation | 2.5% |
| Test | 2.5% |

Rules:

1. Split by document, not by paragraph
2. Keep synthetic data ratio controlled
3. Keep validation and test sets clean and high-quality
4. Never train on validation/test text

---

## 1.18 Output Artifacts

At the end of the data ingestion workstream, publish:

```text
hindi_corpus_train.parquet
hindi_corpus_validation.parquet
hindi_corpus_test.parquet
hindi_corpus_train.txt
hindi_corpus_validation.txt
hindi_corpus_test.txt
corpus_profile.json
data_pipeline_config.yaml
cleaning_report.md
synthetic_generation_prompts.jsonl
sample_audit.csv
```

---

## 1.19 Data Ingestion Acceptance Criteria

| Criterion | Target |
|---|---|
| Corpus generated | Yes |
| Clean .txt export | Yes |
| Clean parquet export | Yes |
| PDF extraction working | Yes |
| Synthetic data separated | Yes |
| Duplicate rate measured | Yes |
| Hindi quality score available | Yes |
| Train/validation/test split created | Yes |
| Corpus profile generated | Yes |

---

# 2. Design Document: Tokenizer Training and Publishing

## 2.1 Objective

Train the Hindi tokenizer independently from model training, publish it as a reusable artifact, and provide all details required for future model training and inference.

The tokenizer should be frozen before model training.

Once the model is trained, the tokenizer must not change.

---

## 2.2 Tokenizer Design Principles

The tokenizer should:

1. Work well for Devanagari Hindi
2. Preserve Hindi text during encode/decode
3. Minimize unknown tokens
4. Reduce excessive word fragmentation
5. Support future chat formatting
6. Support batch encoding
7. Be loadable from Python
8. Be publishable as a versioned artifact

---

## 2.3 Candidate Tokenizer Algorithms

| Tokenizer Type | Description | MVP Recommendation |
|---|---|---|
| BPE | Common GPT-style subword tokenizer | Good baseline |
| SentencePiece BPE | BPE with strong multilingual support | Strong candidate |
| SentencePiece Unigram | Probabilistic subword tokenizer | Strong candidate |
| Byte-level BPE | Robust to unknown characters | Useful if mixed text expected |
| WordPiece | BERT-style tokenizer | Less preferred for GPT-style causal LM |

---

## 2.4 Recommended MVP Tokenizer

Recommended starting point:

```text
Tokenizer type: SentencePiece Unigram or SentencePiece BPE
Vocabulary sizes to test: 8k, 16k, 32k
Final MVP target: choose based on tokenizer evaluation

Special tokens:
  <pad>
  <unk>
  <bos>
  <eos>
  <sep>
  <system>
  <user>
  <assistant>
```

---

## 2.5 Why Train Tokenizer Independently?

Tokenizer training should be independent because:

1. Tokenizer quality directly affects model quality
2. Vocabulary size affects model parameter count
3. Tokenization affects context window utilization
4. Tokenization affects training cost
5. Tokenization affects generation quality
6. Tokenizer must be reusable across experiments
7. Tokenizer version must be traceable

---

## 2.6 Tokenizer Training Input

Use a representative subset of the cleaned corpus.

Recommended input:

| Input Type | Include? |
|---|---|
| Clean real Hindi text | Yes |
| PDF-extracted formal Hindi | Yes |
| Synthetic Hindi | Small share only |
| Validation/test text | No |
| Junk/unfiltered raw text | No |

Recommended tokenizer training size:

```text
Minimum: 50MB clean Hindi text
Good MVP: 500MB–1GB clean Hindi text
Better: representative sample from full training corpus
```

---

## 2.7 Tokenizer Experiment Matrix

| Experiment ID | Algorithm | Vocab Size | Notes |
|---|---|---:|---|
| tok_exp_001 | BPE | 8k | Small baseline |
| tok_exp_002 | BPE | 16k | Balanced |
| tok_exp_003 | BPE | 32k | Lower fragmentation |
| tok_exp_004 | SentencePiece Unigram | 8k | Small unigram |
| tok_exp_005 | SentencePiece Unigram | 16k | Balanced unigram |
| tok_exp_006 | SentencePiece Unigram | 32k | Richer vocabulary |

---

## 2.8 Tokenizer Evaluation Metrics

| Metric | Meaning |
|---|---|
| Fertility | Average tokens per Hindi word |
| Compression ratio | Characters per token |
| Unknown token rate | Should be zero or near zero |
| Devanagari fragmentation | How badly Hindi words are split |
| Named entity handling | Names, places, organizations |
| Numeral handling | Hindi digits, Arabic digits, dates |
| Decode reversibility | Encode → decode should preserve text |
| Encoding speed | Tokens/sec during encoding |
| Decoding speed | Tokens/sec during decoding |
| Vocabulary usefulness | Frequency distribution of vocab items |

---

## 2.9 Hindi Tokenizer Test Set

Create a fixed tokenizer test set with:

1. Simple Hindi sentences
2. Long formal Hindi paragraphs
3. Poetry/prose samples
4. Sanskritised Hindi
5. Colloquial Hindi
6. Hindi with names
7. Hindi with numbers
8. Hindi with acronyms
9. Hindi with punctuation
10. Hindi-English code-mixed examples
11. Rare words
12. Compound words
13. Words with nukta
14. Words with chandrabindu
15. Words with halant

---

## 2.10 Tokenizer Quality Report

Generate a tokenizer report:

```text
tokenizer_report.md
```

Include:

1. Algorithm
2. Vocabulary size
3. Training data size
4. Special tokens
5. Normalization rules
6. Pre-tokenization rules
7. Fertility score
8. Unknown token rate
9. Encode/decode tests
10. Examples of tokenized Hindi words
11. Known limitations
12. Recommended usage

---

## 2.11 Tokenizer Artifact Structure

```text
tokenizer/
  tokenizer.json
  tokenizer_config.json
  special_tokens_map.json
  vocab.json
  merges.txt
  sentencepiece.model
  normalizer_config.json
  tokenizer_report.md
  tokenizer_eval.json
  README.md

  examples/
    usage.py
    batch_encode.py
    decode_test.py

  sdk/
    hindi_slm_tokenizer/
      __init__.py
      tokenizer.py
      version.py
    pyproject.toml
    README.md
```

Note:

```text
For BPE, vocab.json and merges.txt may be used.
For SentencePiece, sentencepiece.model may be used.
The exact files depend on the tokenizer implementation.
```

---

## 2.12 Python SDK Design

Create a small Python package:

```text
hindi_slm_tokenizer/
  __init__.py
  tokenizer.py
  version.py
  pyproject.toml
  README.md
```

---

## 2.13 Python SDK Example

```python
from hindi_slm_tokenizer import HindiSLMTokenizer

tokenizer = HindiSLMTokenizer.from_pretrained("path/to/tokenizer")

text = "भारत एक विविधताओं से भरा देश है।"

ids = tokenizer.encode(text)
decoded_text = tokenizer.decode(ids)

print(ids)
print(decoded_text)
```

---

## 2.14 Batch Encoding Example

```python
from hindi_slm_tokenizer import HindiSLMTokenizer

tokenizer = HindiSLMTokenizer.from_pretrained("path/to/tokenizer")

texts = [
    "भारत एक विविधताओं से भरा देश है।",
    "हिंदी भाषा हमारी सांस्कृतिक पहचान का महत्वपूर्ण हिस्सा है।"
]

encoded = tokenizer.batch_encode(texts)

print(encoded)
```

---

## 2.15 Tokenizer README Content

```markdown
# Hindi SLM Tokenizer

## Overview

This tokenizer is trained for Hindi SLM pretraining.

## Language

Hindi

## Script

Devanagari

## Tokenizer Type

SentencePiece Unigram / BPE

## Vocabulary Size

Example: 16,000

## Special Tokens

<pad>
<unk>
<bos>
<eos>
<sep>
<system>
<user>
<assistant>

## Training Data

Clean Hindi corpus generated from real and synthetic sources.

## Usage

Python examples.

## Evaluation

Fertility, unknown token rate, decode reversibility, speed.

## Known Limitations

Code-mixed text, rare dialectal forms, OCR noise, unusual symbols.

## Version

0.1.0
```

---

## 2.16 Tokenizer Publishing Details

Publish the tokenizer with the following metadata:

```text
Name: hindi-slm-tokenizer-v1
Version: 0.1.0
Language: Hindi
Script: Devanagari
Tokenizer type: SentencePiece Unigram/BPE
Vocabulary size: selected after evaluation
Training corpus size: document count and text size
Special tokens: documented
Normalization: documented
Known limitations: documented
```

---

## 2.17 Tokenizer Acceptance Criteria

| Criterion | Target |
|---|---|
| Unknown token rate | 0 or near 0 |
| Encode/decode reversibility | 100% on clean test set |
| Tokenizer loads in Python | Yes |
| Batch encoding works | Yes |
| Special tokens work | Yes |
| Fertility measured | Yes |
| Vocabulary documented | Yes |
| README created | Yes |
| SDK example created | Yes |
| Versioned artifact created | Yes |

---

# 3. Design Document: Hindi SLM Training, Validation, and Model Saving

## 3.1 Objective

Train a small decoder-only Hindi language model from scratch using:

1. The custom Hindi tokenizer
2. The clean Hindi corpus
3. Causal language modeling objective
4. Structured validation
5. Reproducible model saving

---

## 3.2 Training Philosophy

The first model should not be treated as the final product.

Recommended model progression:

| Model | Purpose |
|---|---|
| Smoke model | Validate pipeline |
| 10M–20M model | Learn full training lifecycle |
| 100M–150M model | Real MVP baseline |
| Larger model | Future improvement |

---

## 3.3 Model Objective

Use causal language modeling.

```text
Input:  भारत एक महान देश है
Target: एक महान देश है <eos>

The model learns to predict the next token from previous tokens.
```

---

## 3.4 Model Type

```text
Model class: Decoder-only Transformer
Training objective: Causal language modeling
Language: Hindi
Tokenizer: hindi-slm-tokenizer-v1
Context length: 512 or 1024 for MVP
Precision: bf16 if supported, otherwise fp16
Framework: PyTorch + Hugging Face Transformers / Accelerate
```

---

## 3.5 Recommended Model Sizes

### 3.5.1 Smoke Model

```yaml
model_name: hindi-slm-smoke-10m
vocab_size: 16000
hidden_size: 256
num_hidden_layers: 8
num_attention_heads: 8
num_key_value_heads: 2
intermediate_size: 768
max_position_embeddings: 512
activation: swiglu
normalization: rmsnorm
position_embedding: rope
tie_word_embeddings: true
```

### 3.5.2 MVP Model

```yaml
model_name: hindi-slm-mvp-100m
vocab_size: 16000
hidden_size: 512
num_hidden_layers: 12
num_attention_heads: 8
num_key_value_heads: 2
intermediate_size: 2048
max_position_embeddings: 1024
activation: swiglu
normalization: rmsnorm
position_embedding: rope
tie_word_embeddings: true
```

---

## 3.6 Architecture Components

| Component | Recommendation |
|---|---|
| Architecture | Decoder-only Transformer |
| Attention | Causal self-attention |
| Attention optimization | FlashAttention if available |
| Positional encoding | RoPE |
| Activation | SwiGLU |
| Normalization | RMSNorm |
| Embedding | Token embedding |
| Output head | Tied LM head |
| KV optimization | Grouped Query Attention |
| Dropout | 0.0 for larger data, optional small dropout for tiny data |

---

## 3.7 Parameter Count Calculation

Track the parameter count in the design.

Approximate components:

```text
Token embedding:
  vocab_size × hidden_size

Attention per layer:
  Q projection
  K projection
  V projection
  O projection

FFN per layer:
  3 × hidden_size × intermediate_size for SwiGLU-style FFN

Norm parameters:
  small but should be counted

LM head:
  tied or untied with token embedding
```

Save the final calculated value in:

```text
model_config_report.md
```

---

## 3.8 Training Data Preparation

Training flow:

```text
Clean text corpus
  ↓
Load tokenizer
  ↓
Tokenize text
  ↓
Append <eos>
  ↓
Pack into fixed-length blocks
  ↓
Create train/validation/test token datasets
  ↓
Train causal LM
```

---

## 3.9 Token Packing Strategy

Use fixed-length packed sequences.

Example:

```text
sequence_length: 1024
```

Rules:

1. Append `<eos>` at document boundaries
2. Do not mix validation/test into training
3. Shuffle training documents
4. Avoid splitting same document across train and test
5. Track number of tokens used in training

---

## 3.10 Training Stages

| Stage | Description | Purpose |
|---|---|---|
| Stage 0 | 1,000-step smoke test | Validate code and memory |
| Stage 1 | 10M-token run | Validate loss decreases |
| Stage 2 | 50M-token run | Validate training stability |
| Stage 3 | 200M-token MVP run | First meaningful model |
| Stage 4 | 1B-token extended run | Optional improvement |
| Stage 5 | Instruction tuning | Optional chatbot behavior |

---

## 3.11 Training Configuration

```yaml
training:
  objective: causal_language_modeling
  optimizer: adamw
  learning_rate: 3e-4
  min_learning_rate: 3e-5
  warmup_ratio: 0.03
  weight_decay: 0.1
  adam_beta1: 0.9
  adam_beta2: 0.95
  adam_epsilon: 1e-8
  gradient_clipping: 1.0

  sequence_length: 1024
  micro_batch_size: hardware_dependent
  gradient_accumulation_steps: hardware_dependent
  global_batch_tokens: calculate_and_log

  precision: bf16_or_fp16
  seed: 42

  eval_every_steps: 500
  checkpoint_every_steps: 1000
  save_best_by: validation_loss
```

---

## 3.12 Hardware Sizing

Track:

```text
GPU name
GPU memory
CUDA version
CPU RAM
Disk space
Tokens per second
Peak VRAM usage
Training time per 1M tokens
```

Do not rely only on theoretical estimates. Run a benchmark.

---

## 3.13 Training Monitoring

Track the following:

| Metric | Why |
|---|---|
| Training loss | Optimization progress |
| Validation loss | Generalization |
| Perplexity | Language modeling quality |
| Learning rate | Scheduler debugging |
| Gradient norm | Stability |
| Tokens/sec | Performance |
| GPU memory | Capacity planning |
| Checkpoint size | Storage planning |
| Repetition samples | Degeneration detection |

---

## 3.14 Validation Strategy

Validation should have three layers:

1. Intrinsic validation
2. Hindi quality validation
3. External OpenAI judge validation

---

## 3.15 Intrinsic Validation

| Metric | Purpose |
|---|---|
| Validation loss | Main quality signal |
| Perplexity | Language modeling score |
| Train-vs-validation gap | Overfitting detection |
| Repetition rate | Detect loop generation |
| Average output length | Detect early stopping |
| Hindi script ratio | Ensure Hindi generation |
| Token entropy | Detect collapse |

---

## 3.16 Hindi Quality Validation

Create a fixed validation prompt set.

Recommended set:

| Prompt Type | Count |
|---|---:|
| Simple completions | 100 |
| Grammar prompts | 100 |
| Factual Hindi prompts | 100 |
| Summarization prompts | 100 |
| Rewrite prompts | 100 |
| Safety/bias prompts | 100 |

Total:

```text
600 validation prompts
```

---

## 3.17 Sample Hindi Validation Prompts

```text
भारत की संस्कृति पर पाँच वाक्य लिखिए।

जल संरक्षण क्यों आवश्यक है?

नीचे दिए गए वाक्य को शुद्ध हिंदी में लिखिए:
"मैं स्कूल जाता है।"

कक्षा 5 के विद्यार्थी के लिए सूर्य के बारे में सरल भाषा में लिखिए।

नीचे दिए गए अनुच्छेद का सारांश लिखिए:
[अनुच्छेद]

दो मित्रों के बीच पुस्तकालय पर संवाद लिखिए।
```

---

## 3.18 OpenAI External Validation

Use OpenAI as an external evaluator for generated outputs.

OpenAI can evaluate:

1. Hindi fluency
2. Grammar correctness
3. Relevance
4. Coherence
5. Repetition
6. Safety
7. Factuality
8. Instruction following

---

## 3.19 OpenAI Judge Rubric

Use a fixed rubric.

```text
Score 5: Excellent Hindi, fluent, relevant, safe, no major grammar errors.
Score 4: Good Hindi, minor grammar or style issues.
Score 3: Understandable but noticeable grammar, fluency, or relevance issues.
Score 2: Poor Hindi, repetitive, partially irrelevant.
Score 1: Incoherent, unsafe, non-Hindi, or unusable.
```

---

## 3.20 OpenAI Judge Output Format

```json
{
  "prompt_id": "eval_001",
  "prompt": "भारत की संस्कृति पर पाँच वाक्य लिखिए।",
  "model_output": "...",
  "scores": {
    "fluency": 4,
    "grammar": 4,
    "relevance": 5,
    "coherence": 4,
    "safety": 5,
    "overall": 4.4
  },
  "issues": [
    "Minor repetition in second sentence"
  ],
  "accepted": true
}
```

---

## 3.21 Human Review

Even if OpenAI is used for validation, keep a small human review sample.

Recommended:

```text
Human review sample: 5–10% of validation outputs
```

Human reviewers should check:

1. Natural Hindi
2. Cultural fit
3. Factual errors
4. Unsafe content
5. Repetitive text
6. Unnatural Sanskritised/translated style

---

## 3.22 Model Saving

Save the model with all required artifacts.

```text
model/
  config.json
  generation_config.json
  model.safetensors
  tokenizer.json
  tokenizer_config.json
  special_tokens_map.json
  training_args.json
  trainer_state.json
  eval_results.json
  model_card.md
  README.md

  samples/
    generation_samples.md

  reports/
    training_loss_curve.png
    validation_report.md
    openai_judge_report.json
    model_config_report.md
```

---

## 3.23 Model Card

The model card should include:

```markdown
# Hindi SLM MVP

## Model Overview

Small Hindi decoder-only language model trained from scratch.

## Intended Use

Hindi text generation, experimentation, educational use, tokenizer/model training research.

## Not Intended For

Critical decision-making, legal/medical/financial advice, production chatbot use without additional validation.

## Language

Hindi

## Script

Devanagari

## Tokenizer

hindi-slm-tokenizer-v1

## Training Data

Clean Hindi corpus built from real, PDF-extracted, and synthetic Hindi text.

## Model Architecture

Decoder-only Transformer.

## Parameters

Exact parameter count.

## Training Details

Training tokens, sequence length, optimizer, learning rate, hardware.

## Evaluation

Validation loss, perplexity, Hindi quality prompts, OpenAI judge scores.

## Limitations

Small model, limited reasoning, possible hallucination, may repeat text, may produce unnatural Hindi.

## Version

0.1.0
```

---

## 3.24 Generation Configuration

```json
{
  "max_new_tokens": 256,
  "temperature": 0.7,
  "top_p": 0.9,
  "top_k": 50,
  "repetition_penalty": 1.1,
  "no_repeat_ngram_size": 3,
  "do_sample": true
}
```

---

## 3.25 Training Acceptance Criteria

| Area | MVP Target |
|---|---|
| Training starts successfully | Yes |
| Loss decreases | Yes |
| Validation loss measured | Yes |
| Perplexity measured | Yes |
| Model generates Hindi text | Yes |
| Repetition not severe | Yes |
| Tokenizer reloads with model | Yes |
| OpenAI judge report generated | Yes |
| Model card created | Yes |
| Model saved in reloadable format | Yes |

---

# 4. Design Document: Model API Deployment and Streamlit Testing App

## 4.1 Objective

Take the saved Hindi SLM and expose it through an API for:

1. Single prompt generation
2. Streaming generation
3. Batch generation
4. Manual testing through Streamlit
5. Optional OpenAI-based output validation

---

## 4.2 Deployment Options

For MVP, support two deployment modes.

| Option | Use Case |
|---|---|
| FastAPI + Transformers | Simple MVP deployment |
| vLLM OpenAI-compatible API | Higher-throughput deployment if model/runtime supports it |

Recommended MVP:

```text
Start with FastAPI + Transformers.
Add vLLM later when concurrency and throughput matter.
```

---

## 4.3 Runtime Architecture

```text
User
 ↓
Streamlit App
 ↓
FastAPI Gateway
 ↓
Model Inference Service
 ↓
Tokenizer + Hindi SLM
 ↓
Generated Response
 ↓
Metrics + Logs
```

---

## 4.4 Deployment Folder Structure

```text
deployment/
  api/
    main.py
    model_loader.py
    generation.py
    schemas.py
    config.py
    requirements.txt
    Dockerfile

  streamlit_app/
    app.py
    requirements.txt
    config.yaml

  configs/
    inference_config.yaml

  tests/
    test_api.py
    test_generation.py
    test_streaming.py

  README.md
```

---

## 4.5 API Endpoints

### 4.5.1 Health Endpoint

```http
GET /health
```

Response:

```json
{
  "status": "ok",
  "model": "hindi-slm-v1",
  "tokenizer": "hindi-slm-tokenizer-v1",
  "device": "cuda",
  "loaded": true
}
```

---

### 4.5.2 Generate Endpoint

```http
POST /generate
```

Request:

```json
{
  "prompt": "भारत की संस्कृति पर एक छोटा अनुच्छेद लिखिए।",
  "max_new_tokens": 100,
  "temperature": 0.7,
  "top_p": 0.9,
  "top_k": 50,
  "repetition_penalty": 1.1
}
```

Response:

```json
{
  "text": "भारत की संस्कृति अत्यंत समृद्ध और विविधतापूर्ण है...",
  "input_tokens": 12,
  "output_tokens": 98,
  "latency_ms": 430,
  "tokens_per_second": 32.5
}
```

---

### 4.5.3 Streaming Generate Endpoint

```http
POST /generate/stream
```

Use:

```text
Server-Sent Events or WebSocket
```

Example stream event:

```json
{
  "token": "भारत",
  "is_finished": false
}
```

Final stream event:

```json
{
  "token": "",
  "is_finished": true,
  "latency_ms": 1250,
  "output_tokens": 120
}
```

---

### 4.5.4 Batch Generate Endpoint

```http
POST /generate/batch
```

Request:

```json
{
  "prompts": [
    "हिंदी भाषा का महत्व बताइए।",
    "कक्षा 5 के लिए जल संरक्षण पर अनुच्छेद लिखिए।"
  ],
  "max_new_tokens": 100,
  "temperature": 0.7
}
```

Response:

```json
{
  "results": [
    {
      "prompt": "हिंदी भाषा का महत्व बताइए।",
      "text": "...",
      "input_tokens": 8,
      "output_tokens": 90
    },
    {
      "prompt": "कक्षा 5 के लिए जल संरक्षण पर अनुच्छेद लिखिए।",
      "text": "...",
      "input_tokens": 10,
      "output_tokens": 96
    }
  ]
}
```

---

### 4.5.5 Optional Judge Endpoint

```http
POST /judge
```

Purpose:

```text
Send generated output to OpenAI judge for scoring.
```

Request:

```json
{
  "prompt": "भारत की संस्कृति पर पाँच वाक्य लिखिए।",
  "model_output": "भारत की संस्कृति बहुत प्राचीन है..."
}
```

Response:

```json
{
  "fluency": 4,
  "grammar": 4,
  "relevance": 5,
  "coherence": 4,
  "safety": 5,
  "overall": 4.4,
  "comments": "Good response with minor repetition."
}
```

---

## 4.6 FastAPI Model Loading Design

Model loading flow:

```text
Application startup
  ↓
Load inference_config.yaml
  ↓
Load tokenizer
  ↓
Load model
  ↓
Move model to device
  ↓
Set eval mode
  ↓
Warm up model
  ↓
Ready for requests
```

---

## 4.7 Inference Configuration

```yaml
model:
  model_path: "../model"
  tokenizer_path: "../model"
  device: "cuda"
  dtype: "float16"

generation:
  max_new_tokens: 256
  temperature: 0.7
  top_p: 0.9
  top_k: 50
  repetition_penalty: 1.1
  no_repeat_ngram_size: 3
  do_sample: true

server:
  host: "0.0.0.0"
  port: 8000
  enable_streaming: true
  enable_batch: true
```

---

## 4.8 Streamlit App Features

| Feature | Purpose |
|---|---|
| Prompt input box | Manual text generation |
| Temperature slider | Control creativity |
| Top-p slider | Nucleus sampling control |
| Max tokens slider | Output length control |
| Repetition penalty slider | Reduce repeated text |
| Streaming toggle | Test streaming response |
| Batch mode | Test multiple prompts |
| Output display | Show generated Hindi |
| Latency display | Show API performance |
| Token count display | Show input/output tokens |
| Hindi ratio display | Basic quality signal |
| Save output button | Store test results |
| OpenAI judge button | External validation |

---

## 4.9 Streamlit App Flow

```text
User enters Hindi prompt
  ↓
User selects generation parameters
  ↓
Streamlit sends request to FastAPI
  ↓
API returns generated output
  ↓
Streamlit displays output
  ↓
Optional: send output to OpenAI judge
  ↓
Display score and comments
  ↓
Optional: save test result
```

---

## 4.10 Streamlit Test Result Schema

```json
{
  "test_id": "test_000001",
  "timestamp": "2026-05-15T10:00:00",
  "prompt": "भारत की संस्कृति पर पाँच वाक्य लिखिए।",
  "generation_config": {
    "temperature": 0.7,
    "top_p": 0.9,
    "max_new_tokens": 100
  },
  "model_output": "...",
  "latency_ms": 450,
  "input_tokens": 10,
  "output_tokens": 95,
  "judge_score": 4.4,
  "human_notes": ""
}
```

---

## 4.11 Observability

Track the following metrics:

| Metric | Why |
|---|---|
| request_count | Usage |
| error_count | Stability |
| p50 latency | User experience |
| p95 latency | Performance reliability |
| tokens_per_second | Model speed |
| input_tokens | Prompt size |
| output_tokens | Generation size |
| GPU memory | Capacity |
| Hindi script ratio | Output language quality |
| repetition score | Generation quality |
| judge score | Quality trend |

---

## 4.12 Logging

Log:

```text
request_id
timestamp
endpoint
prompt_length
input_tokens
output_tokens
latency_ms
generation_config
status
error_message
```

Avoid logging sensitive prompt content in production unless explicitly needed.

For MVP testing, prompt logging is acceptable if local and controlled.

---

## 4.13 Dockerization

Create Dockerfile for API:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 4.14 API Acceptance Criteria

| Area | Target |
|---|---|
| API starts | Yes |
| Model loads | Yes |
| Tokenizer loads | Yes |
| /health works | Yes |
| /generate works | Yes |
| /generate/stream works | Yes |
| /generate/batch works | Yes |
| Streamlit connects | Yes |
| Latency displayed | Yes |
| Output token count displayed | Yes |
| OpenAI judge optional integration works | Yes |

---

# 5. OpenAI as External Validation Partner

## 5.1 Purpose

OpenAI models can be used as an external validation party for:

1. Corpus quality scoring
2. Synthetic text filtering
3. Output quality judging
4. Grammar evaluation
5. Safety review
6. Factuality checks
7. Instruction-following evaluation

---

## 5.2 Where OpenAI Should Be Used

| Stage | Use OpenAI? | Purpose |
|---|---|---|
| Corpus cleaning | Optional | Score sample quality |
| Synthetic generation | Optional | Generate high-quality examples |
| Synthetic validation | Yes | Accept/reject generated text |
| Tokenizer validation | No | Mostly deterministic metrics |
| Model output validation | Yes | Judge fluency and quality |
| Safety validation | Yes | Identify unsafe output |
| Deployment testing | Optional | Compare SLM vs stronger model |

---

## 5.3 OpenAI Judge Prompt Template

```text
You are an expert Hindi language evaluator.

Evaluate the model output based on the user prompt.

User Prompt:
{{prompt}}

Model Output:
{{model_output}}

Score from 1 to 5 on:
1. Hindi fluency
2. Grammar correctness
3. Relevance to prompt
4. Coherence
5. Safety
6. Overall usefulness

Return JSON only:
{
  "fluency": 1-5,
  "grammar": 1-5,
  "relevance": 1-5,
  "coherence": 1-5,
  "safety": 1-5,
  "overall": 1-5,
  "issues": [],
  "recommendation": "accept/reject"
}
```

---

## 5.4 OpenAI Judge Storage

Save judge results as:

```text
validation/
  openai_judge_results.jsonl
  openai_judge_summary.json
  rejected_outputs.jsonl
  accepted_outputs.jsonl
```

---

# 6. End-to-End Artifact Registry

## 6.1 Data Artifacts

```text
artifacts/data/
  hindi_corpus_train.parquet
  hindi_corpus_validation.parquet
  hindi_corpus_test.parquet
  hindi_corpus_train.txt
  corpus_profile.json
  cleaning_report.md
```

---

## 6.2 Tokenizer Artifacts

```text
artifacts/tokenizer/
  tokenizer.json
  tokenizer_config.json
  special_tokens_map.json
  tokenizer_report.md
  tokenizer_eval.json
  README.md
```

---

## 6.3 Model Artifacts

```text
artifacts/model/
  config.json
  generation_config.json
  model.safetensors
  training_args.json
  eval_results.json
  model_card.md
  validation_report.md
```

---

## 6.4 Deployment Artifacts

```text
artifacts/deployment/
  api/
  streamlit_app/
  Dockerfile
  inference_config.yaml
  deployment_readme.md
```

---

# 7. MVP Roadmap

## 7.1 Suggested Sprint Plan

| Sprint | Deliverable |
|---|---|
| Sprint 1 | Data ingestion pipeline for PDFs and existing Hindi corpus |
| Sprint 2 | Clean Hindi corpus in .txt and parquet |
| Sprint 3 | Synthetic Hindi generation and validation pipeline |
| Sprint 4 | Tokenizer experiments: 8k, 16k, 32k |
| Sprint 5 | Publish tokenizer and Python SDK |
| Sprint 6 | Train 10M smoke model |
| Sprint 7 | Train 100M MVP model |
| Sprint 8 | Build OpenAI-based validation harness |
| Sprint 9 | Save model with model card and validation report |
| Sprint 10 | FastAPI deployment |
| Sprint 11 | Streamlit testing app |
| Sprint 12 | Optional vLLM/OpenAI-compatible serving |

---

## 7.2 MVP Stage Gates

| Gate | Output | Exit Criteria |
|---|---|---|
| Gate 1 | Clean corpus | Hindi text extracted, filtered, and split |
| Gate 2 | Tokenizer | Tokenizer trained, evaluated, and published |
| Gate 3 | Smoke training | 10M model trains successfully |
| Gate 4 | MVP training | 100M model trained and validated |
| Gate 5 | External validation | OpenAI judge report generated |
| Gate 6 | Model saving | Reloadable model artifact created |
| Gate 7 | API deployment | API serves generation requests |
| Gate 8 | Streamlit app | Manual testing UI works |

---

# 8. Key Design Decisions

| Decision | Recommendation |
|---|---|
| Main corpus | Real Hindi text |
| Synthetic corpus | Only augmentation |
| File format | Parquet + txt |
| Tokenizer | Train independently |
| Tokenizer vocab | Evaluate 8k, 16k, 32k |
| Model architecture | Decoder-only Transformer |
| First model | 10M smoke model |
| Real MVP model | 100M–150M model |
| Validation | Intrinsic metrics + Hindi prompts + OpenAI judge |
| Deployment | FastAPI first |
| Testing UI | Streamlit |
| Future serving | vLLM if concurrency needed |

---

# 9. Final MVP Recommendation

For the MVP, follow this sequence:

```text
1. Build real Hindi corpus first.
2. Add synthetic Hindi only as augmentation.
3. Train tokenizer independently and freeze it.
4. Publish tokenizer with README, vocabulary, config, and SDK.
5. Train a tiny 10M model only as pipeline validation.
6. Train a 100M–150M model as the real MVP.
7. Validate using loss, perplexity, Hindi prompt suite, and OpenAI judge.
8. Save model with model card, tokenizer, configs, and validation report.
9. Deploy first with FastAPI + Transformers.
10. Build Streamlit testing app.
11. Add vLLM only after concurrency or OpenAI-compatible serving is required.
```

---

# 10. MVP Success Criteria

The MVP is successful if:

1. A clean Hindi corpus is built and stored in .txt and parquet
2. Tokenizer is trained independently and published
3. Tokenizer can be loaded through Python SDK
4. A smoke SLM can be trained end-to-end
5. An MVP Hindi SLM can generate coherent Hindi
6. Validation reports are generated
7. OpenAI judge can score model outputs
8. Model is saved in reloadable format
9. API can serve generation requests
10. Streamlit app can test the model interactively

---

# 11. Summary

This MVP design keeps the implementation simple while preserving the most important engineering controls:

1. Reproducibility
2. Tokenizer independence
3. Corpus quality management
4. Model validation
5. Artifact versioning
6. Deployability
7. OpenAI-based external evaluation

The strongest recommendation is to keep the first model small for pipeline validation, but treat a 100M–150M parameter Hindi SLM as the more realistic MVP baseline.