# AI Enterprise Knowledge Manager

A multi-agent RAG platform that lets employees ask natural-language questions about internal company documents (SOPs, policies, meeting notes) and get grounded, source-based answers with actionable recommendations — with a human approval checkpoint before any answer is finalised.

Built for the **Summer School '26 (AI / LLMs / GenAI / Agents)** capstone at IIT Jammu, via Techible.

## Problem

Employees waste time searching lengthy internal PDFs for answers that already exist, and informal answers from colleagues are often incomplete or outdated. This project builds a small multi-agent pipeline that retrieves the right document context and answers strictly from it, rather than hallucinating.

## Architecture

![Architecture Diagram](architecture_diagram.png)

Five specialised agents, coordinated by an Orchestrator:

| Agent | Responsibility |
|---|---|
| **Document Reader Agent** | Retrieves relevant chunks from the vector store via semantic search |
| **Knowledge Search Agent** | Consolidates retrieved chunks into a single context block |
| **Policy Expert Agent** | Generates the grounded answer via LLM, strictly from the given context |
| **Recommendation Agent** | Produces three actionable recommendations from the answer |
| **Knowledge Curator Agent** | Formats the final structured report |
| **Orchestrator Agent** | Sequences all handoffs, maintains session memory, and enforces a human-approval gate before finalising |

## RAG Tool Layer

1. **PDF Reader** — PyMuPDF (`fitz`) text extraction
2. **Text Chunker** — overlapping ~1000-character windows
3. **Embedding Model** — `sentence-transformers/all-MiniLM-L6-v2`
4. **Vector Store** — ChromaDB, in-memory collection
5. **Generation** — Google Gemini (`gemini-3.5-flash`) for answer + recommendation synthesis

## Key Features

- **Agent handoffs** — sequential pipeline, each agent's output feeds the next
- **Memory** — session-level `chat_history` logging every question/answer turn
- **Human approval** — the Orchestrator pauses for explicit approve/reject before generating the final report; rejecting halts the pipeline
- **Structured output** — the Curator agent enforces a consistent ANSWER / RECOMMENDATIONS report format

## Getting Started

This project runs as a Google Colab notebook — no local setup required.

1. Open `AI_Enterprise_Knowledge_Manager.ipynb` in Google Colab
2. Add your Gemini API key as a Colab secret named `GEMINI_API_KEY` (Colab → Secrets)
3. Run all cells top to bottom
4. When prompted, upload a PDF (an SOP, policy doc, or any reference document)
5. Ask a question when prompted at the bottom cell, and approve/reject the generated answer when asked

### Dependencies

```
google-genai
pymupdf
chromadb
sentence-transformers
faiss-cpu
streamlit
```

## Project Structure

```
.
├── AI_Enterprise_Knowledge_Manager.ipynb   # Full source code
├── architecture_diagram.png                # Agent architecture diagram
├── AI_Enterprise_Knowledge_Manager_Documentation.docx  # Full project write-up
├── Demo_Video_Script.docx                  # Demo video script
├── AI_Enterprise_Knowledge_Manager.pptx    # Presentation deck
└── README.md
```

## Known Limitations & Next Steps

- Built on Google Gemini rather than the OpenAI Agents SDK — a natural next step is porting the same five-agent design onto `Agent` / `Runner` / `handoff` primitives for native tool-calling and structured outputs.
- Memory is session-only (not persisted across runs).
- Single-document only; no multi-document filtering yet.
- No reflection/self-review step on generated answers yet.
- A Streamlit front-end (dependency already included) would make this a demoable web app instead of a notebook.

## Author

**Shweta** — Electronics and Computer Engineering, Thapar Institute of Engineering and Technology (TIET), Patiala
Summer School '26 — IIT Jammu (via Techible)
