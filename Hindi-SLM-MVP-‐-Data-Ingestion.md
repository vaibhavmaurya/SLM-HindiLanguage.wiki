# Design Document: Hindi SLM Data Ingestion and Corpus Preparation

## 1. Objective

The objective of this workstream is to build a clean, compressed, training-ready Hindi corpus for training a Hindi Small Language Model from scratch.

The ingestion design will handle two primary inputs:

1. Existing Hindi language corpus from AI4Bharat Sangraha.
2. User-provided Hindi PDFs.

The output of this workstream should be directly usable for:

1. Tokenizer training.
2. SLM pretraining.
3. Validation and test split creation.
4. Future corpus expansion.

---

## 2. Updated Design Decisions

| Area | Updated Decision |
|---|---|
| PDF download | Out of scope. PDFs will be provided manually by the user. |
| PDF extraction | In scope. Text will be extracted from provided PDFs. |
| PDF cleaning | In scope. Extracted PDF text will be cleaned using an open-source model through Ollama. |
| Cleaning model | Qwen3 through Ollama can be used for Hindi text cleanup. |
| Sangraha corpus | Use as the primary base Hindi corpus. |
| Synthetic text generation | Out of scope for ingestion MVP. |
| Final storage | Store final corpus as compressed Parquet and compressed text or JSONL shards. |
| Training readiness | Final files should be directly loadable by training pipelines. |

---

## 3. High-Level Ingestion Architecture

```text
                         ┌─────────────────────────────┐
                         │ AI4Bharat Sangraha           │
                         │ verified Hindi corpus        │
                         └──────────────┬──────────────┘
                                        │
                                        ▼
                              ┌──────────────────┐
                              │ Sangraha Loader  │
                              └────────┬─────────┘
                                       │
                                       ▼
┌──────────────────────┐      ┌──────────────────────────┐
│ User-provided PDFs   │─────▶│ Raw PDF Landing Zone      │
└──────────────────────┘      └────────────┬─────────────┘
                                           │
                                           ▼
                              ┌──────────────────────────┐
                              │ PDF Text Extraction      │
                              │ PyMuPDF / pdfplumber     │
                              └────────────┬─────────────┘
                                           │
                                           ▼
                              ┌──────────────────────────┐
                              │ Model-assisted Cleaning  │
                              │ Ollama + Qwen3           │
                              └────────────┬─────────────┘
                                           │
                                           ▼
                              ┌──────────────────────────┐
                              │ Normalization Layer      │
                              │ Unicode, whitespace,     │
                              │ paragraph cleanup        │
                              └────────────┬─────────────┘
                                           │
                                           ▼
                              ┌──────────────────────────┐
                              │ Quality Filtering        │
                              │ Hindi ratio, length,     │
                              │ junk detection           │
                              └────────────┬─────────────┘
                                           │
                                           ▼
                              ┌──────────────────────────┐
                              │ Deduplication            │
                              │ Exact + near duplicate   │
                              └────────────┬─────────────┘
                                           │
                                           ▼
                              ┌──────────────────────────┐
                              │ Corpus Splitter          │
                              │ Train / validation / test│
                              └────────────┬─────────────┘
                                           │
                                           ▼
                              ┌──────────────────────────┐
                              │ Compressed Corpus Store  │
                              │ Parquet / JSONL / TXT    │
                              └──────────────────────────┘
```

---

## 4. Source Scope

## 4.1 Sangraha Hindi Corpus

Sangraha will remain the primary corpus source.

```python
from datasets import load_dataset

dataset = load_dataset(
    "ai4bharat/sangraha",
    data_dir="verified/hin"
)
```

Recommended usage:

| Usage | Recommendation |
|---|---|
| Base Hindi corpus | Use Sangraha as the main corpus. |
| Cleaning | Apply light deterministic normalization only. |
| LLM-based rewriting | Avoid for Sangraha. It is already curated and should not be unnecessarily rewritten. |
| Deduplication | Perform exact and near deduplication. |
| Storage | Store in compressed Parquet and training text shards. |

---

## 4.2 User-Provided PDFs

PDFs will be manually downloaded and placed into the raw landing folder.

The ingestion pipeline will not be responsible for discovering or downloading PDFs.

```text
data/raw/pdf/
  source_001/
    original.pdf
    metadata.json

  source_002/
    original.pdf
    metadata.json
```

Each PDF should have a metadata file.

```json
{
  "source_id": "pdf_000001",
  "source_name": "Hindi Grammar Notes",
  "file_name": "hindi_grammar_notes.pdf",
  "source_category": "grammar",
  "provided_by": "user",
  "license_or_usage_note": "user-provided",
  "language": "hi",
  "script": "Devanagari",
  "notes": "User-provided PDF for Hindi corpus enrichment"
}
```

