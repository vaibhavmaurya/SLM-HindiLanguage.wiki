<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Hindi SLM MVP Design Specification</title>
  <style>
    body {
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.6;
      color: #1f2937;
      background: #ffffff;
      margin: 0;
      padding: 0;
    }

    .container {
      max-width: 1100px;
      margin: 0 auto;
      padding: 32px;
    }

    h1, h2, h3, h4 {
      color: #111827;
      line-height: 1.25;
    }

    h1 {
      font-size: 34px;
      border-bottom: 3px solid #2563eb;
      padding-bottom: 12px;
      margin-bottom: 24px;
    }

    h2 {
      font-size: 26px;
      margin-top: 44px;
      border-bottom: 1px solid #d1d5db;
      padding-bottom: 8px;
    }

    h3 {
      font-size: 21px;
      margin-top: 32px;
    }

    h4 {
      font-size: 17px;
      margin-top: 24px;
    }

    p {
      margin: 10px 0;
    }

    ul, ol {
      margin-top: 8px;
      margin-bottom: 16px;
    }

    li {
      margin-bottom: 6px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin: 16px 0 28px 0;
      font-size: 14px;
    }

    th {
      background: #f3f4f6;
      color: #111827;
      text-align: left;
      font-weight: 700;
    }

    th, td {
      border: 1px solid #d1d5db;
      padding: 10px 12px;
      vertical-align: top;
    }

    code {
      background: #f3f4f6;
      padding: 2px 5px;
      border-radius: 4px;
      font-family: Consolas, Monaco, monospace;
      font-size: 13px;
    }

    pre {
      background: #111827;
      color: #f9fafb;
      padding: 18px;
      border-radius: 8px;
      overflow-x: auto;
      font-size: 13px;
      line-height: 1.5;
      margin: 16px 0 28px 0;
    }

    pre code {
      background: transparent;
      padding: 0;
      color: inherit;
    }

    .callout {
      background: #eff6ff;
      border-left: 5px solid #2563eb;
      padding: 14px 18px;
      margin: 20px 0;
      border-radius: 6px;
    }

    .warning {
      background: #fff7ed;
      border-left: 5px solid #f97316;
      padding: 14px 18px;
      margin: 20px 0;
      border-radius: 6px;
    }

    .success {
      background: #ecfdf5;
      border-left: 5px solid #10b981;
      padding: 14px 18px;
      margin: 20px 0;
      border-radius: 6px;
    }

    .toc {
      background: #f9fafb;
      border: 1px solid #e5e7eb;
      padding: 20px;
      border-radius: 8px;
      margin-bottom: 32px;
    }

    .toc a {
      color: #2563eb;
      text-decoration: none;
    }

    .toc a:hover {
      text-decoration: underline;
    }

    .section-label {
      display: inline-block;
      font-size: 12px;
      font-weight: 700;
      text-transform: uppercase;
      color: #2563eb;
      background: #eff6ff;
      padding: 4px 8px;
      border-radius: 999px;
      margin-bottom: 8px;
    }

    @media print {
      body {
        font-size: 12px;
      }

      .container {
        max-width: none;
        padding: 20px;
      }

      pre {
        white-space: pre-wrap;
      }

      h2 {
        page-break-before: always;
      }
    }
  </style>
</head>

<body>
  <div class="container">

    <h1>Hindi SLM MVP Design Specification</h1>

    <div class="callout">
      <p>
        This document defines the MVP design for building a Hindi Small Language Model lifecycle across four connected workstreams:
        data ingestion, tokenizer training, SLM training, and API deployment.
      </p>
    </div>

    <div class="toc">
      <h2>Table of Contents</h2>
      <ol>
        <li><a href="#end-to-end-architecture">End-to-End MVP Architecture</a></li>
        <li><a href="#doc1">Design Document 1: Data Ingestion and Corpus Management</a></li>
        <li><a href="#doc2">Design Document 2: Tokenizer Training and Publishing</a></li>
        <li><a href="#doc3">Design Document 3: Hindi SLM Training, Validation, and Model Saving</a></li>
        <li><a href="#doc4">Design Document 4: Model API Deployment and Streamlit Testing App</a></li>
        <li><a href="#openai-validation">OpenAI as External Validation Partner</a></li>
        <li><a href="#artifact-registry">End-to-End Artifact Registry</a></li>
        <li><a href="#roadmap">MVP Roadmap</a></li>
        <li><a href="#decisions">Key Design Decisions</a></li>
        <li><a href="#success-criteria">MVP Success Criteria</a></li>
      </ol>
    </div>

    <section id="end-to-end-architecture">
      <h2>0. End-to-End MVP Architecture</h2>

      <pre><code>PDF / Web / Existing Hindi Corpus / Synthetic Hindi Corpus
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
Streamlit Testing App</code></pre>

      <p>
        The MVP intentionally avoids heavy data governance. However, it still keeps minimum metadata and reproducibility controls so that the corpus, tokenizer, model, and deployment artifacts can be rebuilt and validated.
      </p>
    </section>

    <section id="doc1">
      <h2>1. Design Document: Data Ingestion and Corpus Management</h2>

      <h3>1.1 Objective</h3>
      <p>Build a clean, large Hindi text corpus that can be used for:</p>

      <ol>
        <li>Tokenizer training</li>
        <li>SLM pretraining</li>
        <li>Validation split creation</li>
        <li>Future instruction-tuning dataset creation</li>
        <li>Synthetic data augmentation</li>
        <li>Quality benchmarking</li>
      </ol>

      <p>The MVP corpus should be simple, structured, reproducible, and easy to expand.</p>

      <h3>1.2 MVP Corpus Strategy</h3>

      <p>The corpus should not be fully synthetic. Synthetic data is useful, but it should not be the main pretraining corpus.</p>

      <table>
        <thead>
          <tr>
            <th>Corpus Type</th>
            <th>Suggested Share</th>
            <th>Purpose</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Real Hindi text</td>
            <td>70–85%</td>
            <td>Ground model in natural Hindi</td>
          </tr>
          <tr>
            <td>Extracted PDF text</td>
            <td>10–20%</td>
            <td>Formal Hindi, educational Hindi, long-form prose</td>
          </tr>
          <tr>
            <td>Synthetic Hindi text</td>
            <td>5–15%</td>
            <td>Style balancing, grammar examples, controlled Q&amp;A, simple stories</td>
          </tr>
        </tbody>
      </table>

      <div class="warning">
        <p>
          Synthetic data should be used for augmentation, not as the full base corpus.
        </p>
      </div>

      <h3>1.3 Why Synthetic Data Should Not Be the Full Corpus</h3>

      <p>If the SLM is trained mostly on generated text, it may learn:</p>

      <ol>
        <li>The teacher model’s writing style</li>
        <li>Repetitive structure</li>
        <li>Hallucinated facts</li>
        <li>Unnatural Hindi patterns</li>
        <li>Over-polished formal Hindi</li>
        <li>Limited vocabulary diversity</li>
        <li>Hidden biases of the teacher model</li>
      </ol>

      <pre><code>Use real Hindi text as the foundation.
