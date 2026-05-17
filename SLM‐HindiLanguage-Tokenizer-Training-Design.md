# Design Document: Hindi SLM Tokenizer Training and Publishing

## 1. Objective

The objective of this workstream is to train, validate, package, version, and publish a Hindi tokenizer for a Hindi Small Language Model trained from scratch.

This tokenizer will be used consistently across:

1. SLM pretraining.
2. Validation and evaluation.
3. Future fine-tuning.
4. Inference API.
5. Application testing.
6. Future model releases.

The tokenizer must be trained once, validated properly, versioned, and frozen before model pretraining starts.

Once the SLM model is trained with a tokenizer, the tokenizer becomes part of the model contract. Changing the tokenizer later can break model compatibility because the model embedding layer depends on the tokenizer vocabulary size and token IDs.

---

## 2. Scope

This document covers only the tokenizer workstream.

In scope:

1. Tokenizer training using Sangraha Hindi Parquet files.
2. Tokenizer vocabulary size decision.
3. Tokenizer algorithm decision.
4. Tokenizer training implementation.
5. Tokenizer validation.
6. Tokenizer comparison.
7. Tokenizer packaging.
8. Tokenizer publishing.
9. Tokenizer usage through Python SDK-style loading.
10. Tokenizer integration with model configuration.

Out of scope for now:

1. PDF corpus.
2. JSONL corpus.
3. Synthetic data.
4. Instruction-tuning data.
5. Chat template finalization.
6. RLHF or preference data.
7. Model pretraining.
8. Inference API implementation.

---

## 3. Position in the Overall SLM Pipeline

```text
Data Ingestion and Corpus Preparation
        ↓
Sangraha Hindi Parquet Corpus
        ↓
Tokenizer Training and Publishing
        ↓
Frozen Tokenizer Artifact
        ↓
SLM Model Configuration
        ↓
SLM Pretraining
        ↓
Model Validation
        ↓
Model Publishing and Deployment
```

The tokenizer is the bridge between Hindi text and model training tensors.

The tokenizer converts Hindi text into token IDs.

The model learns over these token IDs during pretraining.

---

## 4. Input Corpus for Tokenizer Training

For now, the tokenizer will be trained only on the Sangraha Hindi corpus stored in Parquet format.

Expected input location:

```text
data/final/parquet/train/*.parquet
```

Alternative raw Sangraha location:

```text
data/raw/huggingface/sangraha/verified_hin/train/*.parquet
```

Recommended input column:

```text
text
```

Expected schema:

```text
doc_id
text
```

If the ingested Parquet files use a different schema, map the final Hindi text column to `text` before tokenizer training.

---

## 5. Core Design Decisions

| Decision Area | Recommendation |
|---|---|
| Corpus source | Sangraha verified Hindi Parquet train files |
| Training input format | Parquet |
| Training text column | `text` |
| Tokenizer type | Subword tokenizer |
| Recommended algorithm | Unigram |
| Implementation library | Hugging Face `tokenizers` |
| Publishing format | Hugging Face-compatible tokenizer artifact |
| Primary artifact | `tokenizer.json` |
| Initial vocabulary size | 32,000 |
| Vocabulary experiments | 24k, 32k, 48k |
| Normalization | Unicode NFKC |
| Lowercasing | No |
| Pre-tokenizer | Metaspace |
| Decoder | Metaspace |
| Special tokens | Minimal and stable |
| Publishing target | Hugging Face model repository or GitHub release |
| Tokenizer versioning | Immutable before model pretraining |

---

## 6. Tokenizer Algorithm Decision

## 6.1 Recommended Algorithm: Unigram

Use a Unigram subword tokenizer for the first Hindi SLM tokenizer.

Why Unigram is recommended:

1. Hindi has rich morphology.
2. Hindi words can have multiple suffixes and compound forms.
3. A subword tokenizer handles unseen words better than a word-level tokenizer.
4. A Unigram tokenizer works well for multilingual and non-English language modeling.
5. It can learn meaningful Hindi subword units.
6. It avoids extreme sequence length explosion compared to character-level tokenization.
7. It is suitable for SentencePiece-like Hindi tokenization.

Recommended tokenizer style:

```text
Unigram + NFKC Normalization + Metaspace Pre-tokenizer
```

---

## 6.2 Why Not Word-Level Tokenization?

Word-level tokenization is not recommended.

| Problem | Impact |
|---|---|
| Very large vocabulary | Increases embedding size unnecessarily |
| Many rare Hindi words | Creates high unknown-token risk |
| Inflected words | Poor generalization |
| Compound words | Poor handling |
| Names and places | Frequent unknown tokens |
| Domain vocabulary | Weak robustness |

Example:

```text
प्रशिक्षण
प्रशिक्षित
प्रशिक्षकों
प्रशिक्षार्थियों
```

A word-level tokenizer may treat these as completely separate tokens.

A subword tokenizer can learn reusable pieces.

---

## 6.3 Why Not Character-Level Tokenization?

Character-level tokenization is not recommended for the first version.

| Problem | Impact |
|---|---|
| Long sequences | Reduces effective context length |
| Slower training | More tokens for same text |
| Harder learning | Model must compose every word from characters |
| Inefficient inference | More tokens generated per response |

Example:

```text
भारत एक महान देश है।
```

A character-level tokenizer may convert this into many small units, increasing sequence length.

---

## 6.4 Why Not Byte-Level BPE as Primary?

Byte-level BPE is robust but is not the first recommendation for this Hindi-first SLM.

