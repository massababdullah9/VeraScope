# 🔎 VERASCOPE
### Evidence-Driven AI Research & Intelligence System

**An Instrument for Examining Truth.**

Verascope is an AI-powered research system developed in Python and Google Colab. It combines locally hosted large language models, web retrieval, semantic ranking, evidence analysis, and multi-stage reasoning to transform research questions into structured, source-supported reports.

Rather than simply generating answers, Verascope is designed to examine evidence, identify conflicting information, evaluate individual claims, detect potential bias, and communicate uncertainty.

Its central objective is to make AI-assisted research more transparent, systematic, and evidence-driven.

---

## 🧠 Core Capabilities

### 🔍 1. Intelligent Web Research
- Real web retrieval using DDGS.
- Fetches full webpage content rather than relying exclusively on search snippets.
- Extracts webpage text using Trafilatura.
- Semantically ranks retrieved content.
- Uses locally cached webpage content to reduce repeated retrieval.

### ⚖️ 2. Domain-Aware Research
- Identifies relevant research domains.
- Applies domain-aware safety instructions across seven domains.
- Routes and scopes research questions before information retrieval.
- Supports focused and multi-source research.

### 🌐 3. Contested-Topic Analysis
- Detects topics involving competing perspectives.
- Uses diversified, perspective-aware retrieval.
- Conducts separate research for individual perspectives.
- Produces a dedicated Perspectives section in contested-topic reports.

### 🛡️ 4. Prompt-Injection Protection
- Detects potentially malicious instructions in retrieved webpage content.
- Separates untrusted external content from system instructions.
- Applies defensive content-handling mechanisms.

### 🧾 5. Claim Extraction & Confidence Scoring
- Extracts individual claims from generated research.
- Evaluates confidence at the claim level.
- Caps overall confidence according to the weakest supporting evidence.
- Accounts for unverified citations in confidence assessment.

### 🔗 6. Citation Verification
- Checks cited claims against retrieved webpage content.
- Identifies citations with insufficient textual support.
- Reports citation coverage and verification statistics.

### ⚔️ 7. Conflict Detection
- Identifies potentially conflicting research claims.
- Helps distinguish disagreements between sources.
- Supports more balanced research interpretation.

### 🧠 8. Self-Critique & Bias Analysis
- Reviews generated answers before finalization.
- Applies a revision pass after self-critique.
- Performs bias analysis and another revision pass.
- Examines source diversity and potentially loaded language.

### 📑 9. Structured Research Reports
- Generates organized research reports.
- Includes supporting sources and credibility assessments.
- Presents confidence information and detected conflicts.
- Records retrieval notes and self-critique findings.
- Supports styled HTML report rendering.

---

## 🏗️ System Architecture

Verascope follows a structured research pipeline:

```text
             USER QUERY
                 |
                 v
          QUERY SCOPING
                 |
                 v
        DOMAIN IDENTIFICATION
                 |
                 v
         RESEARCH PLANNING
                 |
                 v
        WEB INFORMATION SEARCH
                 |
                 v
        FULL-PAGE EXTRACTION
                 |
                 v
        SEMANTIC RANKING
                 |
                 v
        EVIDENCE COLLECTION
                 |
                 v
        LOCAL LLM REASONING
                 |
                 v
          SELF-CRITIQUE
                 |
                 v
          BIAS ANALYSIS
                 |
                 v
          CLAIM EXTRACTION
                 |
                 v
        CONFIDENCE SCORING
                 |
                 v
        CITATION VERIFICATION
                 |
                 v
         CONFLICT DETECTION
                 |
                 v
       STRUCTURED RESEARCH REPORT
```

The pipeline includes bounded adaptive retrieval and separate perspective research for applicable deep-mode queries.

---

## 🤖 AI & Technology Stack

| Component | Technology |
|---|---|
| Language | Python |
| Environment | Google Colab |
| Primary LLM | Qwen2.5-14B-Instruct |
| Optional smaller LLM | Qwen2.5-3B-Instruct |
| Embedding Model | all-MiniLM-L6-v2 |
| Model Framework | Hugging Face Transformers |
| Quantization | BitsAndBytes 4-bit |
| Deep Learning | PyTorch |
| Semantic Retrieval | Sentence Transformers |
| Web Search | DDGS |
| Web Extraction | Trafilatura |
| HTTP Requests | Requests |
| Numerical Processing | NumPy |
| Interface | IPyWidgets |
| Persistent Storage | Google Drive JSON files |

### Local Model Inference

Unlike systems dependent on paid AI APIs, Verascope performs its language-model inference locally within the Google Colab runtime.