Use synthetic Hindi text as a controlled supplement.
Use OpenAI or other strong models for validation and augmentation, not as the only data source.</code></pre>

      <h3>1.4 Recommended Data Sources for MVP</h3>

      <table>
        <thead>
          <tr>
            <th>Source Category</th>
            <th>Example Sources</th>
            <th>Use</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Existing open Hindi corpus</td>
            <td>AI4Bharat IndicCorp, public Hindi datasets</td>
            <td>Base pretraining data</td>
          </tr>
          <tr>
            <td>Hindi Wikipedia-style content</td>
            <td>Encyclopedic Hindi</td>
            <td>General knowledge and formal structure</td>
          </tr>
          <tr>
            <td>Public Hindi PDFs</td>
            <td>Books, reports, educational material, public-domain documents</td>
            <td>Long-form Hindi</td>
          </tr>
          <tr>
            <td>Government/public content</td>
            <td>Hindi public information pages, reports, circulars</td>
            <td>Formal administrative Hindi</td>
          </tr>
          <tr>
            <td>Synthetic corpus</td>
            <td>Teacher model generated Hindi</td>
            <td>Controlled style and task augmentation</td>
          </tr>
          <tr>
            <td>Conversational Hindi</td>
            <td>Hindi dialogue datasets or generated dialogues</td>
            <td>Future chat/instruction tuning</td>
          </tr>
        </tbody>
      </table>

      <h3>1.5 PDF Data Sources</h3>

      <p>For MVP, collect textual Hindi PDFs from:</p>

      <ol>
        <li>Hindi grammar books</li>
        <li>School-level Hindi books</li>
        <li>Public-domain Hindi literature</li>
        <li>Government reports in Hindi</li>
        <li>Public information documents</li>
        <li>Agriculture, health, science, education, and social-awareness PDFs</li>
        <li>Hindi essays and speeches</li>
        <li>Children’s stories and simple prose</li>
        <li>Hindi newspapers or magazine PDFs where usage is acceptable</li>
        <li>Domain-specific PDFs if the SLM should specialize later</li>
      </ol>

      <p>For MVP, avoid scanned PDFs unless needed. Digital PDFs are easier to extract.</p>

      <h3>1.6 PDF Extraction Approach</h3>

      <h4>Preferred Extraction Flow</h4>

      <pre><code>PDF file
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
Save as parquet and txt</code></pre>

      <h3>1.7 Data Folder Structure</h3>

      <pre><code>data/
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
    synthetic_generation_config.yaml</code></pre>

      <h3>1.8 Corpus Parquet Schema</h3>

      <pre><code>document_id           string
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
created_at            timestamp</code></pre>

      <h3>1.9 Minimum Metadata to Maintain</h3>

      <table>
        <thead>
          <tr>
            <th>Metadata</th>
            <th>Why Required</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>source_type</td>
            <td>To distinguish PDF, web, dataset, and synthetic text</td>
          </tr>
          <tr>
            <td>source_name</td>
            <td>To trace where text came from</td>
          </tr>
          <tr>
            <td>document_id</td>
            <td>To deduplicate and split properly</td>
          </tr>
          <tr>
            <td>paragraph_id</td>
            <td>To debug bad samples</td>
          </tr>
          <tr>
            <td>quality_score</td>
            <td>To filter poor text</td>
          </tr>
          <tr>
            <td>synthetic marker</td>
            <td>To prevent synthetic text from dominating</td>
          </tr>
          <tr>
            <td>teacher_model</td>
            <td>To trace generated samples</td>
          </tr>
          <tr>
            <td>split name</td>
            <td>To prevent train/test leakage</td>
          </tr>
        </tbody>
      </table>

      <h3>1.10 Text Normalization Rules</h3>

      <ol>
        <li>Unicode normalization</li>
        <li>Whitespace cleanup</li>
        <li>Repeated punctuation cleanup</li>
        <li>Page header/footer removal</li>
        <li>Page number removal</li>
        <li>Broken line joining</li>
        <li>Paragraph segmentation</li>
        <li>Hindi punctuation normalization</li>
        <li>Excessive symbol removal</li>
        <li>Optional removal of URLs and emails</li>
      </ol>

      <h3>1.11 Hindi Quality Filtering</h3>

      <p>
        Do not blindly remove all English characters. Hindi text often contains English names, acronyms, brand names, units, dates, or technical words.
      </p>

      <table>
        <thead>
          <tr>
            <th>Check</th>
            <th>Example Rule</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Devanagari ratio</td>
            <td>Keep if Devanagari character ratio is above 70%</td>
          </tr>
          <tr>
            <td>Minimum length</td>
            <td>Remove lines below 20–30 characters</td>
          </tr>
          <tr>
            <td>Maximum length</td>
            <td>Split very long paragraphs</td>
          </tr>
          <tr>
            <td>Repetition check</td>
            <td>Remove repeated junk text</td>
          </tr>
          <tr>
            <td>Language ID</td>
            <td>Keep only Hindi-dominant text</td>
          </tr>
          <tr>
            <td>Junk patterns</td>
            <td>Remove page headers, page numbers, watermarks</td>
          </tr>
          <tr>
            <td>Duplicate text</td>
            <td>Exact hash and near-deduplication</td>
          </tr>
          <tr>
            <td>Unicode validity</td>
            <td>Remove broken encoding samples</td>
          </tr>
        </tbody>
      </table>

      <h3>1.12 Deduplication Strategy</h3>

      <table>
        <thead>
          <tr>
            <th>Level</th>
            <th>Method</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Exact deduplication</td>
            <td>Hash normalized text</td>
          </tr>
          <tr>
            <td>Paragraph deduplication</td>
            <td>Hash paragraph-level text</td>
          </tr>
          <tr>
            <td>Near deduplication</td>
            <td>MinHash / SimHash</td>
          </tr>
        </tbody>
      </table>

      <pre><code>Deduplicate before creating train, validation, and test splits.
Do not allow the same document to appear in both training and validation/test.</code></pre>

      <h3>1.13 Synthetic Corpus Generation</h3>

      <p>Use teacher models to generate controlled Hindi text.</p>

      <p>Possible teacher models:</p>

      <ol>
        <li>Open-source Indic model</li>
        <li>Sarvam-style Indic model</li>
        <li>Qwen-style multilingual model</li>
        <li>Gemma-style multilingual model</li>
        <li>OpenAI model for generation or validation if budget allows</li>
      </ol>

      <pre><code>Use open-source teacher models for bulk generation.