| Benefit | Concern |
|---|---|
| Handles any text | Vocabulary is harder to inspect |
| Avoids unknown tokens | Hindi tokens may become less readable |
| Robust for noisy data | Can split Devanagari text unintuitively |
| Good for mixed text | May not be optimal for Hindi-focused training |

Byte-level BPE can be tested later, but for the MVP tokenizer, Unigram with Metaspace is cleaner and easier to inspect.

---

## 7. Vocabulary Size Decision

## 7.1 Recommended Initial Vocabulary Size

Use:

```text
vocab_size = 32000
```

This is a balanced vocabulary size for a Hindi SLM.

It gives enough capacity for:

1. Common Hindi words.
2. Frequent Hindi subwords.
3. Devanagari word pieces.
4. Sanskritized Hindi vocabulary.
5. Urdu-origin Hindi vocabulary written in Devanagari.
6. Names.
7. Numbers.
8. Common English acronyms found inside Hindi text.

---

## 7.2 Vocabulary Size Experiments

Train at least three tokenizer variants before freezing the final one.

| Tokenizer Version | Vocabulary Size | Expected Behavior |
|---|---:|---|
| `hindi_unigram_24k_v001` | 24,000 | Smaller vocabulary, more word splitting |
| `hindi_unigram_32k_v001` | 32,000 | Balanced default |
| `hindi_unigram_48k_v001` | 48,000 | Larger vocabulary, fewer splits, larger embedding layer |

Recommended decision:

```text
Start with 32k.
Compare with 24k and 48k.
Freeze the best tokenizer before model pretraining.
```

---

## 7.3 Vocabulary Size Impact on Model Parameters

The tokenizer vocabulary size directly affects the model embedding layer.

Formula:

```text
Embedding parameters = vocab_size × hidden_size
```

Example with hidden size 768:

| Vocabulary Size | Embedding Parameters |
|---:|---:|
| 24,000 | 18,432,000 |
| 32,000 | 24,576,000 |
| 48,000 | 36,864,000 |

A larger vocabulary can reduce sequence length but increases the model parameter count.

A smaller vocabulary saves parameters but may split Hindi words too aggressively.

For the first model, 32k is the best practical default.

---

## 8. How Much Sangraha Data Should Be Used?

Tokenizer training does not need the entire corpus.

It needs a representative sample of the corpus.

The objective is not to train the language model here. The objective is to learn a strong vocabulary and subword segmentation strategy.

---

## 8.1 Recommended Data Size by Stage

| Stage | Suggested Data Size | Purpose |
|---|---:|---|
| Smoke test | 100 MB to 500 MB | Validate code and pipeline |
| First experimental tokenizer | 1 GB to 2 GB | Quickly compare tokenizer settings |
| MVP tokenizer | 2 GB to 5 GB | Good first tokenizer for Hindi SLM |
| Strong tokenizer | 5 GB to 10 GB | Better vocabulary coverage |
| Larger production tokenizer | 10 GB to 20 GB | Use if compute and time allow |
| Full corpus | Not required initially | Expensive and usually unnecessary for tokenizer training |

Recommended first serious run:

```text
Use 5 GB of representative Sangraha Hindi text.
```

Recommended comparison run:

```text
Train 24k, 32k, and 48k tokenizers on the same 5 GB sample.
```

If time and compute allow, train the final selected tokenizer again on:

```text
10 GB to 20 GB representative sample
```

---

## 8.2 Why Not Use the Entire Corpus Initially?

Using the entire Sangraha Hindi corpus for tokenizer training may not be necessary.

Reasons:

1. Tokenizer training is about vocabulary discovery, not language learning.
2. A representative sample is usually enough.
3. Full corpus training can take much longer.
4. Debugging becomes harder on very large runs.
5. Tokenizer comparison becomes slow.
6. Smaller experiments help validate design faster.

Recommended approach:

```text
Step 1: Train on 500 MB for smoke test.
Step 2: Train 24k, 32k, 48k variants on 5 GB.
Step 3: Select best configuration.
Step 4: Optionally retrain final tokenizer on 10 GB to 20 GB.
Step 5: Freeze tokenizer.
```

---

## 8.3 Sampling Strategy from Parquet

The tokenizer corpus should be sampled from the Sangraha Parquet train folder.

Sampling principles:

1. Use only high-quality Hindi text.
2. Avoid empty records.
3. Avoid extremely short records.
4. Avoid extremely long records as single training lines.
5. Shuffle documents before sampling.
6. Keep the sample deterministic using a random seed.
7. Save the sample manifest for reproducibility.

Recommended sample size:

```yaml
tokenizer_training_sample:
  smoke_test_size_gb: 0.5
  experiment_size_gb: 5
  final_size_gb: 10
  random_seed: 42
```

---

## 9. Special Token Design

## 9.1 Required Special Tokens

Use a small and stable set of special tokens.

| Token | Purpose | Recommended ID |
|---|---|---:|
| `<pad>` | Padding for batches | 0 |
| `<unk>` | Unknown token fallback | 1 |
| `<s>` | Beginning of sequence | 2 |
| `</s>` | End of sequence | 3 |

---

## 9.2 Future-Ready Optional Tokens

Reserve a few tokens for future chat or instruction tuning.

| Token | Purpose |
|---|---|
| `<|system|>` | Future system message role |
| `<|user|>` | Future user message role |
| `<|assistant|>` | Future assistant message role |
| `<|end|>` | Future message boundary |

Recommended special token list:

```python
SPECIAL_TOKENS = [
    "<pad>",
    "<unk>",
    "<s>",
    "</s>",
    "<|system|>",
    "<|user|>",
    "<|assistant|>",
    "<|end|>"
]
```

Do not add too many special tokens in the base tokenizer.

