# 🧾 Financial Report RAG Pipeline

A lightweight **Retrieval-Augmented Generation (RAG)** pipeline for querying financial PDF documents using state-of-the-art NLP models.

It parses, chunks, embeds, indexes, and retrieves relevant information from reports — then answers user queries via a FastAPI API.

## 🧠 Architecture

![Architecture Diagram](Documents/RAG/docs/architecture.png)



1. **PDF Parsing** → Extract raw text from financial reports.
2. **Chunking & Embedding** → Break text into chunks and convert into vector embeddings.
3. **Vector Retrieval** → Index and search using FAISS.
4. **Answer Generation** → LLM generates answers using relevant chunks.
5. **API Layer** → FastAPI provides endpoints for setup and querying.![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-%2300C7B7.svg?logo=fastapi&logoColor=white)
![HuggingFace](https://img.shields.io/badge/🤗%20Transformers-HuggingFace-yellow)
![LangChain](https://img.shields.io/badge/LangChain-Vector%20Search-orange)
![License](https://img.shields.io/badge/License-MIT-green)
### 🧠 Tech Stack

- 💻 Python, FastAPI, LangChain, HuggingFace Transformers
- 📄 PyMuPDF (PDF Parsing), FAISS (Vector DB)
- 🧠 LLMs (BERT, DistilBERT, GPT-based), SentenceTransformers
- ☁️ [Optional] Azure or Streamlit (for deployment)
- 📦 Git, Docker, Jupyter, VS Code


## ⚙️ Setup

### 1. Clone & Install Dependencies

```bash
git clone git@github.com:youssef-na03/RAG.git
cd RAG
pip install -r requirements.txt