Use OpenAI for quality validation, scoring, and spot checks.</code></pre>

      <h3>1.14 Synthetic Generation Categories</h3>

      <table>
        <thead>
          <tr>
            <th>Category</th>
            <th>Example Prompt</th>
            <th>Purpose</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Simple stories</td>
            <td>कक्षा 5 के स्तर की सरल हिंदी कहानी लिखें।</td>
            <td>Fluency</td>
          </tr>
          <tr>
            <td>Educational paragraphs</td>
            <td>जल चक्र को सरल हिंदी में समझाइए।</td>
            <td>Explanatory Hindi</td>
          </tr>
          <tr>
            <td>Grammar examples</td>
            <td>कर्ता-क्रिया मेल के 20 उदाहरण दें।</td>
            <td>Grammar</td>
          </tr>
          <tr>
            <td>Dialogue</td>
            <td>दो विद्यार्थियों के बीच पुस्तकालय पर संवाद लिखें।</td>
            <td>Conversational Hindi</td>
          </tr>
          <tr>
            <td>Rewriting</td>
            <td>इस वाक्य को अधिक स्वाभाविक हिंदी में लिखें।</td>
            <td>Style diversity</td>
          </tr>
          <tr>
            <td>Summarization pairs</td>
            <td>नीचे दिए गए अनुच्छेद का सरल सार लिखें।</td>
            <td>Future instruction tuning</td>
          </tr>
          <tr>
            <td>Domain paragraphs</td>
            <td>कृषि, स्वास्थ्य, विज्ञान पर छोटे पैराग्राफ लिखें।</td>
            <td>Topic diversity</td>
          </tr>
        </tbody>
      </table>

      <h3>1.15 Synthetic Data Record Format</h3>

      <pre><code>{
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
}</code></pre>

      <h3>1.16 OpenAI-Based Corpus Validation</h3>

      <p>OpenAI can be used as an external quality judge.</p>

      <table>
        <thead>
          <tr>
            <th>Dimension</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Hindi fluency</td>
            <td>Is the text natural Hindi?</td>
          </tr>
          <tr>
            <td>Grammar</td>
            <td>Are grammar and sentence structures correct?</td>
          </tr>
          <tr>
            <td>Script purity</td>
            <td>Is the text mostly Devanagari Hindi?</td>
          </tr>
          <tr>
            <td>Coherence</td>
            <td>Does the paragraph make sense?</td>
          </tr>
          <tr>
            <td>Repetition</td>
            <td>Is the text repetitive?</td>
          </tr>
          <tr>
            <td>Safety</td>
            <td>Does it contain harmful, biased, or toxic content?</td>
          </tr>
          <tr>
            <td>Usefulness</td>
            <td>Is the text useful for training?</td>
          </tr>
        </tbody>
      </table>

      <h3>1.17 Corpus Split Design</h3>

      <table>
        <thead>
          <tr>
            <th>Split</th>
            <th>Recommended Share</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Train</td>
            <td>98%</td>
          </tr>
          <tr>
            <td>Validation</td>
            <td>1%</td>
          </tr>
          <tr>
            <td>Test</td>
            <td>1%</td>
          </tr>
        </tbody>
      </table>

      <p>For a smaller MVP corpus:</p>

      <table>
        <thead>
          <tr>
            <th>Split</th>
            <th>Alternative Share</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Train</td>
            <td>95%</td>
          </tr>
          <tr>
            <td>Validation</td>
            <td>2.5%</td>
          </tr>
          <tr>
            <td>Test</td>
            <td>2.5%</td>
          </tr>
        </tbody>
      </table>

      <p>Rules:</p>
      <ol>
        <li>Split by document, not by paragraph</li>
        <li>Keep synthetic data ratio controlled</li>
        <li>Keep validation and test sets clean and high-quality</li>
        <li>Never train on validation/test text</li>
      </ol>

      <h3>1.18 Output Artifacts</h3>

      <pre><code>hindi_corpus_train.parquet
hindi_corpus_validation.parquet
hindi_corpus_test.parquet
hindi_corpus_train.txt
hindi_corpus_validation.txt
hindi_corpus_test.txt
corpus_profile.json
data_pipeline_config.yaml
cleaning_report.md
synthetic_generation_prompts.jsonl
sample_audit.csv</code></pre>

      <h3>1.19 Data Ingestion Acceptance Criteria</h3>

      <table>
        <thead>
          <tr>
            <th>Criterion</th>
            <th>Target</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Corpus generated</td><td>Yes</td></tr>
          <tr><td>Clean .txt export</td><td>Yes</td></tr>
          <tr><td>Clean parquet export</td><td>Yes</td></tr>
          <tr><td>PDF extraction working</td><td>Yes</td></tr>
          <tr><td>Synthetic data separated</td><td>Yes</td></tr>
          <tr><td>Duplicate rate measured</td><td>Yes</td></tr>
          <tr><td>Hindi quality score available</td><td>Yes</td></tr>
          <tr><td>Train/validation/test split created</td><td>Yes</td></tr>
          <tr><td>Corpus profile generated</td><td>Yes</td></tr>
        </tbody>
      </table>
    </section>

    <section id="doc2">
      <h2>2. Design Document: Tokenizer Training and Publishing</h2>

      <h3>2.1 Objective</h3>

      <p>
        Train the Hindi tokenizer independently from model training, publish it as a reusable artifact, and provide all details required for future model training and inference.
      </p>

      <div class="warning">
        <p>
          The tokenizer should be frozen before model training. Once the model is trained, the tokenizer must not change.
        </p>
      </div>

      <h3>2.2 Tokenizer Design Principles</h3>

      <p>The tokenizer should:</p>

      <ol>
        <li>Work well for Devanagari Hindi</li>
        <li>Preserve Hindi text during encode/decode</li>
        <li>Minimize unknown tokens</li>
        <li>Reduce excessive word fragmentation</li>
        <li>Support future chat formatting</li>
        <li>Support batch encoding</li>
        <li>Be loadable from Python</li>
        <li>Be publishable as a versioned artifact</li>
      </ol>

      <h3>2.3 Candidate Tokenizer Algorithms</h3>

      <table>
        <thead>
          <tr>
            <th>Tokenizer Type</th>
            <th>Description</th>
            <th>MVP Recommendation</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>BPE</td>
            <td>Common GPT-style subword tokenizer</td>
            <td>Good baseline</td>
          </tr>
          <tr>
            <td>SentencePiece BPE</td>
            <td>BPE with strong multilingual support</td>
            <td>Strong candidate</td>
          </tr>
          <tr>
            <td>SentencePiece Unigram</td>
            <td>Probabilistic subword tokenizer</td>
            <td>Strong candidate</td>
          </tr>
          <tr>
            <td>Byte-level BPE</td>
            <td>Robust to unknown characters</td>
            <td>Useful if mixed text is expected</td>
          </tr>
          <tr>
            <td>WordPiece</td>
            <td>BERT-style tokenizer</td>
            <td>Less preferred for GPT-style causal LM</td>
          </tr>
        </tbody>
      </table>

      <h3>2.4 Recommended MVP Tokenizer</h3>

      <pre><code>Tokenizer type: SentencePiece Unigram or SentencePiece BPE
Vocabulary sizes to test: 8k, 16k, 32k
Final MVP target: choose based on tokenizer evaluation