---

## 5. PDF Ingestion Flow

```text
User provides PDF
        ↓
Register PDF metadata
        ↓
Extract raw text from PDF
        ↓
Split text by page and paragraph
        ↓
Clean extracted text using Ollama + Qwen3
        ↓
Validate cleaned output
        ↓
Normalize text
        ↓
Apply Hindi quality filters
        ↓
Deduplicate against PDF corpus and Sangraha
        ↓
Store cleaned PDF corpus
```

---

## 6. PDF Text Extraction Design

PDF extraction should happen before model-based cleanup.

Recommended extraction libraries:

| Library | Usage |
|---|---|
| PyMuPDF | Primary PDF text extraction |
| pdfplumber | Alternative extraction for layout-sensitive PDFs |
| Tesseract OCR | Optional fallback only for scanned PDFs |
| pandas / polars | Structuring extracted records |
| pyarrow | Writing compressed Parquet files |

### 6.1 Extracted PDF Schema

```text
pdf_record_id
source_id
source_file_name
page_number
block_id
raw_text
char_count
extraction_method
ocr_used
created_at
ingestion_run_id
```

Example output:

```text
data/extracted/pdf/
  pdf_extracted_pages.parquet
  pdf_extracted_blocks.parquet
```

---

## 7. Model-Assisted PDF Text Cleaning

After raw text extraction, the extracted text should be cleaned using a local open-source model through Ollama.

Recommended model:

```bash
ollama run qwen3
```

or explicitly:

```bash
ollama run qwen3:8b
```

The model should be used carefully.

The goal is **cleaning**, not creative rewriting.

---

## 8. PDF Cleaning Principles

The model should only perform conservative cleaning.

Allowed:

1. Fix broken line breaks.
2. Remove page headers and footers.
3. Remove page numbers.
4. Remove obvious OCR noise.
5. Join broken Hindi sentences.
6. Normalize spacing.
7. Remove repeated boilerplate.
8. Preserve original meaning.
9. Preserve Hindi wording as much as possible.

Not allowed:

1. Summarization.
2. Translation.
3. Rephrasing in a new style.
4. Adding missing facts.
5. Converting formal Hindi into casual Hindi.
6. Removing meaningful Sanskritized, Urdu-origin, or regional Hindi words.
7. Generating new content.

---

## 9. Cleaning Prompt Template

Use a strict prompt for every extracted text chunk.

```text
You are cleaning Hindi text extracted from a PDF for language model pretraining.

Your task:
- Clean extraction noise only.
- Preserve the original meaning.
- Preserve the original Hindi wording as much as possible.
- Remove page numbers, headers, footers, broken line breaks, repeated boilerplate, and OCR artifacts.
- Do not summarize.
- Do not translate.
- Do not add new information.
- Do not rewrite creatively.
- Return only the cleaned Hindi text.

Input text:
{{raw_text}}

Cleaned Hindi text:
```

---

## 10. Chunking Strategy for Qwen3 Cleaning

PDF text should be chunked before sending to Ollama.

Recommended chunking:

| Parameter | Recommendation |
|---|---|
| Chunk unit | Page or paragraph group |
| Max input size | 2,000 to 6,000 characters per chunk |
| Overlap | 100 to 300 characters only if sentence continuity is needed |
| Preserve page metadata | Yes |
| Preserve chunk sequence | Yes |
| Large chapters | Split into smaller semantic blocks |
| Output validation | Required |

Even if the selected model supports a large context window, smaller chunks are safer for deterministic corpus cleaning.

---

## 11. Ollama Cleaning API Example

```python
import requests


def clean_text_with_ollama(raw_text: str, model: str = "qwen3") -> str:
    prompt = f"""
You are cleaning Hindi text extracted from a PDF for language model pretraining.

Rules:
- Clean extraction noise only.
- Preserve original meaning.
- Preserve original Hindi wording as much as possible.
- Remove page numbers, headers, footers, broken line breaks, repeated boilerplate, and OCR artifacts.
- Do not summarize.
- Do not translate.
- Do not add new information.
- Do not rewrite creatively.
- Return only the cleaned Hindi text.

Input text:
{raw_text}

Cleaned Hindi text:
"""

    response = requests.post(
        "http://localhost:11434/api/generate",
        json={
            "model": model,
            "prompt": prompt,
            "stream": False,
            "options": {
                "temperature": 0.0,
                "top_p": 0.9,
                "repeat_penalty": 1.05
            }
        },
        timeout=180
    )

    response.raise_for_status()
    return response.json()["response"].strip()
```