Every special token consumes a vocabulary slot.

Special tokens that are not used in pretraining may remain poorly trained.

---

## 10. Hindi Normalization Decision

## 10.1 Unicode Normalization

Use Unicode NFKC normalization.

Recommended:

```text
normalizer = NFKC
```

Purpose:

1. Standardize Unicode representation.
2. Reduce duplicate representations of similar text.
3. Improve consistency across corpus records.
4. Reduce vocabulary fragmentation.

---

## 10.2 Lowercasing Decision

Do not lowercase the corpus.

Reasons:

1. Hindi Devanagari has no uppercase/lowercase distinction.
2. English acronyms may appear inside Hindi text.
3. Names, abbreviations, and technical terms should remain intact.

Examples to preserve:

```text
AI
UPI
GST
ISRO
WHO
NASA
```

---

## 10.3 Character Preservation

The tokenizer should preserve:

1. Hindi matras.
2. Nukta characters.
3. Devanagari punctuation.
4. Danda `।`
5. Double danda `॥`
6. Devanagari digits if present.
7. Common Latin acronyms.
8. Common mathematical symbols if present.
9. Common punctuation.

Do not strip meaningful Hindi characters.

---

## 11. Pre-Tokenizer Decision

## 11.1 Recommended: Metaspace

Use Metaspace as the primary pre-tokenizer.

Metaspace replaces spaces with a visible marker such as:

```text
▁
```

This makes subword boundaries easier to inspect.

Example:

```text
Input:
भारत एक महान देश है।

Possible tokens:
▁भारत
▁एक
▁महान
▁देश
▁है
।
```

Benefits:

1. Hindi-friendly.
2. Easy to inspect.
3. SentencePiece-like behavior.
4. Clean decoding.
5. Good for whitespace-aware subword tokenization.

---

## 11.2 Decoder Decision

Use Metaspace decoder.

```text
decoder = Metaspace
```

The decoder should convert the `▁` marker back into spaces during decoding.

---

## 12. Tokenizer Training Architecture

```text
Sangraha Parquet Train Folder
        ↓
Parquet File Reader
        ↓
Text Column Extractor
        ↓
Corpus Sampler
        ↓
Text Normalization
        ↓
Tokenizer Training Iterator
        ↓
Unigram Tokenizer Trainer
        ↓
Tokenizer Artifact Directory
        ↓
Tokenizer Validation Suite
        ↓
Tokenizer Comparison Report
        ↓
Final Tokenizer Selection
        ↓
Tokenizer Packaging
        ↓
Tokenizer Publishing
```

---

## 13. Folder Structure

```text
tokenizer/
  configs/
    tokenizer_training_config.yaml
    tokenizer_validation_config.yaml
    publish_config.yaml

  scripts/
    prepare_tokenizer_sample.py
    train_tokenizer.py
    validate_tokenizer.py
    compare_tokenizers.py
    package_tokenizer.py
    publish_tokenizer.py

  samples/
    smoke_test/
      sangraha_tokenizer_sample_500mb.txt

    experiment/
      sangraha_tokenizer_sample_5gb.txt

    final/
      sangraha_tokenizer_sample_10gb.txt

  artifacts/
    hindi_unigram_24k_v001/
    hindi_unigram_32k_v001/
    hindi_unigram_48k_v001/

  final/
    hindi_slm_tokenizer_v001/

  reports/
    hindi_unigram_24k_v001_report.json
    hindi_unigram_32k_v001_report.json
    hindi_unigram_48k_v001_report.json
    tokenizer_comparison_report.md
```

Final tokenizer artifact:

```text
tokenizer/final/hindi_slm_tokenizer_v001/
  tokenizer.json
  tokenizer_config.json
  special_tokens_map.json
  added_tokens.json
  tokenizer_metadata.json
  tokenizer_training_config.yaml
  tokenizer_validation_report.json
  tokenizer_comparison_report.md
  README.md
  VERSION
  checksums.json
```

---

## 14. Tokenizer Training Configuration

```yaml
project:
  name: hindi-slm-tokenizer
  tokenizer_version: hindi_slm_tokenizer_v001

input:
  parquet_train_folder: data/final/parquet/train
  text_column: text
  file_pattern: "*.parquet"

sampling:
  enabled: true
  random_seed: 42

  smoke_test:
    enabled: true
    target_size_gb: 0.5
    output_file: tokenizer/samples/smoke_test/sangraha_tokenizer_sample_500mb.txt

  experiment:
    enabled: true
    target_size_gb: 5
    output_file: tokenizer/samples/experiment/sangraha_tokenizer_sample_5gb.txt

  final:
    enabled: true
    target_size_gb: 10
    output_file: tokenizer/samples/final/sangraha_tokenizer_sample_10gb.txt

text_filters:
  min_char_count: 30
  max_char_count: 5000
  min_devanagari_ratio: 0.60
  remove_empty_text: true
  normalize_unicode: true

tokenizer:
  algorithm: unigram
  vocab_size: 32000
  normalizer: nfkc
  pre_tokenizer: metaspace
  decoder: metaspace
  max_piece_length: 24
  n_sub_iterations: 2

special_tokens:
  pad_token: "<pad>"
  unk_token: "<unk>"
  bos_token: "<s>"
  eos_token: "</s>"
  additional_special_tokens:
    - "<|system|>"
    - "<|user|>"
    - "<|assistant|>"
    - "<|end|>"

output:
  artifact_dir: tokenizer/final/hindi_slm_tokenizer_v001
  save_tokenizer_json: true
  save_hf_config: true
  create_checksums: true
```

---

