
```markdown
# 🩺 Medical Knowledge Assistant

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-2.5--flash-blueviolet.svg)](https://aistudio.google.com/)
[![FAISS](https://img.shields.io/badge/FAISS-Vector_Search-green.svg)](https://faiss.ai)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Production_Ready-brightgreen.svg)]()

> 🚀 An interactive clinical knowledge compilation assistant combining programmatic tuple-hash lookups, **FAISS inner-product text vectors**, and **Google Gemini 2.5-Flash JSON parsing modes** to build instant diagnostic metrics summaries, risk triage sheets, and plain-language patient education handouts.

---

## 🏗️ System Architecture


```

User Inquiry / Comma-Separated Symptoms Input
│
▼
┌─────────────────────────────┐
│   Sentence-Transformers     │ ← Local Dense Text Token Vectorization
└──────────────┬──────────────┘
│
▼
┌─────────────────────────────┐
│   FAISS Local Index FlatIP  │ ← Semantic Literature Context Extraction
└──────────────┬──────────────┘
│
▼
┌─────────────────────────────────────────────────────────────┐
│            Gemini 2.5-Flash Knowledge Core Engine           │
│  ┌──────────────────────────┐ ┌──────────────────────────┐  │
│  │ Grounded Evidence Compiler│ │ JSON Mode Symptom Triage │  │
│  └──────────────────────────┘ └──────────────────────────┘  │
└────────────────────────┬────────────────────────────────────┘
│
▼
┌─────────────────────────────────────────────────────────────┐
│                Interactive Browser UI Layout Tabs           │
│  ┌──────────────────────────┐ ┌──────────────────────────┐  │
│  │ Evidence Q&A Terminal    │ │ Triage Urgency Assigners │  │
│  └──────────────────────────┘ └──────────────────────────┘  │
│  ┌──────────────────────────┐                               │
│  │ Medication Hash Matrix   │                               │
│  └──────────────────────────┘                               │
└─────────────────────────────────────────────────────────────┘

```

---

## ✨ Key Features

* **Grounded Medical RAG Subsystem:** Maps text prompts against local literature abstracts using an internal FAISS `IndexFlatIP` context builder, ensuring responses include explicit evidence tier tags (A/B/C).
* **Deterministic Symptom Triaging:** Implements JSON schema validation to convert unstructured patient symptom descriptions into clear triage urgency classes (EMERGENCY/URGENT/NON-URGENT).
* **Zero-Latency Medication Guardrails:** Utilizes a precompiled tuple-hash interaction index to instantly identify risky drug combinations, complete with clinical management guidelines.
* **Plain-Language Handout Generator:** Modulates response vocabulary down to specified reading tiers, outputting clean, jargon-free health sheets.
* **Insulated Multi-Tab UI Workspace:** Built on a secure Gradio blocks framework featuring independent tabs for Q&A, triage analysis, and medication checks.

---

## 🛠️ Tech Stack

* **AI Processing Framework:** Google Gemini 2.5-Flash (`google-generativeai`)
* **Vector Document Storage:** Facebook AI Similarity Search (`faiss-cpu`)
* **Local Language Embeddings:** HuggingFace `sentence-transformers` (`all-MiniLM-L6-v2`)
* **Visual Presentation Interface:** Gradio Blocks Dashboard Workspaces (Gradio 6.0+ compatible)
* **Terminal Data Visualizers:** Rich Panels and Tables formatting libraries

---

## 📊 Jupyter Cell Sequence Blueprint

| Cell # | Type | Target Context Module | Technical Core Purpose |
| :--- | :--- | :--- | :--- |
| **Cell 1** | 📝 Markdown | **Documentation Cover** | System summary badges, features indices, and blueprint flow maps. |
| **Cell 2** | 💻 Code | **Package Downloads** | Installs AI packages, text embedding models, and interactive libraries. |
| **Cell 3** | 💻 Code | **Global Setup** | Imports libraries, sets global variables, and configures the peer-reviewed database records array. |
| **Cell 4** | 💻 Code | **RAG System Engine** | Builds the FAISS search framework and handles drug interaction hash maps. |
| **Cell 5** | 💻 Code | **Knowledge Agent Class** | Drives `MedicalKnowledgeAgent` handling triage processing loops and patient sheets. |
| **Cell 6** | 💻 Code | **Diagnostics Execution** | Validates the pipeline using an insulated try-except loop to safely bypass daily API limits. |
| **Cell 7** | 📝 Markdown | **Technology Blueprint** | Tabulates data parameters, sub-system descriptions, and key validation disclaimers. |
| **Cell 8** | 💻 Code | **Gradio App UI** | Launches the multi-tab browser testing platform dashboard directly inside your notebook session. |

---

## ⚙️ Installation & Environment Setup

### 1. Build Local Target Project Workspace
```bash
git clone [https://github.com/yourusername/Medical_Knowledge_Assistant.git](https://github.com/yourusername/Medical_Knowledge_Assistant.git)
cd Medical_Knowledge_Assistant
python -m venv venv
source venv/bin/activate # Windows Terminal: .\venv\Scripts\activate

```

### 2. Deploy Dependencies Manifest

```bash
pip install -r requirements.txt

```

### 3. Setup Gemini Access Token

Get a free API access key directly from [Google AI Studio](https://aistudio.google.com/). Paste your secret key parameter inside **Cell 3** configuration rows:

```python
os.environ["GEMINI_API_KEY"] = "AIzaSyYourSecretKeyStringHere"

```

---

## 📁 Project Directory Architecture

```text
Medical_Knowledge_Assistant/
├── notebooks/
│   └── Medical_Knowledge_Assistant.ipynb # Main interactive development notebook workspace
├── output/                               # Directory containing session export logs
├── .gitignore                            # Git file inclusion filter configurations
├── README.md                             # Comprehensive system documentation (This file)
└── requirements.txt                      # Pinned application dependencies manifest

```

---

## ⚠️ Disclaimer & Safety Guidelines

> 🚨 **IMPORTANT NOTICE:** This platform is designed strictly as an educational proof-of-concept and a data-structures training assistant model. It **does not** provide official medical advice, definitive clinical diagnoses, or managed prescription vectors, and should never replace formal evaluation by a licensed healthcare professional.

---

## 👤 Author

**Divya** — AI/ML Developer | B.Tech Electronics & Telecom

```

```