Default configuration:

- Model: `Qwen/Qwen2.5-14B-Instruct`
- Quantization: 4-bit
- Default hardware target: NVIDIA T4 GPU
- Embedding model: `sentence-transformers/all-MiniLM-L6-v2`
- API key requirement: None

The notebook also supports an optional dual-model configuration using Qwen2.5-3B for smaller tasks and Qwen2.5-14B for research generation.

---

## 🚀 Getting Started

### Requirements

- Google account.
- Google Colab.
- GPU-enabled runtime.
- Internet connection for web retrieval and model downloads.
- Google Drive access for persistent history and page caching.

### 1. Open Google Colab

Visit:

https://colab.research.google.com/

### 2. Upload the Notebook

Open `verascope_colab.ipynb` in Google Colab.

### 3. Configure GPU Runtime

Navigate to:

**Runtime → Change runtime type → T4 GPU**

The default Qwen2.5-14B-Instruct model uses 4-bit quantization and is configured for a single T4 GPU.

Actual memory availability can vary depending on the Colab session.

### 4. Execute Notebook Cells

Run the notebook sequentially, beginning with the setup section.

The notebook installs the required dependencies, initializes the language models, and prepares the retrieval pipeline.

### 5. Authorize Google Drive

When prompted, authorize Google Drive access.

This allows Verascope to persist:
- Research session history.
- Retrieved webpage cache.

### 6. Start Researching

Once initialization is complete, use the interactive notebook interface to submit research questions.

---

## ⚡ Research Modes

Verascope supports two research modes:

| Feature | Quick Mode | Deep Mode |
|---|---|---|
| Query scoping | Yes | Yes |
| Web retrieval | Optional | Optional |
| Full research generation | Yes | Yes |
| Adaptive retrieval | No | Yes |
| Separate perspective research | No | Yes |
| Self-critique | No | Yes |
| Bias analysis | No | Yes |
| Claim extraction | No | Yes |
| Confidence scoring | No | Yes |
| Citation verification | No | Yes |
| Conflict detection | No | Yes |

**Quick Mode:** A faster research path that performs scoping and research without the full verification and critique pipeline.

**Deep Mode:** The comprehensive research workflow with adaptive retrieval where needed, self-critique, bias analysis, claim-level confidence, citation checks, and conflict detection.

---

## 📊 Evaluation Framework

Verascope includes a built-in evaluation harness containing 15 benchmark questions.

The benchmark covers:

- Stable factual questions.
- Common misconception checks.
- Deliberately unanswerable questions.
- Recognition of insufficient information.
- Behaviour when reliable answers cannot be established.

### Evaluation Methods

**1. Keyword Matching**

Checks whether expected answer terms or refusal indicators appear in the generated report.

**2. LLM-Based Judging**

Uses the local language model to assess answers against expected behaviour.

**3. Confidence Calibration**

Groups results according to stated confidence levels to examine whether higher-confidence answers are more frequently judged correct.

**Important limitation:** The LLM judge uses the same model family as the research system, so its results are not an independent evaluation of factual accuracy.

---

## 🔐 Security & Reliability

Security-conscious development includes:

- SSRF protection.
- Spoofed-domain checks.
- Unsafe-link handling.
- Prompt-injection detection.
- Citation verification.
- Cache handling.
- Export path traversal protection in the broader project implementation.

The notebook also uses defensive pipeline execution, allowing selected optional stages to fail gracefully while recording pipeline warnings.

---

## 💾 Session Management

Verascope includes persistent research history through Google Drive.

Available operations include:

- Ask research questions.
- View previous research sessions.
- Clear research history.
- Review model usage information.
- Reopen previous reports through the interactive interface.

---

## 🚧 Project Status

**Colab Research Implementation**

The uploaded Colab notebook contains the core research pipeline, local model integration, retrieval system, evidence analysis, verification mechanisms, evaluation harness, session management, and interactive interface.

It is designed to operate as a Google Colab-based research environment rather than a separately deployed web application.

---

## 🔮 Future Scope

- More independent factual evaluation.
- Expanded benchmark coverage.
- Improved evidence-quality assessment.
- Advanced multi-source verification.
- More comprehensive research calibration.
- Enhanced research visualization.
- Expanded domain-specific research workflows.

---

## 👨‍💻 Author

**Massab Abdullah**

Artificial Intelligence | Machine Learning | Generative AI | Research Engineering

---

## 📌 Philosophy

AI should not simply produce answers. It should examine the evidence behind them.

**VERASCOPE — An Instrument for Examining Truth.**

*Research beyond information. Intelligence grounded in evidence.*