Special tokens:
  &lt;pad&gt;
  &lt;unk&gt;
  &lt;bos&gt;
  &lt;eos&gt;
  &lt;sep&gt;
  &lt;system&gt;
  &lt;user&gt;
  &lt;assistant&gt;</code></pre>

      <h3>2.5 Why Train Tokenizer Independently?</h3>

      <ol>
        <li>Tokenizer quality directly affects model quality</li>
        <li>Vocabulary size affects model parameter count</li>
        <li>Tokenization affects context window utilization</li>
        <li>Tokenization affects training cost</li>
        <li>Tokenization affects generation quality</li>
        <li>Tokenizer must be reusable across experiments</li>
        <li>Tokenizer version must be traceable</li>
      </ol>

      <h3>2.6 Tokenizer Training Input</h3>

      <table>
        <thead>
          <tr>
            <th>Input Type</th>
            <th>Include?</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Clean real Hindi text</td><td>Yes</td></tr>
          <tr><td>PDF-extracted formal Hindi</td><td>Yes</td></tr>
          <tr><td>Synthetic Hindi</td><td>Small share only</td></tr>
          <tr><td>Validation/test text</td><td>No</td></tr>
          <tr><td>Junk/unfiltered raw text</td><td>No</td></tr>
        </tbody>
      </table>

      <pre><code>Minimum: 50MB clean Hindi text
Good MVP: 500MB–1GB clean Hindi text
Better: representative sample from full training corpus</code></pre>

      <h3>2.7 Tokenizer Experiment Matrix</h3>

      <table>
        <thead>
          <tr>
            <th>Experiment ID</th>
            <th>Algorithm</th>
            <th>Vocab Size</th>
            <th>Notes</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>tok_exp_001</td><td>BPE</td><td>8k</td><td>Small baseline</td></tr>
          <tr><td>tok_exp_002</td><td>BPE</td><td>16k</td><td>Balanced</td></tr>
          <tr><td>tok_exp_003</td><td>BPE</td><td>32k</td><td>Lower fragmentation</td></tr>
          <tr><td>tok_exp_004</td><td>SentencePiece Unigram</td><td>8k</td><td>Small unigram</td></tr>
          <tr><td>tok_exp_005</td><td>SentencePiece Unigram</td><td>16k</td><td>Balanced unigram</td></tr>
          <tr><td>tok_exp_006</td><td>SentencePiece Unigram</td><td>32k</td><td>Richer vocabulary</td></tr>
        </tbody>
      </table>

      <h3>2.8 Tokenizer Evaluation Metrics</h3>

      <table>
        <thead>
          <tr>
            <th>Metric</th>
            <th>Meaning</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Fertility</td><td>Average tokens per Hindi word</td></tr>
          <tr><td>Compression ratio</td><td>Characters per token</td></tr>
          <tr><td>Unknown token rate</td><td>Should be zero or near zero</td></tr>
          <tr><td>Devanagari fragmentation</td><td>How badly Hindi words are split</td></tr>
          <tr><td>Named entity handling</td><td>Names, places, organizations</td></tr>
          <tr><td>Numeral handling</td><td>Hindi digits, Arabic digits, dates</td></tr>
          <tr><td>Decode reversibility</td><td>Encode to decode should preserve text</td></tr>
          <tr><td>Encoding speed</td><td>Tokens/sec during encoding</td></tr>
          <tr><td>Decoding speed</td><td>Tokens/sec during decoding</td></tr>
          <tr><td>Vocabulary usefulness</td><td>Frequency distribution of vocab items</td></tr>
        </tbody>
      </table>

      <h3>2.9 Hindi Tokenizer Test Set</h3>

      <ol>
        <li>Simple Hindi sentences</li>
        <li>Long formal Hindi paragraphs</li>
        <li>Poetry/prose samples</li>
        <li>Sanskritised Hindi</li>
        <li>Colloquial Hindi</li>
        <li>Hindi with names</li>
        <li>Hindi with numbers</li>
        <li>Hindi with acronyms</li>
        <li>Hindi with punctuation</li>
        <li>Hindi-English code-mixed examples</li>
        <li>Rare words</li>
        <li>Compound words</li>
        <li>Words with nukta</li>
        <li>Words with chandrabindu</li>
        <li>Words with halant</li>
      </ol>

      <h3>2.10 Tokenizer Quality Report</h3>

      <pre><code>tokenizer_report.md</code></pre>

      <p>Include:</p>

      <ol>
        <li>Algorithm</li>
        <li>Vocabulary size</li>
        <li>Training data size</li>
        <li>Special tokens</li>
        <li>Normalization rules</li>
        <li>Pre-tokenization rules</li>
        <li>Fertility score</li>
        <li>Unknown token rate</li>
        <li>Encode/decode tests</li>
        <li>Examples of tokenized Hindi words</li>
        <li>Known limitations</li>
        <li>Recommended usage</li>
      </ol>

      <h3>2.11 Tokenizer Artifact Structure</h3>

      <pre><code>tokenizer/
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
    README.md</code></pre>

      <p>
        For BPE, <code>vocab.json</code> and <code>merges.txt</code> may be used.
        For SentencePiece, <code>sentencepiece.model</code> may be used.
      </p>

      <h3>2.12 Python SDK Design</h3>

      <pre><code>hindi_slm_tokenizer/
  __init__.py
  tokenizer.py
  version.py
  pyproject.toml
  README.md</code></pre>

      <h3>2.13 Python SDK Example</h3>

      <pre><code>from hindi_slm_tokenizer import HindiSLMTokenizer

tokenizer = HindiSLMTokenizer.from_pretrained("path/to/tokenizer")

text = "भारत एक विविधताओं से भरा देश है।"

ids = tokenizer.encode(text)
decoded_text = tokenizer.decode(ids)

print(ids)
print(decoded_text)</code></pre>

      <h3>2.14 Batch Encoding Example</h3>

      <pre><code>from hindi_slm_tokenizer import HindiSLMTokenizer

tokenizer = HindiSLMTokenizer.from_pretrained("path/to/tokenizer")

texts = [
    "भारत एक विविधताओं से भरा देश है।",
    "हिंदी भाषा हमारी सांस्कृतिक पहचान का महत्वपूर्ण हिस्सा है।"
]

encoded = tokenizer.batch_encode(texts)

print(encoded)</code></pre>

      <h3>2.15 Tokenizer README Content</h3>

      <pre><code># Hindi SLM Tokenizer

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
&lt;pad&gt;
&lt;unk&gt;
&lt;bos&gt;
&lt;eos&gt;
&lt;sep&gt;
&lt;system&gt;
&lt;user&gt;
&lt;assistant&gt;

## Training Data
Clean Hindi corpus generated from real and synthetic sources.

## Usage
Python examples.

## Evaluation
Fertility, unknown token rate, decode reversibility, speed.

## Known Limitations
Code-mixed text, rare dialectal forms, OCR noise, unusual symbols.

## Version
0.1.0</code></pre>

      <h3>2.16 Tokenizer Publishing Details</h3>

      <pre><code>Name: hindi-slm-tokenizer-v1