---

## 12. Model-Cleaned Text Validation

Because an LLM is being used in the cleaning path, every cleaned output should be validated.

| Validation Check | Purpose |
|---|---|
| Empty output check | Ensure model did not return blank text |
| Length ratio check | Ensure output is not heavily compressed |
| Devanagari ratio | Ensure Hindi text remains dominant |
| Hallucination risk check | Detect if output is much longer than input |
| Repetition check | Detect model loops |
| Language check | Ensure output did not become English |
| Meaning preservation sampling | Manual spot check for selected records |

Recommended validation rules:

```yaml
model_cleaning_validation:
  min_output_char_count: 30
  min_output_to_input_length_ratio: 0.50
  max_output_to_input_length_ratio: 1.20
  min_devanagari_ratio: 0.60
  reject_if_output_empty: true
  reject_if_repeated_lines: true
  reject_if_contains_prompt_echo: true
```

If validation fails, keep the raw extracted text in quarantine instead of adding it to the final corpus.

---

## 13. Corpus Normalization

After model-assisted cleaning, apply deterministic normalization.

```text
cleaned_by_model
        ↓
unicode normalization
        ↓
whitespace cleanup
        ↓
punctuation normalization
        ↓
paragraph segmentation
        ↓
quality filtering
```

Normalization rules:

| Rule | Description |
|---|---|
| Unicode normalization | Normalize Hindi Unicode representation |
| Whitespace cleanup | Remove extra spaces, tabs, and repeated newlines |
| Paragraph cleanup | Keep meaningful paragraph boundaries |
| Danda handling | Preserve Hindi danda `।` |
| Quote cleanup | Normalize inconsistent quotes |
| Symbol cleanup | Remove decorative symbols |
| URL handling | Remove or preserve based on config |
| Table fragment handling | Reject meaningless fragments |
| Repeated line removal | Remove duplicate headers and footers |

---

## 14. Unified Corpus Schema

Both Sangraha and cleaned PDF text should be converted into one common schema.

```text
record_id
document_id
paragraph_id
source_type
source_name
source_dataset
source_file_name
source_url_or_path
page_number
raw_text
cleaned_text
final_text
language
script
char_count
word_count
estimated_token_count
devanagari_ratio
latin_ratio
digit_ratio
symbol_ratio
quality_score
cleaning_method
cleaning_model
cleaning_model_version
cleaning_status
dedup_hash
near_dedup_cluster_id
split_name
created_at
ingestion_run_id
```

For Sangraha:

```text
source_type = "huggingface_dataset"
source_name = "ai4bharat/sangraha"
source_dataset = "verified/hin"
cleaning_method = "deterministic_normalization"
cleaning_model = null
final_text = normalized Sangraha text
```

For PDFs:

```text
source_type = "pdf"
source_name = source metadata name
cleaning_method = "ollama_model_assisted"
cleaning_model = "qwen3"
final_text = model-cleaned and normalized PDF text
```

---

## 15. Storage Design

The final corpus should be stored in two layers.

---

## 15.1 System-of-Record Corpus

Use compressed Parquet as the main corpus storage format.

```text
data/final/parquet/
  train/
    train-00000-of-00020.parquet
    train-00001-of-00020.parquet

  validation/
    validation-00000-of-00001.parquet

  test/
    test-00000-of-00001.parquet
```

Recommended compression:

```text
Parquet compression: zstd
Row group size: 128MB to 512MB
Shard size: 256MB to 1GB
```

Why Parquet:

1. Preserves metadata.
2. Supports compression.
3. Can be loaded directly by Hugging Face Datasets.
4. Supports large-scale processing.
5. Works well for reproducible training pipelines.

---

## 15.2 Training-Ready Text Corpus

Create compressed plain text or JSONL shards for direct model training.

```text
data/final/training_text/
  train/
    train-00000.txt.gz
    train-00001.txt.gz
    train-00002.txt.gz

  validation/
    validation-00000.txt.gz

  test/
    test-00000.txt.gz
```

Alternative JSONL format:

```text
data/final/training_jsonl/
  train/
    train-00000.jsonl.gz
    train-00001.jsonl.gz

  validation/
    validation-00000.jsonl.gz

  test/
    test-00000.jsonl.gz
```

Recommended JSONL record:

```json
{
  "text": "यह अंतिम साफ किया गया हिंदी पाठ है।",
  "source_type": "pdf",
  "document_id": "pdf_000001",
  "record_id": "pdf_000001_p001_b0001"
}
```

---

## 16. Recommended Final Corpus Formats