## 15. Sample Preparation from Sangraha Parquet

## 15.1 Purpose

Before training the tokenizer, prepare a clean representative text sample from the Sangraha Parquet train folder.

The sample should be:

1. Hindi-dominant.
2. Clean.
3. Representative.
4. Deterministic.
5. Reproducible.
6. Saved as plain text for tokenizer training.

---

## 15.2 Sample Preparation Rules

| Rule | Recommendation |
|---|---|
| Input | Sangraha Parquet train files |
| Text column | `text` |
| Minimum text length | 30 characters |
| Maximum text length | 5000 characters per line |
| Unicode normalization | NFKC |
| Hindi filter | Minimum Devanagari ratio 0.60 |
| Sampling seed | 42 |
| Initial sample size | 5 GB |
| Final sample size | 10 GB if compute allows |
| Output format | Plain text |
| One record per line | Yes |

---

## 15.3 Sample Preparation Script

```python
from pathlib import Path
import random
import unicodedata

import pyarrow.parquet as pq
from tqdm import tqdm


def devanagari_ratio(text: str) -> float:
    chars = [ch for ch in text if not ch.isspace()]
    if not chars:
        return 0.0

    devanagari_chars = [
        ch for ch in chars
        if "\u0900" <= ch <= "\u097F"
    ]

    return len(devanagari_chars) / len(chars)


def normalize_text(text: str) -> str:
    text = unicodedata.normalize("NFKC", text)
    text = " ".join(text.split())
    return text.strip()


def is_valid_hindi_text(
    text: str,
    min_char_count: int = 30,
    max_char_count: int = 5000,
    min_devanagari_ratio: float = 0.60
) -> bool:
    if not text:
        return False

    if len(text) < min_char_count:
        return False

    if len(text) > max_char_count:
        return False

    if devanagari_ratio(text) < min_devanagari_ratio:
        return False

    return True


def prepare_tokenizer_sample_from_parquet(
    parquet_folder: str,
    output_file: str,
    text_column: str = "text",
    target_size_gb: float = 5.0,
    random_seed: int = 42
):
    parquet_folder = Path(parquet_folder)
    output_file = Path(output_file)
    output_file.parent.mkdir(parents=True, exist_ok=True)

    target_size_bytes = int(target_size_gb * 1024 * 1024 * 1024)

    parquet_files = list(parquet_folder.glob("*.parquet"))

    if not parquet_files:
        raise FileNotFoundError(f"No Parquet files found in {parquet_folder}")

    random.seed(random_seed)
    random.shuffle(parquet_files)

    written_bytes = 0
    written_records = 0

    with open(output_file, "w", encoding="utf-8") as out:
        for parquet_file in tqdm(parquet_files, desc="Reading Parquet files"):
            table = pq.read_table(parquet_file, columns=[text_column])
            column = table[text_column]

            for value in column:
                if value is None:
                    continue

                text = value.as_py()

                if not isinstance(text, str):
                    continue

                text = normalize_text(text)

                if not is_valid_hindi_text(text):
                    continue

                line = text + "\n"
                encoded = line.encode("utf-8")

                out.write(line)

                written_bytes += len(encoded)
                written_records += 1

                if written_bytes >= target_size_bytes:
                    break

            if written_bytes >= target_size_bytes:
                break

    report = {
        "output_file": str(output_file),
        "target_size_gb": target_size_gb,
        "actual_size_gb": written_bytes / (1024 * 1024 * 1024),
        "written_records": written_records,
        "random_seed": random_seed
    }

    return report


if __name__ == "__main__":
    report = prepare_tokenizer_sample_from_parquet(
        parquet_folder="data/final/parquet/train",
        output_file="tokenizer/samples/experiment/sangraha_tokenizer_sample_5gb.txt",
        text_column="text",
        target_size_gb=5.0,
        random_seed=42
    )

    print(report)
```

---

## 16. Tokenizer Training Implementation

## 16.1 Install Dependencies

```bash
pip install tokenizers transformers pyarrow pyyaml tqdm
```

---

## 16.2 Training Script: Unigram + Metaspace

```python
from pathlib import Path
import json

from tokenizers import Tokenizer
from tokenizers import models
from tokenizers import normalizers
from tokenizers import pre_tokenizers
from tokenizers import decoders
from tokenizers import trainers
from transformers import PreTrainedTokenizerFast


SPECIAL_TOKENS = [
    "<pad>",
    "<unk>",
    "<s>",
    "</s>",
    "<|system|>",
    "<|user|>",
    "<|assistant|>",
    "<|end|>"
]


def read_text_file(file_path: str):
    with open(file_path, "r", encoding="utf-8") as f:
        for line in f:
            line = line.strip()
            if line:
                yield line


def train_hindi_unigram_tokenizer(
    input_file: str,
    output_dir: str,
    vocab_size: int = 32000,
    model_max_length: int = 2048
):
    output_dir = Path(output_dir)
    output_dir.mkdir(parents=True, exist_ok=True)

    tokenizer = Tokenizer(models.Unigram())

    tokenizer.normalizer = normalizers.NFKC()

    tokenizer.pre_tokenizer = pre_tokenizers.Metaspace(
        replacement="▁",
        add_prefix_space=True
    )

    tokenizer.decoder = decoders.Metaspace(
        replacement="▁",
        add_prefix_space=True
    )

    trainer = trainers.UnigramTrainer(
        vocab_size=vocab_size,
        special_tokens=SPECIAL_TOKENS,
        unk_token="<unk>",
        max_piece_length=24,
        n_sub_iterations=2
    )

    tokenizer.train_from_iterator(
        read_text_file(input_file),
        trainer=trainer
    )

    tokenizer_json_path = output_dir / "tokenizer.json"
    tokenizer.save(str(tokenizer_json_path), pretty=True)

    hf_tokenizer = PreTrainedTokenizerFast(
        tokenizer_file=str(tokenizer_json_path),
        pad_token="<pad>",
        unk_token="<unk>",
        bos_token="<s>",
        eos_token="</s>",
        additional_special_tokens=[
            "<|system|>",
            "<|user|>",
            "<|assistant|>",
            "<|end|>"
        ],
        model_max_length=model_max_length
    )

    hf_tokenizer.save_pretrained(str(output_dir))

    metadata = {
        "tokenizer_version": output_dir.name,
        "algorithm": "unigram",
        "normalizer": "NFKC",
        "pre_tokenizer": "Metaspace",
        "decoder": "Metaspace",
        "vocab_size": len(hf_tokenizer),
        "model_max_length": model_max_length,
        "special_tokens": SPECIAL_TOKENS,
        "training_input_file": input_file
    }

    with open(output_dir / "tokenizer_metadata.json", "w", encoding="utf-8") as f:
        json.dump(metadata, f, ensure_ascii=False, indent=2)

    return hf_tokenizer


if __name__ == "__main__":
    train_hindi_unigram_tokenizer(
        input_file="tokenizer/samples/experiment/sangraha_tokenizer_sample_5gb.txt",
        output_dir="tokenizer/artifacts/hindi_unigram_32k_v001",
        vocab_size=32000,
        model_max_length=2048
    )
```