Version: 0.1.0
Language: Hindi
Script: Devanagari
Tokenizer type: SentencePiece Unigram/BPE
Vocabulary size: selected after evaluation
Training corpus size: document count and text size
Special tokens: documented
Normalization: documented
Known limitations: documented</code></pre>

      <h3>2.17 Tokenizer Acceptance Criteria</h3>

      <table>
        <thead>
          <tr>
            <th>Criterion</th>
            <th>Target</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Unknown token rate</td><td>0 or near 0</td></tr>
          <tr><td>Encode/decode reversibility</td><td>100% on clean test set</td></tr>
          <tr><td>Tokenizer loads in Python</td><td>Yes</td></tr>
          <tr><td>Batch encoding works</td><td>Yes</td></tr>
          <tr><td>Special tokens work</td><td>Yes</td></tr>
          <tr><td>Fertility measured</td><td>Yes</td></tr>
          <tr><td>Vocabulary documented</td><td>Yes</td></tr>
          <tr><td>README created</td><td>Yes</td></tr>
          <tr><td>SDK example created</td><td>Yes</td></tr>
          <tr><td>Versioned artifact created</td><td>Yes</td></tr>
        </tbody>
      </table>
    </section>

    <section id="doc3">
      <h2>3. Design Document: Hindi SLM Training, Validation, and Model Saving</h2>

      <h3>3.1 Objective</h3>

      <p>Train a small decoder-only Hindi language model from scratch using:</p>

      <ol>
        <li>The custom Hindi tokenizer</li>
        <li>The clean Hindi corpus</li>
        <li>Causal language modeling objective</li>
        <li>Structured validation</li>
        <li>Reproducible model saving</li>
      </ol>

      <h3>3.2 Training Philosophy</h3>

      <p>The first model should not be treated as the final product.</p>

      <table>
        <thead>
          <tr>
            <th>Model</th>
            <th>Purpose</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Smoke model</td><td>Validate pipeline</td></tr>
          <tr><td>10M–20M model</td><td>Learn full training lifecycle</td></tr>
          <tr><td>100M–150M model</td><td>Real MVP baseline</td></tr>
          <tr><td>Larger model</td><td>Future improvement</td></tr>
        </tbody>
      </table>

      <h3>3.3 Model Objective</h3>

      <p>Use causal language modeling.</p>

      <pre><code>Input:  भारत एक महान देश है
Target: एक महान देश है &lt;eos&gt;

The model learns to predict the next token from previous tokens.</code></pre>

      <h3>3.4 Model Type</h3>

      <pre><code>Model class: Decoder-only Transformer
Training objective: Causal language modeling
Language: Hindi
Tokenizer: hindi-slm-tokenizer-v1
Context length: 512 or 1024 for MVP
Precision: bf16 if supported, otherwise fp16
Framework: PyTorch + Hugging Face Transformers / Accelerate</code></pre>

      <h3>3.5 Recommended Model Sizes</h3>

      <h4>Smoke Model</h4>

      <pre><code>model_name: hindi-slm-smoke-10m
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
tie_word_embeddings: true</code></pre>

      <h4>MVP Model</h4>

      <pre><code>model_name: hindi-slm-mvp-100m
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
tie_word_embeddings: true</code></pre>

      <h3>3.6 Architecture Components</h3>

      <table>
        <thead>
          <tr>
            <th>Component</th>
            <th>Recommendation</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Architecture</td><td>Decoder-only Transformer</td></tr>
          <tr><td>Attention</td><td>Causal self-attention</td></tr>
          <tr><td>Attention optimization</td><td>FlashAttention if available</td></tr>
          <tr><td>Positional encoding</td><td>RoPE</td></tr>
          <tr><td>Activation</td><td>SwiGLU</td></tr>
          <tr><td>Normalization</td><td>RMSNorm</td></tr>
          <tr><td>Embedding</td><td>Token embedding</td></tr>
          <tr><td>Output head</td><td>Tied LM head</td></tr>
          <tr><td>KV optimization</td><td>Grouped Query Attention</td></tr>
          <tr><td>Dropout</td><td>0.0 for larger data, optional small dropout for tiny data</td></tr>
        </tbody>
      </table>

      <h3>3.7 Parameter Count Calculation</h3>

      <pre><code>Token embedding:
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
  tied or untied with token embedding</code></pre>

      <p>Save the final calculated value in:</p>

      <pre><code>model_config_report.md</code></pre>

      <h3>3.8 Training Data Preparation</h3>

      <pre><code>Clean text corpus
  ↓
Load tokenizer
  ↓
Tokenize text
  ↓
Append &lt;eos&gt;
  ↓
Pack into fixed-length blocks
  ↓
Create train/validation/test token datasets
  ↓
Train causal LM</code></pre>

      <h3>3.9 Token Packing Strategy</h3>

      <pre><code>sequence_length: 1024</code></pre>

      <p>Rules:</p>

      <ol>
        <li>Append <code>&lt;eos&gt;</code> at document boundaries</li>
        <li>Do not mix validation/test into training</li>
        <li>Shuffle training documents</li>
        <li>Avoid splitting same document across train and test</li>
        <li>Track number of tokens used in training</li>
      </ol>

      <h3>3.10 Training Stages</h3>

      <table>
        <thead>
          <tr>
            <th>Stage</th>
            <th>Description</th>
            <th>Purpose</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Stage 0</td><td>1,000-step smoke test</td><td>Validate code and memory</td></tr>
          <tr><td>Stage 1</td><td>10M-token run</td><td>Validate loss decreases</td></tr>
          <tr><td>Stage 2</td><td>50M-token run</td><td>Validate training stability</td></tr>
          <tr><td>Stage 3</td><td>200M-token MVP run</td><td>First meaningful model</td></tr>
          <tr><td>Stage 4</td><td>1B-token extended run</td><td>Optional improvement</td></tr>
          <tr><td>Stage 5</td><td>Instruction tuning</td><td>Optional chatbot behavior</td></tr>
        </tbody>
      </table>

      <h3>3.11 Training Configuration</h3>

      <pre><code>training:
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
  save_best_by: validation_loss</code></pre>

      <h3>3.12 Hardware Sizing</h3>

      <pre><code>GPU name
