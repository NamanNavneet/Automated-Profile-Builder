# Automated Dynamic Profile Builder 🧠

> An AI-powered Streamlit application that ingests client documents (PDFs) and automatically generates rich, multi-dimensional customer personas with dynamic behavioral contexts and conversational instructions — purpose-built for sales rep training and AI-driven coaching platforms.

---

## Overview

The **Automated Dynamic Profile Builder** eliminates the manual, time-consuming work of crafting realistic customer personas for sales simulation and coaching tools. By feeding it client-specific source documents (medical data sheets, clinical briefs, account plans, etc.), the system uses **GPT-4.1 with vision** to extract, understand, and structure the information into a fully editable, publishable profile that powers downstream AI conversation engines.

The system operates in two modes:
- 🟡 **Draft Mode** — Build, generate, edit, and lock each segment of the profile interactively
- 🟢 **Published Mode** — The finalized profile is locked, live, and ready for use in simulation/coaching flows

---

## Problem It Solves

In AI-driven sales training platforms (like Simulate.AI or Coach.AI), each conversation simulation requires a **detailed, contextually accurate customer persona** — with a name, clinical background, behavioral dimensions (call type, objection stance, emotional state, etc.), and specific conversational instructions for the AI to follow.

Manually crafting these profiles:
- Takes hours of expert analysis per persona
- Is inconsistent across clients and therapeutic areas
- Cannot scale across dozens of customer archetypes

