# Hospital Knowledge Hub - RAG Assistant

This repository contains a Jupyter Notebook (`Hospital_RAG_Assistant.ipynb`) demonstrating a complete Retrieval-Augmented Generation (RAG) pipeline for a hospital setting. It allows medical staff to query internal documents (clinical guidelines, SOPs, etc.) and receive accurate, cited answers powered by Large Language Models (LLMs).

## Features
- **Local PDF Extraction:** Extracts text from clinical PDFs while preserving metadata like filenames and page numbers using `PyMuPDF`.
- **Intelligent Chunking:** Splits large documents into semantic chunks (1000 characters) with overlaps to maintain context using `LangChain`.
- **Vector Search:** Converts chunks to embeddings via OpenAI and stores them locally using `ChromaDB` for high-speed semantic retrieval.
- **Hallucination Prevention:** Enforces strict prompt engineering guardrails so the LLM only answers using the provided hospital context.
- **Citations & Traceability:** Appends document names and page numbers to every generated answer for medical verification.
- **Interactive Chat Interface:** Provides a built-in terminal loop for querying the documents continuously.

## Prerequisites
- Python 3.8+
- Jupyter Notebook (`pip install notebook`)
- OpenAI API Key

## Setup & Execution

1. **Install Dependencies:**
   The notebook will automatically install all required libraries in the first code cell:
   ```bash
   pip install -q langchain langchain-openai chromadb PyMuPDF tiktoken python-dotenv pydantic
   ```

2. **Prepare Your Data:**
   - Create a folder named `data` in the same directory as the notebook.
   - Place your hospital-related PDF documents (e.g., guidelines, SOPs) inside the `data` folder.

3. **Run the Notebook:**
   - Open the notebook using Jupyter:
     ```bash
     jupyter notebook Hospital_RAG_Assistant.ipynb
     ```
   - Run the cells sequentially from top to bottom.
   - When prompted, enter your `OPENAI_API_KEY`.
   
4. **Interactive Chat:**
   - Execute the final cells to enter the interactive query loop. Type your medical or procedural questions, and type `exit` when you are finished.