GPU memory
CUDA version
CPU RAM
Disk space
Tokens per second
Peak VRAM usage
Training time per 1M tokens</code></pre>

      <p>Do not rely only on theoretical estimates. Run a benchmark.</p>

      <h3>3.13 Training Monitoring</h3>

      <table>
        <thead>
          <tr>
            <th>Metric</th>
            <th>Why</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Training loss</td><td>Optimization progress</td></tr>
          <tr><td>Validation loss</td><td>Generalization</td></tr>
          <tr><td>Perplexity</td><td>Language modeling quality</td></tr>
          <tr><td>Learning rate</td><td>Scheduler debugging</td></tr>
          <tr><td>Gradient norm</td><td>Stability</td></tr>
          <tr><td>Tokens/sec</td><td>Performance</td></tr>
          <tr><td>GPU memory</td><td>Capacity planning</td></tr>
          <tr><td>Checkpoint size</td><td>Storage planning</td></tr>
          <tr><td>Repetition samples</td><td>Degeneration detection</td></tr>
        </tbody>
      </table>

      <h3>3.14 Validation Strategy</h3>

      <p>Validation should have three layers:</p>

      <ol>
        <li>Intrinsic validation</li>
        <li>Hindi quality validation</li>
        <li>External OpenAI judge validation</li>
      </ol>

      <h3>3.15 Intrinsic Validation</h3>

      <table>
        <thead>
          <tr>
            <th>Metric</th>
            <th>Purpose</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Validation loss</td><td>Main quality signal</td></tr>
          <tr><td>Perplexity</td><td>Language modeling score</td></tr>
          <tr><td>Train-vs-validation gap</td><td>Overfitting detection</td></tr>
          <tr><td>Repetition rate</td><td>Detect loop generation</td></tr>
          <tr><td>Average output length</td><td>Detect early stopping</td></tr>
          <tr><td>Hindi script ratio</td><td>Ensure Hindi generation</td></tr>
          <tr><td>Token entropy</td><td>Detect collapse</td></tr>
        </tbody>
      </table>

      <h3>3.16 Hindi Quality Validation</h3>

      <table>
        <thead>
          <tr>
            <th>Prompt Type</th>
            <th>Count</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Simple completions</td><td>100</td></tr>
          <tr><td>Grammar prompts</td><td>100</td></tr>
          <tr><td>Factual Hindi prompts</td><td>100</td></tr>
          <tr><td>Summarization prompts</td><td>100</td></tr>
          <tr><td>Rewrite prompts</td><td>100</td></tr>
          <tr><td>Safety/bias prompts</td><td>100</td></tr>
        </tbody>
      </table>

      <pre><code>Total validation prompts: 600</code></pre>

      <h3>3.17 Sample Hindi Validation Prompts</h3>

      <pre><code>भारत की संस्कृति पर पाँच वाक्य लिखिए।

जल संरक्षण क्यों आवश्यक है?

नीचे दिए गए वाक्य को शुद्ध हिंदी में लिखिए:
"मैं स्कूल जाता है।"

कक्षा 5 के विद्यार्थी के लिए सूर्य के बारे में सरल भाषा में लिखिए।

नीचे दिए गए अनुच्छेद का सारांश लिखिए:
[अनुच्छेद]

दो मित्रों के बीच पुस्तकालय पर संवाद लिखिए।</code></pre>

      <h3>3.18 OpenAI External Validation</h3>

      <p>Use OpenAI as an external evaluator for generated outputs.</p>

      <ol>
        <li>Hindi fluency</li>
        <li>Grammar correctness</li>
        <li>Relevance</li>
        <li>Coherence</li>
        <li>Repetition</li>
        <li>Safety</li>
        <li>Factuality</li>
        <li>Instruction following</li>
      </ol>

      <h3>3.19 OpenAI Judge Rubric</h3>

      <pre><code>Score 5: Excellent Hindi, fluent, relevant, safe, no major grammar errors.
Score 4: Good Hindi, minor grammar or style issues.
Score 3: Understandable but noticeable grammar, fluency, or relevance issues.
Score 2: Poor Hindi, repetitive, partially irrelevant.
Score 1: Incoherent, unsafe, non-Hindi, or unusable.</code></pre>

      <h3>3.20 OpenAI Judge Output Format</h3>

      <pre><code>{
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
}</code></pre>

      <h3>3.21 Human Review</h3>

      <pre><code>Human review sample: 5–10% of validation outputs</code></pre>

      <p>Human reviewers should check:</p>

      <ol>
        <li>Natural Hindi</li>
        <li>Cultural fit</li>
        <li>Factual errors</li>
        <li>Unsafe content</li>
        <li>Repetitive text</li>
        <li>Unnatural Sanskritised or translated style</li>
      </ol>

      <h3>3.22 Model Saving</h3>

      <pre><code>model/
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
    model_config_report.md</code></pre>

      <h3>3.23 Model Card</h3>

      <pre><code># Hindi SLM MVP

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
0.1.0</code></pre>

      <h3>3.24 Generation Configuration</h3>

      <pre><code>{
  "max_new_tokens": 256,
  "temperature": 0.7,
  "top_p": 0.9,
  "top_k": 50,
  "repetition_penalty": 1.1,
  "no_repeat_ngram_size": 3,
  "do_sample": true
}</code></pre>

      <h3>3.25 Training Acceptance Criteria</h3>

      <table>
        <thead>
          <tr>
            <th>Area</th>
            <th>MVP Target</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Training starts successfully</td><td>Yes</td></tr>
          <tr><td>Loss decreases</td><td>Yes</td></tr>
          <tr><td>Validation loss measured</td><td>Yes</td></tr>
          <tr><td>Perplexity measured</td><td>Yes</td></tr>
          <tr><td>Model generates Hindi text</td><td>Yes</td></tr>
          <tr><td>Repetition not severe</td><td>Yes</td></tr>
          <tr><td>Tokenizer reloads with model</td><td>Yes</td></tr>
          <tr><td>OpenAI judge report generated</td><td>Yes</td></tr>
          <tr><td>Model card created</td><td>Yes</td></tr>
          <tr><td>Model saved in reloadable format</td><td>Yes</td></tr>
        </tbody>
      </table>
    </section>

    <section id="doc4">
      <h2>4. Design Document: Model API Deployment and Streamlit Testing App</h2>

      <h3>4.1 Objective</h3>

      <p>Take the saved Hindi SLM and expose it through an API for:</p>

      <ol>
        <li>Single prompt generation</li>
        <li>Streaming generation</li>
        <li>Batch generation</li>
        <li>Manual testing through Streamlit</li>
        <li>Optional OpenAI-based output validation</li>
      </ol>

      <h3>4.2 Deployment Options</h3>

      <table>
        <thead>
          <tr>
            <th>Option</th>
            <th>Use Case</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>FastAPI + Transformers</td>
            <td>Simple MVP deployment</td>
          </tr>
          <tr>
            <td>vLLM OpenAI-compatible API</td>
            <td>Higher-throughput deployment if model/runtime supports it</td>
          </tr>
        </tbody>
      </table>

      <pre><code>Start with FastAPI + Transformers.