This tool **automates the entire pipeline** — from raw PDFs to a publish-ready, structured persona profile — in minutes.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     USER (Draft Mode)                           │
│  Client Name + User Role + Customer Role + # Dimensions         │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                   PDF INGESTION LAYER                           │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  pdf2image → Pages → Base64 PNG Encoding                 │   │
│  │  Parallel Processing (ThreadPoolExecutor, MAX_WORKERS=5) │   │
│  │  GPT-4.1 Vision API per page → JSON extraction           │   │
│  └──────────────────────────────────────────────────────────┘   │
│  Output: structured page-level text + merged document string    │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│              LLM EXTRACTION PIPELINE (GPT-4.1)                  │
│                                                                 │
│  Step 1: extract_persona_and_dimensions()                       │
│    → Customer Personas (name + description)                     │
│    → N Dimensions with options (e.g., Call Type: [Phone, F2F])  │
│                                                                 │
│  Step 2: extract_static_customer_background()                   │
│    → Customer Name                                              │
│    → Customer Description (fixed, non-scenario-dependent)      │
│                                                                 │
│  Step 3: extract_dynamic_dimension_context()                    │
│    → Per Dimension × Per Option:                                │
│       • description: what this option means clinically          │
│       • typical_context: what situation triggers this option    │
│                                                                 │
│  Step 4: extract_dynamic_behavior_instructions()                │
│    → Per Dimension × Per Option:                                │
│       • List of conversational instructions for the AI persona  │
│                                                                 │
│  Step 5: extract_and_merge_all_documents()                      │
│    → Full document intelligence / background reference text     │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│              STREAMLIT EDITOR (Sidebar)                         │
│                                                                 │
│  Each segment is independently editable and lockable:           │
│  ┌──────────────────────┬──────────────────────────────────┐    │
│  │ Segment              │ Lock State                       │    │
│  ├──────────────────────┼──────────────────────────────────┤    │
│  │ Persona              │ persona_locked                   │    │
│  │ Dimensions           │ dimensions_locked                │    │
│  │ Static Background    │ static_locked                    │    │
│  │ Dynamic Context      │ dynamic_locked                   │    │
│  │ Dynamic Instructions │ instructions_locked              │    │
│  │ Document Intelligence│ doc_intel_locked                 │    │
│  └──────────────────────┴──────────────────────────────────┘    │
│                                                                 │
│  Global Lock ALL / Unlock ALL available                         │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│              PUBLISH & LIVE SCENARIO VIEW                       │
│                                                                 │
│  All 6 segments locked → "Publish" button enabled              │
│  Published Mode activates scenario selector sidebar:            │
│    • Radio buttons per dimension → select active option         │
│    • Live persona panel (name + description)                    │
│    • Live scenario context (description + typical context)      │
│    • Live conversational instructions for selected combination  │
│    • Document Intelligence reference pane                       │
└─────────────────────────────────────────────────────────────────┘
```

---

## Core Pipeline Functions (`helper.py`)

### 1. PDF Processing

| Function | Description |
|---|---|
| `process_multiple_pdfs(pdf_paths, output_dir)` | Async orchestrator — processes all PDFs in parallel |
| `process_single_pdf(pdf_path, output_dir)` | Converts one PDF to images (via `pdf2image`) then calls GPT-4.1 Vision per page |
| `build_final_document_prompt(results)` | Merges all extracted page texts into a single master document string |
| `extract_and_merge_all_documents(results)` | Produces the final "Document Intelligence" background reference block |

**PDF Processing Detail:**
- PDFs are converted to PNG images page-by-page using `pdf2image`
- Each page image is Base64-encoded and passed to GPT-4.1 with vision (`gpt-4.1`)
- Pages are processed in parallel using `ThreadPoolExecutor` with `MAX_WORKERS=5`
- Per-PDF results are saved to `CLIENT_DATA/{client_name}_extracted_results/`

---

### 2. LLM Extraction Chain

#### Step 1 — `extract_persona_and_dimensions(merged_doc_text, num_dimensions, user_role, customer_role)`
Extracts from the full document:
- **Customer Personas** — a list of archetypes with `persona` (name/type) and `description`
- **Dimensions** — a configurable number (`num_dimensions`) of scenario axes, each with a list of options

Example output:
```json
{
  "customer_personas": [
    { "persona": "Skeptical Neurologist", "description": "High-prescribing KOL, data-driven, resistant to new entrants" }
  ],
  "dimensions": {
    "Call Type": ["First Call", "Follow-Up", "objection Handling"],
    "Emotional State": ["Neutral", "Frustrated", "Curious"],
    "Prescribing Stage": ["Naive", "Early Adopter", "Experienced"]
  }
}
```

---

#### Step 2 — `extract_static_customer_background(merged_doc_text, persona, dimensions)`
Generates a **fixed customer profile** that does not change with scenario selection:
```json
{
  "customer_name": "Dr. Sarah Mitchell",
  "customer_description": "Senior Neurologist at Mass General. 15 years post-residency. Primary focus on rare autoimmune diseases. Published 3 peer-reviewed papers on FcRn biology..."
}
```

---

#### Step 3 — `extract_dynamic_dimension_context(merged_doc_text, dimensions, static_background)`
For every dimension × option combination, generates:
```json
{
  "Call Type": {
    "First Call": {
      "description": "Initial outreach to introduce the therapy.",
      "typical_context": "Rep has secured a 10-minute slot before the doctor's morning rounds."
    },
    "objection Handling": {
      "description": "Doctor raises efficacy or safety concerns.",
      "typical_context": "Doctor has read a competing study and questions the ADAPT+ trial data."
    }
  }
}
```

---

#### Step 4 — `extract_dynamic_behavior_instructions(merged_doc_text, static_background, dynamic_context)`
For every dimension × option, generates a list of **AI behavioral instructions**:
```json
{
  "Call Type": {
    "First Call": [
      "Introduce yourself as unfamiliar with this sales rep.",
      "Show moderate curiosity but maintain professional skepticism.",
      "Do not volunteer clinical trial data unprompted."
    ],
    "objection Handling": [
      "Reference the competing study by name if the rep does not address it first.",
      "Maintain a firm but not hostile tone.",
      "Yield only when the rep cites specific subgroup data."
    ]
  }
}
```

---

### 3. State Management

The app uses Streamlit `session_state` with a **progressive lock system** — each segment must be generated, edited, and locked before the next one can be generated. This prevents downstream inconsistency.

| State Key | Type | Purpose |
|---|---|---|
| `persona_scenarios` | dict | Stores personas + dimensions |
| `static_persona` | dict | Stores static customer background |
| `dynamic_context` | dict | Stores per-option context descriptors |
| `dynamic_instructions` | dict | Stores per-option behavior instruction lists |
| `doc_intel_text` | str | Stores merged document intelligence |
| `pdfs_processed` | bool | Gates sidebar and editor rendering |
| `segments_published` | bool | Activates Published Mode |
| `*_locked` | bool | Per-segment lock flags (6 total) |

**Key state utility functions:**

| Function | Purpose |
|---|---|
| `reset_entire_app_state()` | Full reset when "Generate Prompt" is clicked for a new client |
| `reset_sidebar_state()` | Clears sidebar widget state + locks without touching PDF results |
| `refresh_segment(...)` | Generic handler to re-generate any single segment independently |
| `clear_persona_dimension_widget_state()` | Clears widget keys for persona + dimension inputs only |

---

## App Flow — Step by Step

```
1. Enter Client Name, User Role (e.g. "Sales Rep"), Customer Role (e.g. "NCM"), # Dimensions
   │
2. Upload one or more PDFs → Save → Process PDFs
   │  (pdf2image + GPT-4.1 Vision → merged document text)
   │
3. [AUTO] Extract Personas + Dimensions from merged text
   │
4. [SIDEBAR] Edit Persona name/description → 🔒 Lock Persona
   │
5. [SIDEBAR] Edit Dimensions + Options (add/rename/delete) → 🔒 Lock Dimensions
   │
6. Generate Static Background → Edit → 🔒 Lock Static
   │
7. Generate Dynamic Context → Edit per dimension/option → 🔒 Lock Dynamic Context
   │
