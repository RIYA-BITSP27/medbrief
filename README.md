# MedBrief AI  
### Clinical Report Intelligence

MedBrief AI is a prototype clinical decision support system that helps clinicians find and understand information spread across medical reports. It uses OCR and Retrieval-Augmented Generation (RAG) to turn uploaded PDFs into searchable context, generate summaries, and answer questions grounded in report content.

> **Reported results:** Processed 10,000+ reports at an average of 7.2 seconds per report. Report review time decreased from 50 minutes to 4 minutes.

## Why MedBrief AI

Patient information can be scattered across lab results, prescriptions, and diagnostic reports. Reviewing these documents manually takes time and makes it harder to spot abnormal values or connect findings across pages.

MedBrief AI brings report information into one searchable workflow, so users can request a summary or ask a question and see an answer based on retrieved report content.

## What it does

- Uploads medical PDF reports, including text-based and scanned documents
- Extracts text with PyMuPDF and uses Tesseract OCR for scanned PDFs
- Cleans and chunks extracted text while preserving page-level metadata
- Creates embeddings with `all-MiniLM-L6-v2` and stores them in FAISS
- Retrieves relevant passages using semantic search and additional ranking signals
- Stitches relevant context across report pages
- Generates structured summaries and answers questions about uploaded reports
- Displays the workflow in a Next.js dashboard with processing status and source visibility

## How the RAG workflow works

### 1. Index the report

```text
PDF upload
   ↓
Text extraction or OCR
   ↓
Text cleaning and chunking
   ↓
Page metadata and embeddings
   ↓
FAISS vector index
```

### 2. Retrieve and generate

```text
Summary request or clinical question
   ↓
Hybrid retrieval
   ↓
Relevant context assembled from report pages
   ↓
LLM generation
   ↓
Answer or structured report summary
```

## Retrieval approach

The system combines multiple signals to find useful report context:

1. Semantic similarity
2. Keyword matching
3. Structured-data boosting
4. Section weighting
5. Numeric-density scoring

The retrieved passages are assembled with their page metadata and sent to the language model as context for generation.

## Example questions

- What abnormalities are present?
- Which values are outside the normal range?
- Are AST and ALT elevated?
- Is the bilirubin level abnormal?
- Are total cholesterol levels normal?
- Summarize this report.

## Technology

| Area | Tools |
|---|---|
| Backend | Python, FastAPI |
| Frontend | Next.js, TypeScript, Tailwind CSS |
| PDF processing | PyMuPDF |
| OCR | Tesseract OCR, EasyOCR |
| Embeddings | Sentence Transformers, `all-MiniLM-L6-v2` |
| Vector search | FAISS |
| LLM integration | Groq API |

## Evaluation

The prototype includes evaluation measures for:

- **Grounding score:** whether generated responses are supported by retrieved report context
- **Diversity score:** how many different report pages contribute to retrieval

## Getting started

### Requirements

- Python and pip
- Node.js and npm
- Tesseract OCR installed on your system
- A Groq API key

### 1. Clone the repository

```bash
git clone https://github.com/your-username/MedBrief-AI.git
cd MedBrief-AI
```

### 2. Set up the backend

```bash
cd backend
```

Create and activate a virtual environment.

**macOS/Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

Install the backend dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file inside `backend`:

```env
GROQ_API_KEY=your_api_key_here
```

If Tesseract is not available on your system path, configure its installation path in the backend settings.

Start the API:

```bash
uvicorn app:app --reload
```

The backend runs at:

```text
http://localhost:8000
```

### 3. Set up the frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

The dashboard runs at:

```text
http://localhost:3000
```

## Current limitations

- Primarily designed around laboratory reports
- Limited support for multimodal healthcare data
- No EHR or hospital system integration
- Limited longitudinal patient tracking
- Medical ontology integration is not yet implemented
- Generated outputs need further clinical personalization and validation

## Future development

- EHR integration
- SNOMED CT, ICD, or UMLS medical ontology support
- Multi-visit patient timeline analysis
- Prescription and radiology report analysis
- Pharmacy and laboratory workflow support
- Patient-facing dashboard
- Fine-tuned clinical language models
- Stronger hallucination mitigation
- Evaluation and validation in clinical workflows

## Project status

**Working prototype.** The core report ingestion, retrieval, summarization, question-answering, and dashboard features are implemented. Clinical workflow integrations and further validation remain in development.

MedBrief AI is a prototype and is not a substitute for professional clinical judgment.