| Format | File Type | Purpose |
|---|---|---|
| Parquet + zstd | `.parquet` | Main corpus with metadata |
| TXT + gzip | `.txt.gz` | Tokenizer training and simple pretraining |
| JSONL + gzip | `.jsonl.gz` | Training with metadata-aware loaders |
| Manifest JSON | `.json` | Reproducibility and file tracking |

---

## 17. Compressed File Naming Standard

```text
hindi_corpus_v001_train_00000.parquet
hindi_corpus_v001_train_00001.parquet
hindi_corpus_v001_validation_00000.parquet
hindi_corpus_v001_test_00000.parquet

hindi_corpus_v001_train_00000.txt.gz
hindi_corpus_v001_train_00001.txt.gz
hindi_corpus_v001_validation_00000.txt.gz
hindi_corpus_v001_test_00000.txt.gz

hindi_corpus_v001_manifest.json
hindi_corpus_v001_profile.json
```

---

## 18. Corpus Manifest

Every final corpus release should include a manifest.

```json
{
  "corpus_version": "hindi_corpus_v001",
  "created_at": "2026-05-15T00:00:00Z",
  "language": "hi",
  "script": "Devanagari",
  "sources": [
    {
      "source_name": "ai4bharat/sangraha",
      "source_type": "huggingface_dataset",
      "source_dataset": "verified/hin"
    },
    {
      "source_name": "user_provided_pdfs",
      "source_type": "pdf"
    }
  ],
  "cleaning": {
    "sangraha": "deterministic_normalization",
    "pdf": "ollama_model_assisted_cleaning",
    "pdf_cleaning_model": "qwen3"
  },
  "compression": {
    "parquet": "zstd",
    "text": "gzip",
    "jsonl": "gzip"
  },
  "splits": {
    "train": 0.98,
    "validation": 0.01,
    "test": 0.01
  },
  "files": [
    {
      "path": "data/final/parquet/train/hindi_corpus_v001_train_00000.parquet",
      "split": "train",
      "format": "parquet",
      "compression": "zstd",
      "sha256": "..."
    }
  ]
}
```

---

## 19. Updated Folder Structure

```text
data/
  raw/
    huggingface/
      sangraha/
        verified_hin/

    pdf/
      pdf_000001/
        original.pdf
        metadata.json

      pdf_000002/
        original.pdf
        metadata.json

  extracted/
    pdf/
      pdf_extracted_pages.parquet
      pdf_extracted_blocks.parquet

  model_cleaned/
    pdf/
      pdf_model_cleaned.parquet
      rejected_model_outputs.parquet

  normalized/
    sangraha_normalized.parquet
    pdf_normalized.parquet

  filtered/
    sangraha_filtered.parquet
    pdf_filtered.parquet

  deduplicated/
    hindi_corpus_deduplicated.parquet

  final/
    parquet/
      train/
      validation/
      test/

    training_text/
      train/
      validation/
      test/

    training_jsonl/
      train/
      validation/
      test/

  reports/
    corpus_profile.json
    source_summary.csv
    quality_report.md
    duplicate_report.csv
    rejected_samples.csv
    model_cleaning_report.csv
    split_report.json
    manifest.json

  configs/
    ingestion_config.yaml
    pdf_extraction_config.yaml
    model_cleaning_config.yaml
    quality_filter_config.yaml
    export_config.yaml
```

---

## 20. Configuration Design

---

## 20.1 ingestion_config.yaml

```yaml
project:
  name: hindi-slm-corpus
  corpus_version: hindi_corpus_v001

sources:
  sangraha:
    enabled: true
    dataset_name: ai4bharat/sangraha
    data_dir: verified/hin
    split: train
    streaming: false

  pdf:
    enabled: true
    input_dir: data/raw/pdf
    require_metadata_json: true

runtime:
  batch_size: 10000
  random_seed: 42
```

---

## 20.2 pdf_extraction_config.yaml

```yaml
pdf_extraction:
  primary_engine: pymupdf
  fallback_engine: pdfplumber
  ocr_enabled: false
  extract_by: page
  preserve_page_number: true
  min_page_text_chars: 30
```

---

## 20.3 model_cleaning_config.yaml

```yaml
model_cleaning:
  enabled: true
  engine: ollama
  model: qwen3
  endpoint: http://localhost:11434/api/generate

  generation_options:
    temperature: 0.0
    top_p: 0.9
    repeat_penalty: 1.05

  chunking:
    max_input_chars: 6000
    overlap_chars: 200
    split_on_paragraph: true

  validation:
    min_output_char_count: 30
    min_output_to_input_length_ratio: 0.50
    max_output_to_input_length_ratio: 1.20
    min_devanagari_ratio: 0.60
    reject_if_output_empty: true
    reject_if_prompt_echo: true
    reject_if_repeated_lines: true
```