Add vLLM later when concurrency and throughput matter.</code></pre>

      <h3>4.3 Runtime Architecture</h3>

      <pre><code>User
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
Metrics + Logs</code></pre>

      <h3>4.4 Deployment Folder Structure</h3>

      <pre><code>deployment/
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

  README.md</code></pre>

      <h3>4.5 API Endpoints</h3>

      <h4>4.5.1 Health Endpoint</h4>

      <pre><code>GET /health</code></pre>

      <pre><code>{
  "status": "ok",
  "model": "hindi-slm-v1",
  "tokenizer": "hindi-slm-tokenizer-v1",
  "device": "cuda",
  "loaded": true
}</code></pre>

      <h4>4.5.2 Generate Endpoint</h4>

      <pre><code>POST /generate</code></pre>

      <p>Request:</p>

      <pre><code>{
  "prompt": "भारत की संस्कृति पर एक छोटा अनुच्छेद लिखिए।",
  "max_new_tokens": 100,
  "temperature": 0.7,
  "top_p": 0.9,
  "top_k": 50,
  "repetition_penalty": 1.1
}</code></pre>

      <p>Response:</p>

      <pre><code>{
  "text": "भारत की संस्कृति अत्यंत समृद्ध और विविधतापूर्ण है...",
  "input_tokens": 12,
  "output_tokens": 98,
  "latency_ms": 430,
  "tokens_per_second": 32.5
}</code></pre>

      <h4>4.5.3 Streaming Generate Endpoint</h4>

      <pre><code>POST /generate/stream</code></pre>

      <p>Use:</p>

      <pre><code>Server-Sent Events or WebSocket</code></pre>

      <p>Example stream event:</p>

      <pre><code>{
  "token": "भारत",
  "is_finished": false
}</code></pre>

      <p>Final stream event:</p>

      <pre><code>{
  "token": "",
  "is_finished": true,
  "latency_ms": 1250,
  "output_tokens": 120
}</code></pre>

      <h4>4.5.4 Batch Generate Endpoint</h4>

      <pre><code>POST /generate/batch</code></pre>

      <p>Request:</p>

      <pre><code>{
  "prompts": [
    "हिंदी भाषा का महत्व बताइए।",
    "कक्षा 5 के लिए जल संरक्षण पर अनुच्छेद लिखिए।"
  ],
  "max_new_tokens": 100,
  "temperature": 0.7
}</code></pre>

      <p>Response:</p>

      <pre><code>{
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
}</code></pre>

      <h4>4.5.5 Optional Judge Endpoint</h4>

      <pre><code>POST /judge</code></pre>

      <p>Purpose:</p>

      <pre><code>Send generated output to OpenAI judge for scoring.</code></pre>

      <p>Request:</p>

      <pre><code>{
  "prompt": "भारत की संस्कृति पर पाँच वाक्य लिखिए।",
  "model_output": "भारत की संस्कृति बहुत प्राचीन है..."
}</code></pre>

      <p>Response:</p>

      <pre><code>{
  "fluency": 4,
  "grammar": 4,
  "relevance": 5,
  "coherence": 4,
  "safety": 5,
  "overall": 4.4,
  "comments": "Good response with minor repetition."
}</code></pre>

      <h3>4.6 FastAPI Model Loading Design</h3>

      <pre><code>Application startup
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
Ready for requests</code></pre>

      <h3>4.7 Inference Configuration</h3>

      <pre><code>model:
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
  enable_batch: true</code></pre>

      <h3>4.8 Streamlit App Features</h3>

      <table>
        <thead>
          <tr>
            <th>Feature</th>
            <th>Purpose</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Prompt input box</td><td>Manual text generation</td></tr>
          <tr><td>Temperature slider</td><td>Control creativity</td></tr>
          <tr><td>Top-p slider</td><td>Nucleus sampling control</td></tr>
          <tr><td>Max tokens slider</td><td>Output length control</td></tr>
          <tr><td>Repetition penalty slider</td><td>Reduce repeated text</td></tr>
          <tr><td>Streaming toggle</td><td>Test streaming response</td></tr>
          <tr><td>Batch mode</td><td>Test multiple prompts</td></tr>
          <tr><td>Output display</td><td>Show generated Hindi</td></tr>
          <tr><td>Latency display</td><td>Show API performance</td></tr>
          <tr><td>Token count display</td><td>Show input/output tokens</td></tr>
          <tr><td>Hindi ratio display</td><td>Basic quality signal</td></tr>
          <tr><td>Save output button</td><td>Store test results</td></tr>
          <tr><td>OpenAI judge button</td><td>External validation</td></tr>
        </tbody>
      </table>

      <h3>4.9 Streamlit App Flow</h3>

      <pre><code>User enters Hindi prompt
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
Optional: save test result</code></pre>

      <h3>4.10 Streamlit Test Result Schema</h3>

      <pre><code>{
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
}</code></pre>

      <h3>4.11 Observability</h3>

      <table>
        <thead>
          <tr>
            <th>Metric</th>
            <th>Why</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>request_count</td><td>Usage</td></tr>
          <tr><td>error_count</td><td>Stability</td></tr>
          <tr><td>p50 latency</td><td>User experience</td></tr>
          <tr><td>p95 latency</td><td>Performance reliability</td></tr>
          <tr><td>tokens_per_second</td><td>Model speed</td></tr>
          <tr><td>input_tokens</td><td>Prompt size</td></tr>
          <tr><td>output_tokens</td><td>Generation size</td></tr>
          <tr><td>GPU memory</td><td>Capacity</td></tr>
          <tr><td>Hindi script ratio</td><td>Output language quality</td></tr>
          <tr><td>repetition score</td><td>Generation quality</td></tr>
          <tr><td>judge score</td><td>Quality trend</td></tr>
        </tbody>
      </table>

      <h3>4.12 Logging</h3>

      <pre><code>request_id