---

## 17. Training Multiple Tokenizer Variants

Train three tokenizer variants using the same sample.

```python
from train_tokenizer import train_hindi_unigram_tokenizer


TOKENIZER_EXPERIMENTS = [
    {
        "name": "hindi_unigram_24k_v001",
        "vocab_size": 24000
    },
    {
        "name": "hindi_unigram_32k_v001",
        "vocab_size": 32000
    },
    {
        "name": "hindi_unigram_48k_v001",
        "vocab_size": 48000
    }
]


if __name__ == "__main__":
    input_file = "tokenizer/samples/experiment/sangraha_tokenizer_sample_5gb.txt"

    for experiment in TOKENIZER_EXPERIMENTS:
        train_hindi_unigram_tokenizer(
            input_file=input_file,
            output_dir=f"tokenizer/artifacts/{experiment['name']}",
            vocab_size=experiment["vocab_size"],
            model_max_length=2048
        )
```

---

## 18. Tokenizer Validation Design

Tokenizer validation is mandatory before publishing.

Validation should answer:

1. Does the tokenizer preserve Hindi text?
2. Does encode-decode round trip work?
3. Is the unknown-token rate low?
4. Is tokenization efficient?
5. Does it handle mixed Hindi-English text?
6. Does it handle punctuation, digits, and acronyms?
7. Does it avoid over-fragmenting common Hindi words?
8. Are special tokens preserved correctly?
9. Does the tokenizer load using Hugging Face `AutoTokenizer`?

---

## 19. Validation Metrics

| Metric | Meaning | Desired Direction |
|---|---|---|
| Unknown token rate | Percentage of `<unk>` tokens | Lower is better |
| Characters per token | Compression efficiency | Higher is better |
| Tokens per sentence | Sequence efficiency | Lower is better |
| Tokens per word | Word fragmentation | Lower is better |
| Round-trip success | Decode should preserve text meaning | Higher is better |
| Devanagari coverage | Coverage of Hindi characters | Higher is better |
| Special token integrity | Special tokens should not split | Required |
| Loadability | Tokenizer loads with `AutoTokenizer` | Required |

---

## 20. Suggested Validation Thresholds

```yaml
validation_thresholds:
  max_unk_rate: 0.001
  max_avg_tokens_per_hindi_word: 2.5
  min_roundtrip_success_rate: 0.99
  min_devanagari_character_coverage: 0.995
  max_special_token_split_failures: 0
```

For a good tokenizer, the `<unk>` rate should be close to zero on clean Hindi validation text.

---

## 21. Validation Test Set

Create a dedicated validation file.

```text
tokenizer/validation/hindi_validation_sentences.txt
```

Example validation sentences:

```text
भारत एक लोकतांत्रिक गणराज्य है।
हिंदी भारत की प्रमुख भाषाओं में से एक है।
कृत्रिम बुद्धिमत्ता आज के समय की एक महत्वपूर्ण तकनीक है।
राम ने कहा, “मैं कल विद्यालय जाऊँगा।”
कृषि उत्पादन में जल प्रबंधन की भूमिका अत्यंत महत्वपूर्ण है।
UPI भुगतान प्रणाली भारत में बहुत लोकप्रिय हो गई है।
वर्ष 2026 में यह मॉडल हिंदी भाषा के लिए प्रशिक्षित किया जा रहा है।
संविधान, शिक्षा, स्वास्थ्य और कृषि भारत के विकास में महत्वपूर्ण भूमिका निभाते हैं।
```

---

## 22. Validation Script

