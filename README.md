 <div align="center">

# PDF / RAG
### DOCUMENT INTELLIGENCE SYSTEM

**Turning documents into searchable knowledge.**

A lightweight Retrieval-Augmented Generation prototype that extracts, embeds, indexes, and retrieves relevant information from PDF documents.

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-6B4EFF?style=for-the-badge)
![Sentence Transformers](https://img.shields.io/badge/Sentence_Transformers-222222?style=for-the-badge)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=for-the-badge&logo=gradio&logoColor=white)

<br/>

**PROJECT STATUS · PROTOTYPE IN DEVELOPMENT**

</div>

---

## 01 / THE IDEA

What if you could ask a document a question instead of searching through pages manually?

This project explores that idea through a simple RAG pipeline. PDF content is transformed into searchable vector representations, allowing the system to retrieve relevant passages based on natural-language questions.

## 02 / HOW IT WORKS

<div align="center">

| STAGE | PROCESS | TECHNOLOGY |
|:---:|---|---|
| 01 | Document ingestion | PyPDF |
| 02 | Text extraction & chunking | Python |
| 03 | Embedding generation | Sentence Transformers |
| 04 | Vector indexing | ChromaDB |
| 05 | Semantic retrieval | ChromaDB |
| 06 | User interaction | Gradio |

</div>

```mermaid
flowchart TD
    A["PDF DOCUMENT"] --> B["TEXT EXTRACTION"]
    B --> C["CHUNKING"]
    C --> D["EMBEDDING MODEL"]
    D --> E[("CHROMADB VECTOR STORE")]
    F["USER QUESTION"] --> G["SEMANTIC SEARCH"]
    E --> G
    G --> H["RETRIEVED PASSAGES"]
    H --> I["DISPLAY RESULTS"]
    I -.-> J["LLM ANSWER GENERATION · NEXT PHASE"]
```

## 03 / THE TECHNOLOGY

| COMPONENT | ROLE |
|---|---|
| Python | Core implementation |
| PyPDF | Extracts PDF content |
| all-MiniLM-L6-v2 | Generates semantic embeddings |
| ChromaDB | Stores and retrieves vector embeddings |
| Gradio | Provides the chatbot interface |
| Google Colab | Development environment |

## 04 / CURRENT CAPABILITIES

<div align="center">

| CAPABILITY | STATUS |
|:---|:---:|
| PDF text extraction | `COMPLETE` |
| Text chunking with overlap | `COMPLETE` |
| Embedding generation | `COMPLETE` |
| ChromaDB indexing | `COMPLETE` |
| Semantic document retrieval | `COMPLETE` |
| Gradio chatbot interface | `COMPLETE` |
| LLM-powered responses | `IN PROGRESS` |

</div>

## 05 / THE NEXT PHASE

The current prototype retrieves relevant passages and displays their source page numbers. The next stage is to connect a language model to those retrieved passages.

**The goal:**

- Generate contextual answers from retrieved information.
- Include source references in generated responses.
- Support multiple PDF documents.
- Introduce persistent vector storage.
- Improve conversational memory and follow-up questions.

## 06 / RUN THE PROJECT

### Requirements

```bash
pip install pypdf chromadb sentence-transformers gradio
```

### Getting started

1. Open the Jupyter notebook in Google Colab.
2. Upload a PDF document.
3. Run the document processing and indexing cells.
4. Launch the Gradio interface.
5. Ask questions about the uploaded document.

## 07 / PROJECT STRUCTURE

```text
pdf-rag-chatbot/
│
├── rag_chatbot.ipynb
├── requirements.txt
└── README.md
```

## 08 / PROJECT NOTES

This is an experimental learning project focused on understanding the foundations of Retrieval-Augmented Generation, semantic search, vector databases, and document-based AI applications.

The current implementation is a retrieval prototype. Full LLM-based answer generation is a planned extension.

---

<div align="center">

### FROM DOCUMENTS TO KNOWLEDGE.

*Built with Python · Exploring RAG, one document at a time.*

</div>