---

## 20.4 export_config.yaml

```yaml
exports:
  parquet:
    enabled: true
    compression: zstd
    shard_size_mb: 512

  text:
    enabled: true
    compression: gzip
    one_document_per_line: false
    separator: "\n\n"

  jsonl:
    enabled: true
    compression: gzip
    include_metadata: true

splits:
  train: 0.98
  validation: 0.01
  test: 0.01
  split_level: document
  random_seed: 42
```

---

## 21. Training Readiness

The final compressed corpus should be directly loadable.

### 21.1 Load Parquet Directly

```python
from datasets import load_dataset

dataset = load_dataset(
    "parquet",
    data_files={
        "train": "data/final/parquet/train/*.parquet",
        "validation": "data/final/parquet/validation/*.parquet",
        "test": "data/final/parquet/test/*.parquet"
    }
)
```

---

### 21.2 Load Compressed JSONL Directly

```python
from datasets import load_dataset

dataset = load_dataset(
    "json",
    data_files={
        "train": "data/final/training_jsonl/train/*.jsonl.gz",
        "validation": "data/final/training_jsonl/validation/*.jsonl.gz",
        "test": "data/final/training_jsonl/test/*.jsonl.gz"
    }
)
```

---

### 21.3 Use Text Files for Tokenizer Training

```python
from tokenizers import Tokenizer
from tokenizers.trainers import BpeTrainer

files = [
    "data/final/training_text/train/train-00000.txt.gz",
    "data/final/training_text/train/train-00001.txt.gz"
]
```

---

## 22. Updated Component List

| Component | Purpose |
|---|---|
| `sangraha_loader.py` | Load Sangraha Hindi corpus |
| `pdf_registry.py` | Validate user-provided PDFs and metadata |
| `pdf_extractor.py` | Extract text from PDFs |
| `ollama_cleaner.py` | Clean extracted PDF text using Qwen3 |
| `cleaning_validator.py` | Validate model-cleaned output |
| `text_normalizer.py` | Apply deterministic text normalization |
| `quality_filter.py` | Apply Hindi quality rules |
| `deduplicator.py` | Remove exact and near duplicates |
| `corpus_splitter.py` | Create train, validation, and test splits |
| `corpus_exporter.py` | Export compressed Parquet, TXT, and JSONL |
| `manifest_generator.py` | Generate corpus manifest and checksums |
| `run_ingestion.py` | End-to-end orchestration script |

---

## 23. MVP Acceptance Criteria

| Criterion | Target |
|---|---|
| Sangraha Hindi corpus can be loaded | Yes |
| User-provided PDFs can be registered | Yes |
| PDF text can be extracted | Yes |
| Extracted PDF text can be cleaned through Ollama + Qwen3 | Yes |
| Model-cleaned text is validated before acceptance | Yes |
| Sangraha and PDF text use a unified schema | Yes |
| Corpus is normalized and quality-filtered | Yes |
| Duplicate and near-duplicate content is removed | Yes |
| Train, validation, and test splits are created at document level | Yes |
| Final corpus is stored as compressed Parquet | Yes |
| Final corpus is also exported as `.txt.gz` or `.jsonl.gz` | Yes |
| Manifest and corpus profile are generated | Yes |
| Final files can be loaded directly into training code | Yes |

---

## 24. Updated Summary

The revised ingestion design is simple and practical.

PDF download and source discovery are removed from scope. The user will provide PDFs manually.

The ingestion pipeline will:

1. Load Sangraha verified Hindi corpus.
2. Accept user-provided PDFs.
3. Extract raw text from PDFs.
4. Clean extracted PDF text using Ollama + Qwen3.
5. Validate cleaned text to avoid hallucination or unwanted rewriting.
6. Normalize and quality-filter all corpus text.
7. Deduplicate across Sangraha and PDFs.
8. Create train, validation, and test splits.
9. Store the final corpus as compressed Parquet, compressed text, and optionally compressed JSONL.
10. Generate manifest and quality reports.

The final corpus will be stored in a training-ready format and can be consumed directly by tokenizer training and SLM pretraining pipelines.

---

## 25. References

- Hugging Face Dataset: `https://huggingface.co/datasets/ai4bharat/sangraha`
- Sangraha Dataset Loader:

```python
from datasets import load_dataset

dataset = load_dataset("ai4bharat/sangraha", data_dir="verified/hin")
```

- Ollama Qwen3 Model: `https://ollama.com/library/qwen3`