```python
import json
from pathlib import Path

from transformers import AutoTokenizer


def load_lines(path: str):
    with open(path, "r", encoding="utf-8") as f:
        return [line.strip() for line in f if line.strip()]


def validate_tokenizer(
    tokenizer_dir: str,
    validation_file: str,
    report_path: str
):
    tokenizer = AutoTokenizer.from_pretrained(tokenizer_dir)

    texts = load_lines(validation_file)

    total_tokens = 0
    total_unk = 0
    total_chars = 0
    total_words = 0
    roundtrip_success = 0
    total_examples = 0
    special_token_failures = []

    unk_id = tokenizer.unk_token_id

    for text in texts:
        encoded = tokenizer(
            text,
            add_special_tokens=False
        )

        input_ids = encoded["input_ids"]
        decoded = tokenizer.decode(
            input_ids,
            skip_special_tokens=True
        )

        total_examples += 1
        total_tokens += len(input_ids)
        total_chars += len(text)
        total_words += max(1, len(text.split()))

        total_unk += sum(
            1 for token_id in input_ids
            if token_id == unk_id
        )

        if decoded.replace(" ", "") == text.replace(" ", ""):
            roundtrip_success += 1

    for token in tokenizer.all_special_tokens:
        pieces = tokenizer.tokenize(token)
        if pieces != [token]:
            special_token_failures.append({
                "special_token": token,
                "pieces": pieces
            })

    report = {
        "tokenizer_dir": tokenizer_dir,
        "validation_file": validation_file,
        "total_examples": total_examples,
        "total_tokens": total_tokens,
        "total_characters": total_chars,
        "total_words": total_words,
        "unk_rate": total_unk / max(1, total_tokens),
        "characters_per_token": total_chars / max(1, total_tokens),
        "tokens_per_word": total_tokens / max(1, total_words),
        "roundtrip_success_rate": roundtrip_success / max(1, total_examples),
        "special_token_failures": special_token_failures,
        "vocab_size": len(tokenizer),
        "pad_token": tokenizer.pad_token,
        "unk_token": tokenizer.unk_token,
        "bos_token": tokenizer.bos_token,
        "eos_token": tokenizer.eos_token,
        "pad_token_id": tokenizer.pad_token_id,
        "unk_token_id": tokenizer.unk_token_id,
        "bos_token_id": tokenizer.bos_token_id,
        "eos_token_id": tokenizer.eos_token_id
    }

    Path(report_path).parent.mkdir(parents=True, exist_ok=True)

    with open(report_path, "w", encoding="utf-8") as f:
        json.dump(report, f, ensure_ascii=False, indent=2)

    return report


if __name__ == "__main__":
    report = validate_tokenizer(
        tokenizer_dir="tokenizer/artifacts/hindi_unigram_32k_v001",
        validation_file="tokenizer/validation/hindi_validation_sentences.txt",
        report_path="tokenizer/reports/hindi_unigram_32k_v001_report.json"
    )

    print(json.dumps(report, ensure_ascii=False, indent=2))
```

---

## 23. Tokenizer Comparison Design

Compare the 24k, 32k, and 48k tokenizers.

```text
hindi_unigram_24k_v001
hindi_unigram_32k_v001
hindi_unigram_48k_v001
```

Comparison metrics:

| Metric | 24k | 32k | 48k | Decision Logic |
|---|---:|---:|---:|---|
| Unknown token rate | | | | Must be near zero |
| Characters per token | | | | Higher is usually better |
| Tokens per word | | | | Lower is usually better |
| Tokens per sentence | | | | Lower is better |
| Round-trip success | | | | Must be high |
| Special token failures | | | | Must be zero |
| Embedding size impact | Low | Medium | High | Lower is cheaper |
| Vocabulary interpretability | | | | Manual review |
| Final recommendation | | | | Choose balanced option |

Recommended default:

```text
Select hindi_unigram_32k_v001 unless 24k or 48k clearly performs better.
```

---

## 24. Manual Vocabulary Inspection

Automated metrics are not enough.

Manually inspect the learned vocabulary.

Check whether common Hindi words and subwords are represented well.

Examples:

```text
भारत
हिंदी
भाषा
कृषि
विद्यालय
प्रशिक्षण
सरकार
महत्वपूर्ण
प्रौद्योगिकी
कृत्रिम
बुद्धिमत्ता
लोकतंत्र
संविधान
समाज
विकास
```

Check for over-fragmentation.

Bad signs:

```text
क
ृ
त
्
र
ि
म
```

Some small pieces are normal, but very common words should not always split into characters.

Good signs:

```text
▁भारत
▁हिंदी
▁भाषा
▁कृषि
▁विद्यालय
▁प्रशिक्षण
```

---

## 25. Tokenizer Artifact Design

Final artifact directory:

```text
tokenizer/final/hindi_slm_tokenizer_v001/
  tokenizer.json
  tokenizer_config.json
  special_tokens_map.json
  added_tokens.json
  tokenizer_metadata.json
  tokenizer_training_config.yaml
  tokenizer_validation_report.json
  tokenizer_comparison_report.md
  README.md
  VERSION
  checksums.json
```

Artifact explanation:

| File | Purpose |
|---|---|
| `tokenizer.json` | Main serialized tokenizer |
| `tokenizer_config.json` | Hugging Face tokenizer configuration |
| `special_tokens_map.json` | Special token mapping |
| `added_tokens.json` | Additional tokens if generated |
| `tokenizer_metadata.json` | Project-specific tokenizer metadata |
| `tokenizer_training_config.yaml` | Training reproducibility |
| `tokenizer_validation_report.json` | Validation results |
| `tokenizer_comparison_report.md` | Final selection evidence |
| `README.md` | Usage documentation |
| `VERSION` | Tokenizer version |
| `checksums.json` | File integrity checksums |

---

## 26. Tokenizer README Template