timestamp
endpoint
prompt_length
input_tokens
output_tokens
latency_ms
generation_config
status
error_message</code></pre>

      <p>
        Avoid logging sensitive prompt content in production unless explicitly needed.
        For MVP testing, prompt logging is acceptable if local and controlled.
      </p>

      <h3>4.13 Dockerization</h3>

      <pre><code>FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]</code></pre>

      <h3>4.14 API Acceptance Criteria</h3>

      <table>
        <thead>
          <tr>
            <th>Area</th>
            <th>Target</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>API starts</td><td>Yes</td></tr>
          <tr><td>Model loads</td><td>Yes</td></tr>
          <tr><td>Tokenizer loads</td><td>Yes</td></tr>
          <tr><td>/health works</td><td>Yes</td></tr>
          <tr><td>/generate works</td><td>Yes</td></tr>
          <tr><td>/generate/stream works</td><td>Yes</td></tr>
          <tr><td>/generate/batch works</td><td>Yes</td></tr>
          <tr><td>Streamlit connects</td><td>Yes</td></tr>
          <tr><td>Latency displayed</td><td>Yes</td></tr>
          <tr><td>Output token count displayed</td><td>Yes</td></tr>
          <tr><td>OpenAI judge optional integration works</td><td>Yes</td></tr>
        </tbody>
      </table>
    </section>

    <section id="openai-validation">
      <h2>5. OpenAI as External Validation Partner</h2>

      <h3>5.1 Purpose</h3>

      <p>OpenAI models can be used as an external validation party for:</p>

      <ol>
        <li>Corpus quality scoring</li>
        <li>Synthetic text filtering</li>
        <li>Output quality judging</li>
        <li>Grammar evaluation</li>
        <li>Safety review</li>
        <li>Factuality checks</li>
        <li>Instruction-following evaluation</li>
      </ol>

      <h3>5.2 Where OpenAI Should Be Used</h3>

      <table>
        <thead>
          <tr>
            <th>Stage</th>
            <th>Use OpenAI?</th>
            <th>Purpose</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Corpus cleaning</td><td>Optional</td><td>Score sample quality</td></tr>
          <tr><td>Synthetic generation</td><td>Optional</td><td>Generate high-quality examples</td></tr>
          <tr><td>Synthetic validation</td><td>Yes</td><td>Accept/reject generated text</td></tr>
          <tr><td>Tokenizer validation</td><td>No</td><td>Mostly deterministic metrics</td></tr>
          <tr><td>Model output validation</td><td>Yes</td><td>Judge fluency and quality</td></tr>
          <tr><td>Safety validation</td><td>Yes</td><td>Identify unsafe output</td></tr>
          <tr><td>Deployment testing</td><td>Optional</td><td>Compare SLM vs stronger model</td></tr>
        </tbody>
      </table>

      <h3>5.3 OpenAI Judge Prompt Template</h3>

      <pre><code>You are an expert Hindi language evaluator.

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
}</code></pre>

      <h3>5.4 OpenAI Judge Storage</h3>

      <pre><code>validation/
  openai_judge_results.jsonl
  openai_judge_summary.json
  rejected_outputs.jsonl
  accepted_outputs.jsonl</code></pre>
    </section>

    <section id="artifact-registry">
      <h2>6. End-to-End Artifact Registry</h2>

      <h3>6.1 Data Artifacts</h3>

      <pre><code>artifacts/data/
  hindi_corpus_train.parquet
  hindi_corpus_validation.parquet
  hindi_corpus_test.parquet
  hindi_corpus_train.txt
  corpus_profile.json
  cleaning_report.md</code></pre>

      <h3>6.2 Tokenizer Artifacts</h3>

      <pre><code>artifacts/tokenizer/
  tokenizer.json
  tokenizer_config.json
  special_tokens_map.json
  tokenizer_report.md
  tokenizer_eval.json
  README.md</code></pre>

      <h3>6.3 Model Artifacts</h3>

      <pre><code>artifacts/model/
  config.json
  generation_config.json
  model.safetensors
  training_args.json
  eval_results.json
  model_card.md
  validation_report.md</code></pre>

      <h3>6.4 Deployment Artifacts</h3>

      <pre><code>artifacts/deployment/
  api/
  streamlit_app/
  Dockerfile
  inference_config.yaml
  deployment_readme.md</code></pre>
    </section>

    <section id="roadmap">
      <h2>7. MVP Roadmap</h2>

      <h3>7.1 Suggested Sprint Plan</h3>

      <table>
        <thead>
          <tr>
            <th>Sprint</th>
            <th>Deliverable</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Sprint 1</td><td>Data ingestion pipeline for PDFs and existing Hindi corpus</td></tr>
          <tr><td>Sprint 2</td><td>Clean Hindi corpus in .txt and parquet</td></tr>
          <tr><td>Sprint 3</td><td>Synthetic Hindi generation and validation pipeline</td></tr>
          <tr><td>Sprint 4</td><td>Tokenizer experiments: 8k, 16k, 32k</td></tr>
          <tr><td>Sprint 5</td><td>Publish tokenizer and Python SDK</td></tr>
          <tr><td>Sprint 6</td><td>Train 10M smoke model</td></tr>
          <tr><td>Sprint 7</td><td>Train 100M MVP model</td></tr>
          <tr><td>Sprint 8</td><td>Build OpenAI-based validation harness</td></tr>
          <tr><td>Sprint 9</td><td>Save model with model card and validation report</td></tr>
          <tr><td>Sprint 10</td><td>FastAPI deployment</td></tr>
          <tr><td>Sprint 11</td><td>Streamlit testing app</td></tr>
          <tr><td>Sprint 12</td><td>Optional vLLM/OpenAI-compatible serving</td></tr>
        </tbody>
      </table>

      <h3>7.2 MVP Stage Gates</h3>

      <table>
        <thead>
          <tr>
            <th>Gate</th>
            <th>Output</th>
            <th>Exit Criteria</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Gate 1</td><td>Clean corpus</td><td>Hindi text extracted, filtered, and split</td></tr>
          <tr><td>Gate 2</td><td>Tokenizer</td><td>Tokenizer trained, evaluated, and published</td></tr>
          <tr><td>Gate 3</td><td>Smoke training</td><td>10M model trains successfully</td></tr>
          <tr><td>Gate 4</td><td>MVP training</td><td>100M model trained and validated</td></tr>
          <tr><td>Gate 5</td><td>External validation</td><td>OpenAI judge report generated</td></tr>
          <tr><td>Gate 6</td><td>Model saving</td><td>Reloadable model artifact created</td></tr>
          <tr><td>Gate 7</td><td>API deployment</td><td>API serves generation requests</td></tr>
          <tr><td>Gate 8</td><td>Streamlit app</td><td>Manual testing UI works</td></tr>
        </tbody>
      </table>
    </section>

    <section id="decisions">
      <h2>8. Key Design Decisions</h2>

      <table>
        <thead>
          <tr>
            <th>Decision</th>
            <th>Recommendation</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Main corpus</td><td>Real Hindi text</td></tr>
          <tr><td>Synthetic corpus</td><td>Only augmentation</td></tr>
          <tr><td>File format</td><td>Parquet + txt</td></tr>
          <tr><td>Tokenizer</td><td>Train independently</td></tr>
          <tr><td>Tokenizer vocab</td><td>Evaluate 8k, 16k, 32k</td></tr>
          <tr><td>Model architecture</td><td>Decoder-only Transformer</td></tr>
          <tr><td>First model</td><td>10M smoke model</td></tr>
          <tr><td>Real MVP model</td><td>100M–150M model</td></tr>
          <tr><td>Validation</td><td>Intrinsic metrics + Hindi prompts + OpenAI judge</td></tr>
          <tr><td>Deployment</td><td>FastAPI first</td></tr>
          <tr><td>Testing UI</td><td>Streamlit</td></tr>
          <tr><td>Future serving</td><td>vLLM if concurrency needed</td></tr>
        </tbody>
      </table>

      <h3>8.1 Final MVP Recommendation</h3>

      <pre><code>1. Build real Hindi corpus first.
2. Add synthetic Hindi only as augmentation.
3. Train tokenizer independently and freeze it.
4. Publish tokenizer with README, vocabulary, config, and SDK.
5. Train a tiny 10M model only as pipeline validation.
6. Train a 100M–150M model as the real MVP.
7. Validate using loss, perplexity, Hindi prompt suite, and OpenAI judge.
8. Save model with model card, tokenizer, configs, and validation report.
9. Deploy first with FastAPI + Transformers.
10. Build Streamlit testing app.
11. Add vLLM only after concurrency or OpenAI-compatible serving is required.</code></pre>
    </section>

    <section id="success-criteria">
      <h2>9. MVP Success Criteria</h2>

      <p>The MVP is successful if:</p>

      <ol>
        <li>A clean Hindi corpus is built and stored in .txt and parquet</li>
        <li>Tokenizer is trained independently and published</li>
        <li>Tokenizer can be loaded through Python SDK</li>
        <li>A smoke SLM can be trained end-to-end</li>
        <li>An MVP Hindi SLM can generate coherent Hindi</li>
        <li>Validation reports are generated</li>
        <li>OpenAI judge can score model outputs</li>
        <li>Model is saved in reloadable format</li>
        <li>API can serve generation requests</li>
        <li>Streamlit app can test the model interactively</li>
      </ol>

      <div class="success">
        <p>
          This MVP design keeps the implementation simple while preserving the most important engineering controls:
          reproducibility, tokenizer independence, model validation, artifact versioning, and deployability.
        </p>
      </div>
    </section>

  </div>
</body>
</html>