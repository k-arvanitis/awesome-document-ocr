# Awesome Document OCR [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![Last Updated](https://img.shields.io/github/last-commit/k-arvanitis/awesome-document-ocr)

> A curated list of modern OCR and document understanding systems — from classical baselines to VLM-powered pipelines, with a focus on RAG-ready structured output.
>
> Last verified: November 2026 (licenses, parameter counts, and links checked against model cards and repos).

## Contents

- [The Mental Model](#-the-mental-model)
- [Reference Architecture](#-reference-architecture)
- [Suggested Use Cases](#-suggested-use-cases)
- [VLM-based OCR](#-vlm-based-ocr-next-gen--most-important)
- [Document Parsing & Structuring](#-document-parsing--structuring)
- [Table Extraction](#-table-extraction)
- [OCR Pipelines & Tooling](#️-ocr-pipelines--tooling)
- [Benchmarks & Datasets](#-benchmarks--datasets)
- [Classical OCR](#-classical-ocr-baselines)
- [Comparisons & Insights](#-comparisons--insights)
- [Final Take](#-final-take)

---

## 📈 Why This Repo Exists

The OCR ecosystem is fragmented. Dozens of tools solve overlapping problems with wildly different trade-offs — and the space is evolving rapidly as Vision-Language Models redefine what "OCR" even means.

This repo helps engineers **navigate, evaluate, and combine** these tools into production-grade document intelligence pipelines.

---

## 🧭 The Mental Model

OCR is no longer just text extraction. It is evolving into **Document Intelligence**:

- Classical OCR extracts characters. VLM OCR *understands* documents.
- Individual models matter less than the pipeline around them.
- The winning stack in 2026: **VLM OCR → structured parsing → table extraction → RAG-ready output**.

---

## 🧱 Reference Architecture

```
PDF / Image
    │
    ▼
VLM-based OCR          ← understands layout, tables, formulas
    │
    ▼
Document Parser        ← converts to clean Markdown / JSON
    │
    ▼
Table Extractor        ← handles structured data separately
    │
    ▼
Structured Output      ← text chunks, table records, metadata
    │
    ▼
RAG System             ← vector store, retrieval, generation
```

---

## 💡 Suggested Use Cases

| Use Case | Recommended Stack |
|---|---|
| RAG pipeline ingestion | VLM OCR → Docling → chunked Markdown |
| Table-heavy PDF processing | Nougat / Donut + Table Transformer → JSON |
| Scientific paper parsing | Nougat → structured sections + formulas |
| Enterprise document processing | Unstructured + LayoutLMv3 → JSON schema |
| Multilingual document OCR | PaddleOCR + Marker → Markdown |

---

## 🔥 VLM-based OCR (Next-Gen — Most Important)

> These models treat documents as images and apply vision-language understanding. They handle complex layouts, formulas, tables, and handwriting far better than classical OCR.

---

### GLM-OCR

| Field | Detail |
|---|---|
| **GitHub** | [github.com/zai-org/GLM-OCR](https://github.com/zai-org/GLM-OCR) |
| **Model (HF)** | [huggingface.co/zai-org/GLM-OCR](https://huggingface.co/zai-org/GLM-OCR) |
| **Type** | VLM OCR |
| **License** | Open Source (MIT weights, Apache 2.0 code) |
| **Output** | Markdown, JSON |

**Description:** 0.9B-parameter document-parsing VLM from Z.ai (Zhipu AI), released in early 2026. Served with vLLM or SGLang, also available through a hosted API and the `glmocr` Python SDK. [Technical report](https://arxiv.org/abs/2603.10910).

**Strengths:** Small footprint, reports 94.6 on OmniDocBench v1.5 (self-reported), permissive license.

---

### Qianfan-OCR

| Field | Detail |
|---|---|
| **Model (HF)** | [huggingface.co/baidu/Qianfan-OCR](https://huggingface.co/baidu/Qianfan-OCR) |
| **Hosted API** | [qianfan.cloud.baidu.com](https://qianfan.cloud.baidu.com) |
| **Type** | VLM OCR |
| **License** | Open Weights (Apache 2.0); hosted API is closed |
| **Output** | Structured JSON, text |

**Description:** Baidu's 4.7B-parameter document-understanding VLM, released March 2026 with open weights. Listed on the OmniDocBench leaderboard.

**Strengths:** Forms, tables, and scanned documents; self-hostable or available via Baidu's API.

---

### LightOnOCR-2-1B

| Field | Detail |
|---|---|
| **Link** | [huggingface.co/lightonai/LightOnOCR-2-1B](https://huggingface.co/lightonai/LightOnOCR-2-1B) |
| **Type** | VLM OCR |
| **License** | Open Weights |
| **Output** | Markdown |

**Description:** Compact 1B-parameter VLM fine-tuned for high-accuracy OCR. Designed for efficient inference on CPU/GPU without sacrificing layout understanding.

**Strengths:** Small footprint, fast, strong on mixed-layout documents, self-hostable.

**Update:** [LightOnOCR-3](https://huggingface.co/lightonai/LightOnOCR-3-0.8B) (0.85B and 4.5B variants, Apache 2.0) followed in October 2026.

---

### dots.ocr

| Field | Detail |
|---|---|
| **Link** | [github.com/studio-dots-ai/dots.ocr](https://github.com/studio-dots-ai/dots.ocr) |
| **Type** | VLM OCR |
| **License** | Open Source (MIT) |
| **Output** | Markdown, structured text |

**Description:** Full 3B-parameter vision-language model from RedNote that unifies layout detection, text recognition, and reading order into a single model. Not a wrapper — a purpose-built multilingual document parsing VLM.

**Strengths:** End-to-end document parsing (tables, formulas, complex layouts) in one model, multilingual, no separate OCR engine required.

**Update:** [dots.mocr](https://github.com/studio-dots-ai/dots.mocr) (MIT, 3B) extends it to multimodal parsing beyond documents.

---

### PaddleOCR-VL

| Field | Detail |
|---|---|
| **Link** | [github.com/PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) |
| **Model (HF)** | [huggingface.co/PaddlePaddle/PaddleOCR-VL-1.6](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.6) |
| **Type** | VLM OCR |
| **License** | Open Source (Apache 2.0) |
| **Output** | Markdown, JSON |

**Description:** Baidu's 0.9B-parameter document-parsing VLM, pairing layout analysis with a vision-language recognizer ([paper](https://arxiv.org/abs/2510.14528)). Original release October 2025; v1.5 (January 2026) and v1.6 (May 2026) followed.

**Strengths:** Multilingual, compact, consistently near the top of OmniDocBench.

---

### MinerU2.5-Pro

| Field | Detail |
|---|---|
| **Link** | [github.com/opendatalab/MinerU](https://github.com/opendatalab/MinerU) |
| **Model (HF)** | [huggingface.co/opendatalab/MinerU2.5-Pro-2605-1.2B](https://huggingface.co/opendatalab/MinerU2.5-Pro-2605-1.2B) |
| **Type** | VLM OCR / Document Parser |
| **License** | Open Weights (Apache 2.0 for Pro-2605; earlier MinerU2.5-2509 weights are AGPL-3.0); repo uses a custom license, check before commercial use |
| **Output** | Markdown, JSON |

**Description:** OpenDataLab's 1.2B-parameter document parsing model and the toolkit around it (PDF-to-Markdown, tables, formulas, OCR).

**Strengths:** Compact, accurate on tables and formulas, actively released.

---

### DeepSeek-OCR

| Field | Detail |
|---|---|
| **Link** | [github.com/deepseek-ai/DeepSeek-OCR](https://github.com/deepseek-ai/DeepSeek-OCR) |
| **Model (HF)** | [huggingface.co/deepseek-ai/DeepSeek-OCR-2](https://huggingface.co/deepseek-ai/DeepSeek-OCR-2) |
| **Type** | VLM OCR |
| **License** | Open Source (MIT for v1, Apache 2.0 for v2) |
| **Output** | Markdown |

**Description:** DeepSeek's OCR VLM built around compressing page images into few vision tokens. v1 released October 2025, v2 January 2026.

**Strengths:** High throughput per page, suited to bulk batch conversion.

---

### HunyuanOCR

| Field | Detail |
|---|---|
| **Link** | [github.com/Tencent-Hunyuan/HunyuanOCR](https://github.com/Tencent-Hunyuan/HunyuanOCR) |
| **Model (HF)** | [huggingface.co/tencent/HunyuanOCR](https://huggingface.co/tencent/HunyuanOCR) |
| **Type** | VLM OCR |
| **License** | Open Weights (Tencent Hunyuan Community License, not OSI-approved) |
| **Output** | Markdown, structured text |

**Description:** Tencent's lightweight end-to-end OCR VLM. v1.0 released November 2025; v1.5 (July 2026) adds speculative decoding and llama.cpp deployment.

**Strengths:** End-to-end parsing, text-image translation, local deployment. Check the license terms before commercial use.

---

### Chandra OCR 2

| Field | Detail |
|---|---|
| **Link** | [github.com/datalab-to/chandra](https://github.com/datalab-to/chandra) |
| **Model (HF)** | [huggingface.co/datalab-to/chandra-ocr-2](https://huggingface.co/datalab-to/chandra-ocr-2) |
| **Type** | VLM OCR |
| **License** | Open Source code (Apache 2.0); weights modified OpenRAIL-M (free for research, personal use, and startups under $2M funding/revenue) |
| **Output** | Markdown, HTML, JSON with layout |

**Description:** Datalab's 5B-parameter document OCR model (Chandra 2, March 2026). Runs locally via HuggingFace or against a vLLM server; supports 90+ languages.

**Strengths:** Handwriting, forms with checkboxes, math, and tables. Reports 85.8 on olmOCR-Bench (self-reported).

---

### Donut

| Field | Detail |
|---|---|
| **Link** | [github.com/clovaai/donut](https://github.com/clovaai/donut) |
| **Type** | VLM OCR / Document Understanding |
| **License** | Open Source (MIT) |
| **Output** | JSON, structured text |

**Description:** Document Understanding Transformer from CLOVA AI. Processes document images end-to-end without a separate OCR step — directly outputs structured JSON.

**Strengths:** No OCR engine dependency, strong on forms and receipts, fine-tunable, JSON output ready for downstream tasks.

---

### Nougat

| Field | Detail |
|---|---|
| **Link** | [github.com/facebookresearch/nougat](https://github.com/facebookresearch/nougat) |
| **Type** | VLM OCR — Academic PDFs |
| **License** | Open Source (MIT) |
| **Output** | Markdown (with LaTeX formulas) |

**Description:** Meta's neural optical understanding of academic documents. Converts scientific PDFs — including math formulas and tables — into structured Markdown.

**Strengths:** Best-in-class for academic papers, handles LaTeX equations, preserves document structure faithfully.

---

### LayoutLMv3

| Field | Detail |
|---|---|
| **Link** | [github.com/microsoft/unilm/tree/master/layoutlmv3](https://github.com/microsoft/unilm/tree/master/layoutlmv3) |
| **Type** | Document Understanding Model (multimodal) |
| **License** | Open Source (CC BY-NC-SA 4.0) |
| **Output** | Structured tokens, classification outputs |

**Description:** Microsoft's multimodal model that jointly learns from text, layout, and visual features. State-of-the-art on document understanding benchmarks (DocVQA, FUNSD).

**Strengths:** Layout-aware embeddings, strong for key-value extraction and document classification, integrates with Hugging Face pipelines.

---

### Pix2Struct

| Field | Detail |
|---|---|
| **Link** | [github.com/google-research/pix2struct](https://github.com/google-research/pix2struct) |
| **Type** | VLM — Visually-Situated Language |
| **License** | Open Source (Apache 2.0) |
| **Output** | Structured text, Markdown |

**Description:** Google Research model pretrained to parse visually-situated language — charts, UI screenshots, scientific figures, and document images.

**Strengths:** Handles non-standard document elements (charts, diagrams, infographics), strong on structured visual reasoning tasks.

---

### Watch List

> Recent models that appear on the OmniDocBench leaderboard. Entries here have been checked for weights and license but not benchmarked by this list.

| Model | Weights | License |
|---|---|---|
| OvisOCR3 (0.85B, Oct 2026) | [ATH-MaaS/OvisOCR3](https://huggingface.co/ATH-MaaS/OvisOCR3) | Apache 2.0 |
| TeleOCR (1.4B, Aug 2026) | [XingChen-AGI/TeleOCR](https://huggingface.co/XingChen-AGI/TeleOCR) | Apache 2.0 |
| Youtu-Parsing-Omni (5B, Oct 2026) | [tencent/Youtu-Parsing-Omni](https://huggingface.co/tencent/Youtu-Parsing-Omni) | Custom |

---

## 📄 Document Parsing & Structuring

> These tools take raw OCR output (or native PDFs) and convert them into clean, structured formats suitable for downstream use in RAG or data pipelines.

---

### Docling

| Field | Detail |
|---|---|
| **Link** | [github.com/docling-project/docling](https://github.com/docling-project/docling) |
| **Type** | Document Parser |
| **License** | Open Source (MIT) |
| **Output** | Markdown, JSON, DoclingDocument |

**Description:** IBM Research's document conversion library. Parses PDFs, DOCX, PPTX into structured representations with layout understanding, table detection, and reading order correction.

**Strengths:** Production-grade, integrates with LangChain and LlamaIndex, excellent table and figure handling, fast batch processing.

---

### Granite-Docling

| Field | Detail |
|---|---|
| **Model (HF)** | [huggingface.co/ibm-granite/granite-docling-258M](https://huggingface.co/ibm-granite/granite-docling-258M) |
| **Type** | Document Conversion VLM |
| **License** | Open Weights (Apache 2.0) |
| **Output** | DocTags (converts to Markdown, JSON via Docling) |

**Description:** IBM's 258M-parameter VLM for end-to-end document conversion, released September 2025. Intended to run inside the Docling framework.

**Strengths:** Very small, runs on modest hardware, handles layout, tables, code, and equations in one pass.

---

### Unstructured

| Field | Detail |
|---|---|
| **Link** | [github.com/Unstructured-IO/unstructured](https://github.com/Unstructured-IO/unstructured) |
| **Type** | Document Parser |
| **License** | Open Source (Apache 2.0) |
| **Output** | Structured JSON elements |

**Description:** De facto standard for document ingestion in RAG pipelines. Handles 20+ file types (PDF, HTML, DOCX, images) and segments content into typed elements (Title, Table, NarrativeText, etc.).

**Strengths:** Broadest file format support, RAG-ready chunking strategies, active ecosystem, hosted API available.

---

### Marker

| Field | Detail |
|---|---|
| **Link** | [github.com/datalab-to/marker](https://github.com/datalab-to/marker) |
| **Type** | Document Parser / PDF-to-Markdown |
| **License** | Open Source code (Apache 2.0); weights modified OpenRAIL-M |
| **Output** | Markdown |

**Description:** Converts PDFs to clean Markdown using a pipeline of specialized models for layout detection, table parsing, and formula recognition. Significantly better output quality than naive PDF text extraction.

**Strengths:** High-quality Markdown output, handles multi-column layouts, preserves tables and formulas, GPU-accelerated.

---

### MarkItDown

| Field | Detail |
|---|---|
| **Link** | [github.com/microsoft/markitdown](https://github.com/microsoft/markitdown) |
| **Type** | Document Converter |
| **License** | Open Source (MIT) |
| **Output** | Markdown |

**Description:** Microsoft utility for converting Office documents, PDFs, and other formats to Markdown. Lightweight, fast, and designed for LLM context injection.

**Strengths:** Minimal dependencies, handles DOCX/PPTX/XLSX natively, ideal for enterprise document ingestion.

---

### paper2md

| Field | Detail |
|---|---|
| **Link** | [paper2md.com](https://paper2md.com) |
| **Type** | Web Service / PDF-to-Markdown |
| **License** | SaaS (Free tier: 100 pages/month) |
| **Output** | Markdown + extracted images (ZIP) |

**Description:** Cloud-based converter purpose-built for academic and technical PDFs. Powered by Mistral OCR, it specialises in the elements that break most parsers: multi-line LaTeX equations, borderless research tables, and double-column reading order. Outputs Obsidian/KaTeX/MathJax-ready Markdown with images extracted to a relative `images/` path.

**Strengths:** Zero setup, highest formula accuracy for arXiv-style papers (79 formulas tested, 0 rendering errors), normalises `\(...\)` → `$...$` and handles `\tag{}` correctly, side-by-side PDF/Markdown review UI, RAG-ready clean output.

---

## 📊 Table Extraction

> Tables are a major bottleneck in OCR pipelines. Standard text extraction destroys table structure. These tools preserve it.

Most OCR tools treat tables as flat text — losing row/column relationships entirely. Table extraction requires dedicated models that understand grid structure, merged cells, and borderless layouts.

---

### Table Transformer (TATR)

| Field | Detail |
|---|---|
| **Link** | [github.com/microsoft/table-transformer](https://github.com/microsoft/table-transformer) |
| **Type** | Table Detection & Structure Recognition |
| **License** | Open Source (MIT) |
| **Output** | JSON (cells, rows, columns), CSV |

**Description:** Microsoft Research model (repository archived, last commit June 2024) for table detection and structure recognition in document images. Two-stage pipeline: detect tables, then parse internal structure into rows and columns.

**Strengths:** State-of-the-art on PubTables-1M, handles borderless and complex tables, outputs structured cell data, integrates with document parsing pipelines.

---

## ⚙️ OCR Pipelines & Tooling

> Frameworks and utilities for building end-to-end document processing pipelines.

---

### Byaldi

| Field | Detail |
|---|---|
| **Link** | [github.com/AnswerDotAI/byaldi](https://github.com/AnswerDotAI/byaldi) |
| **Type** | Multimodal Document Retrieval |
| **License** | Open Source (Apache 2.0) |
| **Output** | Retrieved document pages / images |

**Description:** RAG-native library built on ColPali — indexes document pages as visual embeddings and retrieves them without OCR. Treats the page image as the retrieval unit.

**Strengths:** No OCR step required for retrieval, handles complex layouts natively, strong performance on visually rich documents, pairs well with VLM readers.

---

### NeuLume OCR

| Field | Detail |
|---|---|
| **Link** | [ocr.neulume.ai](https://ocr.neulume.ai/en/) |
| **GitHub (MCP server)** | [github.com/neulume/neulume-ocr-mcp](https://github.com/neulume/neulume-ocr-mcp) |
| **Type** | Hosted OCR API / Web Tool |
| **License** | Closed API (freemium); MCP connector repo public with no declared license |
| **Output** | SRT, WebVTT, XLSX, JSONL |

**Description:** OCR API and web tool for extracting burned-in subtitles and on-screen text from video frames (SRT/WebVTT) and batch-processing up to 1,000 images/screenshots (XLSX/JSONL), with a local stdio MCP server. REST API base URL: `https://ocr.neulume.ai/api/v1`.

**Strengths:** Video hard-subtitle extraction with timed subtitle export, batch image OCR up to 1,000 files per batch, spreadsheet/JSONL export, MCP integration for agents.












---

## 📚 Benchmarks & Datasets

---

### olmOCR / olmOCR-Bench

| Field | Detail |
|---|---|
| **GitHub** | [github.com/allenai/olmocr](https://github.com/allenai/olmocr) |
| **Model (HF)** | [huggingface.co/allenai/olmOCR-2-7B-1025](https://huggingface.co/allenai/olmOCR-2-7B-1025) |
| **Type** | Benchmark / Dataset + Model |
| **License** | Open Source (Apache 2.0) |
| **Output** | Evaluation metrics, Markdown |

**Description:** Allen AI's benchmark for evaluating OCR quality on academic and scientific documents. Includes olmOCR 2 (7B, trained with reinforcement learning, October 2025; 82.4 on olmOCR-Bench) and the evaluation suite for measuring document conversion accuracy.

**Strengths:** Rigorous evaluation framework, PDF-to-Markdown quality scoring, covers diverse document types including multi-column and formula-heavy papers.

---

### OmniDocBench

| Field | Detail |
|---|---|
| **GitHub** | [github.com/opendatalab/OmniDocBench](https://github.com/opendatalab/OmniDocBench) |
| **Type** | Benchmark / Dataset |
| **License** | Open Source (Apache 2.0) |
| **Output** | Edit distance, table TEDS, formula CDM |

**Description:** Benchmark of 1,651 PDF pages across 10 document types, scoring text, tables, formulas, and reading order. Currently v1.7 (April 2026) with a public leaderboard.

**Strengths:** Most widely cited benchmark for document parsing. Top models cluster within 1–2 points, and a May 2026 paper ([PureDocBench](https://arxiv.org/abs/2605.07492)) argues it is saturated and possibly contaminated, so treat small gaps as noise.

---

## 🧱 Classical OCR (Baselines)

> Established tools for traditional OCR workflows. Useful as baselines, fallbacks, or for simple single-language documents with clean layouts.

---

### Tesseract

| Field | Detail |
|---|---|
| **Link** | [github.com/tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract) |
| **Type** | Classical OCR Engine |
| **License** | Open Source (Apache 2.0) |
| **Output** | Plain text, hOCR, PDF |

**Description:** The most widely deployed open-source OCR engine. Backed by Google, supports 100+ languages, and serves as the baseline for virtually every OCR benchmark.

**Strengths:** Battle-tested, broad language support, integrates everywhere, fast on clean scans. Struggles with complex layouts, tables, and low-quality images.

---

### PaddleOCR

| Field | Detail |
|---|---|
| **Link** | [github.com/PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) |
| **Type** | Classical OCR — Deep Learning |
| **License** | Open Source (Apache 2.0) |
| **Output** | Text with bounding boxes, Markdown (via PP-Structure) |

**Description:** Baidu's production OCR toolkit built on PaddlePaddle. Includes text detection, recognition, and document layout analysis (PP-Structure) for tables and complex pages.

**Strengths:** Strong multilingual support (80+ languages), fast inference, PP-Structure adds layout analysis, widely used in Asian-language document processing. See also PaddleOCR-VL in the VLM section.

---

## 🧭 Comparisons & Insights

### Why VLM OCR is Different from Classical OCR

| Dimension | Classical OCR | VLM OCR |
|---|---|---|
| Input processing | Pixel → character | Image → semantic understanding |
| Layout handling | Poor on multi-column | Native layout understanding |
| Tables | Destroys structure | Can preserve rows/columns |
| Formulas | Fails entirely | Handles LaTeX-level complexity |
| Context awareness | None | Document-level reasoning |
| Fine-tuning | Limited | Full model fine-tuning possible |

### Why Pipelines Matter More Than Models

No single model handles every document type well. Production systems need:
- **Pre-processing** — page segmentation, deskewing, region routing
- **Specialized extractors** — tables routed to TATR, formulas to Nougat, body text elsewhere
- **Post-processing** — deduplication, reading order correction, schema validation

A mediocre pipeline using good routing beats the best single model.

### Why Table-Heavy PDFs Are Hard

- Table borders are inconsistent (or absent)
- Cell content spans multiple rows/columns
- Header rows are visually but not semantically distinct
- Most OCR models treat tables as prose — destroying relational structure
- Even strong VLMs hallucinate cell content in dense tables

**Practical advice:** Always use a dedicated table extraction step (TATR, Camelot, or Docling's table pipeline). Never rely on raw OCR output for tabular data.

### Where Current Systems Fail

- **Handwritten text at scale** — VLMs improve this but still unreliable in production
- **Low-resolution scans** — preprocessing (denoising, upscaling) is still required
- **Multi-page table continuation** — most models treat pages independently
- **Right-to-left and mixed-direction text** — limited support outside specialized models
- **Speed vs. accuracy** — VLM OCR is 10–100× slower than Tesseract; batching and caching are essential

---

## 🧠 Final Take

OCR in 2026 is not a solved problem — it's a rapidly evolving field being redefined by vision-language models.

The shift is from **text extraction** to **document intelligence**: understanding layout, preserving structure, and producing outputs that are immediately useful in downstream AI systems.

Three principles define the winning approach:

1. **Use VLM OCR as the foundation.** Compact models like PaddleOCR-VL, MinerU2.5-Pro, GLM-OCR, and LightOnOCR outperform classical engines on any non-trivial document — not because they're newer, but because they understand documents rather than just reading pixels.

2. **Build pipelines, not point solutions.** No model handles everything. Route table regions to TATR, formulas to a formula-capable VLM, and use Docling or Unstructured to normalize the output. The pipeline is the product.

3. **Target RAG-ready output from the start.** The end goal is structured, chunked, retrievable content — not raw text. Design your extraction layer to output Markdown or JSON that flows directly into a vector store without post-processing hacks.

The field is moving fast. The tools listed here represent the current frontier — and some will be obsolete within months. The architecture, however, will not.

---

> ✨ Short descriptions are copy-paste ready for direct use in pipelines or technical documentation.

---

*Maintained by [Konstantinos Arvanitis](https://github.com/k-arvanitis) — AI Engineer focused on RAG pipelines and document intelligence systems.*

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0)