```markdown
# Hindi SLM Tokenizer v001

This tokenizer was trained for a Hindi Small Language Model from scratch.

## Tokenizer Summary

| Field | Value |
|---|---|
| Language | Hindi |
| Script | Devanagari |
| Algorithm | Unigram |
| Normalization | NFKC |
| Pre-tokenizer | Metaspace |
| Decoder | Metaspace |
| Vocabulary Size | 32,000 |
| Corpus Source | Sangraha verified Hindi Parquet train files |
| Version | hindi_slm_tokenizer_v001 |

## Special Tokens

| Token | Purpose |
|---|---|
| `<pad>` | Padding |
| `<unk>` | Unknown token |
| `<s>` | Beginning of sequence |
| `</s>` | End of sequence |
| `<|system|>` | Future system message role |
| `<|user|>` | Future user message role |
| `<|assistant|>` | Future assistant message role |
| `<|end|>` | Message boundary |

## Usage

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("your-username/hindi-slm-tokenizer-v001")

text = "भारत एक विविधताओं से भरा देश है।"

encoded = tokenizer(text)
decoded = tokenizer.decode(encoded["input_ids"])

print(encoded["input_ids"])
print(decoded)
```

## Training Corpus

The tokenizer was trained on a representative sample from the Sangraha Hindi Parquet train folder.

## Validation

See `tokenizer_validation_report.json`.

## Version

This tokenizer version should be frozen before SLM pretraining starts.
```

---

## 27. Publishing Decision

## 27.1 Publishing Targets

Recommended publishing targets:

| Target | Purpose |
|---|---|
| Hugging Face model repository | Primary tokenizer distribution |
| GitHub release | Versioned engineering artifact |
| Local artifact store | Backup and reproducibility |

Recommended repository name:

```text
hindi-slm-tokenizer-v001
```

Example full repository:

```text
vaibhavmaurya/hindi-slm-tokenizer-v001
```

Use a private repository initially.

Make it public only when the corpus usage and licensing posture are clear.

---

## 27.2 Publishing with Hugging Face

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained(
    "tokenizer/final/hindi_slm_tokenizer_v001"
)

tokenizer.push_to_hub(
    "hindi-slm-tokenizer-v001",
    private=True
)
```

---

## 27.3 Publishing with `huggingface_hub`

```python
from huggingface_hub import HfApi

api = HfApi()

api.create_repo(
    repo_id="vaibhavmaurya/hindi-slm-tokenizer-v001",
    repo_type="model",
    private=True,
    exist_ok=True
)

api.upload_folder(
    folder_path="tokenizer/final/hindi_slm_tokenizer_v001",
    repo_id="vaibhavmaurya/hindi-slm-tokenizer-v001",
    repo_type="model"
)
```

---

## 28. Local SDK Usage Design

The tokenizer should be usable through a small Python utility.

Project structure:

```text
src/
  hindi_slm_tokenizer/
    __init__.py
    loader.py
    encode.py
    decode.py
```

---

## 28.1 `loader.py`

```python
from transformers import AutoTokenizer


def load_hindi_slm_tokenizer(path_or_repo_id: str):
    return AutoTokenizer.from_pretrained(path_or_repo_id)
```

---

## 28.2 `encode.py`

```python
def encode_text(
    tokenizer,
    text: str,
    add_special_tokens: bool = True
):
    return tokenizer(
        text,
        add_special_tokens=add_special_tokens,
        return_attention_mask=True
    )
```

---

## 28.3 `decode.py`

```python
def decode_ids(tokenizer, input_ids):
    return tokenizer.decode(
        input_ids,
        skip_special_tokens=True
    )
```

---

## 28.4 Usage

```python
from hindi_slm_tokenizer.loader import load_hindi_slm_tokenizer
from hindi_slm_tokenizer.encode import encode_text
from hindi_slm_tokenizer.decode import decode_ids

tokenizer = load_hindi_slm_tokenizer(
    "vaibhavmaurya/hindi-slm-tokenizer-v001"
)

text = "हिंदी भाषा मॉडल का प्रशिक्षण किया जा रहा है।"

encoded = encode_text(tokenizer, text)
decoded = decode_ids(tokenizer, encoded["input_ids"])

print(encoded["input_ids"])
print(decoded)
```

---

## 29. Integration with Model Configuration

When training the SLM, the model config must use tokenizer values.

Example:

```python
from transformers import AutoTokenizer, GPT2Config

tokenizer = AutoTokenizer.from_pretrained(
    "tokenizer/final/hindi_slm_tokenizer_v001"
)

config = GPT2Config(
    vocab_size=len(tokenizer),
    n_positions=2048,
    n_embd=768,
    n_layer=12,
    n_head=12,
    bos_token_id=tokenizer.bos_token_id,
    eos_token_id=tokenizer.eos_token_id,
    pad_token_id=tokenizer.pad_token_id
)
```

Critical rule:

```text
Model vocab_size must equal len(tokenizer).
```

If this does not match, training or checkpoint loading may fail.

---

## 30. Tokenizer Freezing Rule

Once model pretraining starts:

```text
Do not modify tokenizer.json.
Do not add new tokens casually.
Do not change special token IDs.
Do not retrain vocabulary.
Do not reorder vocabulary.
Do not change normalization rules.
```

Allowed after model pretraining:

```text
Use the same tokenizer.
Update README if needed.
Update validation report if needed.
Add chat template metadata only if token IDs do not change.
Create a new tokenizer version only with a new model version.
```

---

## 31. Versioning Strategy

Use strict versioning.

| Version | Meaning |
|---|---|
| `v001` | First tokenizer for base Hindi SLM |
| `v002` | New tokenizer requiring new model pretraining |
| `v001.1` | Documentation-only update |
| `v001.2` | Metadata or report update only |

Rule:

```text
Any change to vocabulary, token IDs, normalization, pre-tokenizer, decoder, or special tokens requires a new major tokenizer version.
```