8. Generate Dynamic Instructions → Edit per option → 🔒 Lock Instructions
   │
9. Generate Document Intelligence → Review → 🔒 Lock Doc Intel
   │
10. All 6 locked → 🚀 Publish
    │
11. [PUBLISHED MODE] Scenario selector sidebar active:
    └── Select dimension options → Live persona + context + instructions rendered
```

---

## Editable Elements

Every AI-generated output is **fully human-editable before locking**:

| Element | What You Can Edit |
|---|---|
| Persona | Name and description |
| Dimensions | Rename dimensions, rename/add/delete options |
| Static Background | Customer name and full description |
| Dynamic Context | Option names, descriptions, typical context per option |
| Dynamic Instructions | Option names, add/edit/delete individual instruction strings |
| Document Intelligence | Full freetext background block |

Each segment also has a **🔄 Refresh** button to re-generate from GPT without losing other segments.

---

## Published Mode — Live Scenario View

Once published, the sidebar transforms into a **scenario selector**:

- **Dimension radios** — select one option per dimension (e.g., Call Type = "objection Handling")
- **Persona Panel** — static customer name + description always visible
- **Scenario Context** — the description and typical context for the selected combination
- **Conversational Instructions** — bullet list of AI behavior rules for the exact selected scenario
- **Document Intelligence** — full background reference text for the AI engine

This output is consumed directly by conversation simulation engines (e.g., Simulate.AI) to configure the AI persona for a training session.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend / UI** | Streamlit |
| **LLM** | OpenAI GPT-4.1 (`gpt-4.1`) with Vision |
| **PDF Processing** | `pdf2image`, `Pillow (PIL)` |
| **Image Encoding** | Base64 PNG |
| **Async I/O** | `asyncio`, `aiohttp` (timeout: 300s) |
| **Parallelism** | `concurrent.futures.ThreadPoolExecutor` (MAX_WORKERS=5) |
| **State Management** | `streamlit.session_state` |
| **Data Format** | JSON (all LLM outputs structured) |
| **Storage** | Local filesystem (`CLIENT_DATA/`) |

---

## File Structure

```
project/
├── app-2.py                          # Main Streamlit application
├── helper.py                         # All LLM calls, PDF processing, state utilities
└── CLIENT_DATA/
    ├── {client_name}_raw_pdfs/       # Uploaded PDFs stored here
    └── {client_name}_extracted_results/  # Per-PDF GPT extraction results (JSON)
```

---

## Setup & Installation

### Prerequisites

```bash
pip install streamlit openai pdf2image pillow aiohttp
```

> `pdf2image` requires `poppler` to be installed on the system:
> - **Ubuntu/Debian**: `sudo apt-get install poppler-utils`
> - **macOS**: `brew install poppler`
> - **Windows**: Download poppler binaries and add to PATH

### Environment

Set your OpenAI API key in `helper.py` or via environment variable:

```bash
export OPENAI_API_KEY="your-api-key-here"
```

### Run

```bash
streamlit run app-2.py
```

---

## Configuration

| Parameter | Location | Default | Description |
|---|---|---|---|
| `MODEL_R` | `helper.py` | `"gpt-4.1"` | OpenAI model used for all extractions |
| `MAX_WORKERS` | `helper.py` | `5` | Parallel threads for PDF page processing |
| `aiohttp timeout` | `helper.py` | `300s` | HTTP timeout for async LLM calls |
| `DIMENSIONS_NEEDED` | `app-2.py` UI | `4` | Default number of scenario dimensions to generate |
| `CLIENT_BASE_DIR` | `app-2.py` | `"CLIENT_DATA"` | Root directory for client data storage |

---

## Key Design Decisions

### Why GPT-4.1 Vision for PDFs?
Client documents in pharma/medical contexts are often complex layouts — tables, clinical data, charts, branded formatting. Text extraction tools (PyMuPDF, pdfplumber) lose structure. GPT-4.1 Vision processes each page as an image, preserving layout context and extracting semantically rich information.

### Why a Progressive Lock System?
Each downstream extraction depends on upstream outputs (e.g., Dynamic Context needs Static Background finalized). Locking prevents accidental edits from invalidating downstream data, and gives the user full editorial control at every stage before committing.

### Why Async + ThreadPoolExecutor?
Processing a 20-page PDF with 5 parallel workers reduces wall time from ~60s to ~15s. The `aiohttp` layer handles concurrent LLM calls for multi-PDF workflows.

---

## Skills Demonstrated

`Generative AI` · `GPT-4.1 Vision` · `Multi-step LLM Pipelines` · `PDF Document Intelligence` · `Prompt Engineering` · `Streamlit App Development` · `Async Python (asyncio / aiohttp)` · `Parallel Processing` · `State Machine Design` · `Structured JSON Extraction` · `Pharma Sales Enablement`