---

## 32. Checksums

Generate checksums for all final tokenizer files.

```python
import hashlib
import json
from pathlib import Path


def sha256_file(path):
    h = hashlib.sha256()

    with open(path, "rb") as f:
        for block in iter(lambda: f.read(1024 * 1024), b""):
            h.update(block)

    return h.hexdigest()


def create_checksums(folder):
    folder = Path(folder)
    checksums = {}

    for path in folder.rglob("*"):
        if path.is_file():
            checksums[str(path.relative_to(folder))] = sha256_file(path)

    with open(folder / "checksums.json", "w", encoding="utf-8") as f:
        json.dump(checksums, f, indent=2)

    return checksums


if __name__ == "__main__":
    create_checksums("tokenizer/final/hindi_slm_tokenizer_v001")
```

---

## 33. Tokenizer Quality Report

Generate a report like this:

```json
{
  "tokenizer_version": "hindi_slm_tokenizer_v001",
  "algorithm": "unigram",
  "vocab_size": 32000,
  "normalizer": "NFKC",
  "pre_tokenizer": "Metaspace",
  "decoder": "Metaspace",
  "training_corpus": {
    "source": "Sangraha Hindi Parquet train folder",
    "sample_size_gb": 5,
    "text_column": "text"
  },
  "validation_metrics": {
    "unk_rate": 0.0001,
    "characters_per_token": 3.8,
    "tokens_per_word": 1.7,
    "roundtrip_success_rate": 0.995,
    "special_token_failures": 0
  },
  "decision": "approved_for_slm_pretraining"
}
```

---

## 34. CI/CD Validation Checks

Before publishing, run these checks:

| Check | Required |
|---|---|
| `tokenizer.json` exists | Yes |
| `tokenizer_config.json` exists | Yes |
| `special_tokens_map.json` exists | Yes |
| Tokenizer loads with `AutoTokenizer` | Yes |
| `len(tokenizer)` matches expected vocabulary size | Yes |
| Special tokens are present | Yes |
| Special tokens are not split | Yes |
| Hindi sample encode/decode works | Yes |
| Unknown token rate is below threshold | Yes |
| Validation report exists | Yes |
| README exists | Yes |
| VERSION file exists | Yes |
| Checksums generated | Yes |

Smoke test:

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained(
    "tokenizer/final/hindi_slm_tokenizer_v001"
)

sample = "भारत में हिंदी भाषा व्यापक रूप से बोली जाती है।"

encoded = tokenizer(sample)
decoded = tokenizer.decode(
    encoded["input_ids"],
    skip_special_tokens=True
)

assert len(tokenizer) > 0
assert tokenizer.pad_token == "<pad>"
assert tokenizer.unk_token == "<unk>"
assert tokenizer.bos_token == "<s>"
assert tokenizer.eos_token == "</s>"
assert len(encoded["input_ids"]) > 0
assert "भारत" in decoded
```

---

## 35. Final Acceptance Criteria

| Criterion | Target |
|---|---|
| Tokenizer trained from Sangraha Hindi Parquet train folder | Yes |
| PDF and JSONL sources excluded for now | Yes |
| Tokenizer uses Unigram algorithm | Yes |
| Tokenizer uses NFKC normalization | Yes |
| Tokenizer uses Metaspace pre-tokenizer | Yes |
| Vocabulary size experiments completed | 24k, 32k, 48k |
| Final vocabulary size selected | Recommended 32k |
| Special tokens defined and stable | Yes |
| Tokenizer saved as Hugging Face-compatible artifact | Yes |
| Tokenizer loads with `AutoTokenizer` | Yes |
| Validation metrics generated | Yes |
| Tokenizer comparison report generated | Yes |
| Final tokenizer version frozen | Yes |
| README created | Yes |
| Checksums created | Yes |
| Tokenizer published or ready to publish | Yes |
| Model config can use tokenizer IDs | Yes |

---

## 36. Recommended Final Decision for MVP

For the first Hindi SLM tokenizer, use:

```text
Tokenizer name: hindi_slm_tokenizer_v001
Corpus source: Sangraha verified Hindi Parquet train folder
Training sample size: 5 GB for experiment, 10 GB for final if compute allows
Algorithm: Unigram
Library: Hugging Face tokenizers
Vocabulary size: 32,000
Normalizer: NFKC
Pre-tokenizer: Metaspace
Decoder: Metaspace
Special tokens: <pad>, <unk>, <s>, </s>, <|system|>, <|user|>, <|assistant|>, <|end|>
Publishing format: Hugging Face tokenizer artifact
Primary file: tokenizer.json
```

This gives a practical, Hindi-focused, reproducible tokenizer that can be loaded directly by Hugging Face Transformers and safely reused across SLM pretraining, evaluation, deployment, and future fine-tuning.

---

## 37. Implementation Sequence

```text
Step 1: Confirm Sangraha Parquet train folder path.
Step 2: Confirm text column name.
Step 3: Prepare 500 MB sample for smoke test.
Step 4: Train first 32k tokenizer.
Step 5: Validate loading and Hindi encode/decode.
Step 6: Prepare 5 GB representative sample.
Step 7: Train 24k, 32k, and 48k variants.
Step 8: Run validation on all variants.
Step 9: Compare metrics and manually inspect vocabulary.
Step 10: Select final tokenizer.
Step 11: Optionally retrain selected configuration on 10 GB sample.
Step 12: Save final tokenizer artifact.
Step 13: Generate README, reports, metadata, and checksums.
Step 14: Publish tokenizer to Hugging Face or GitHub.
Step 15: Freeze tokenizer before SLM pretraining.
```