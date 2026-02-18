📄 PDF-to-RAG Pipeline (Multimodal)

This project implements a complete PDF-to-RAG (Retrieval-Augmented Generation) pipeline using Unstructured + LangChain + Ollama + ChromaDB.

The system supports text-based PDFs, scanned PDFs, tables, and images, converting them into a searchable, multimodal RAG system.

🏗 Architecture Overview

PDF
↓
Unstructured Parsing
↓
Smart Chunking
↓
Multimodal Enhancement (Ollama)
↓
Embeddings
↓
Chroma Vector DB
↓
Retrieval
↓
Grounded Answer Generation

⚙️ Step 1 — System Dependencies

To handle all types of PDFs (text-based & scanned), we configured:

🔹 libmagic

Dynamically detects file types.

🔹 Poppler

Extracts:

Text

Tables

Images

Metadata

Required for advanced PDF parsing.

🔹 Tesseract OCR

Extracts text from scanned/image-based PDFs.

Ensures full OCR capability.

These dependencies ensure robust document ingestion regardless of PDF format.

📑 Step 2 — Document Parsing (Unstructured)

We used:

partition_pdf(strategy="hi_res")

Features:

Extract structured document elements

Preserve tables as HTML

Extract images as base64

Maintain layout-aware parsing

This allows structured representation instead of plain text extraction.

🧠 Step 3 — Smart Chunking

We used:

chunk_by_title

Why?

Creates logical chunks based on document headings

Maintains semantic hierarchy

Avoids breaking important sections

Improves retrieval quality

Instead of arbitrary splitting, chunks follow document structure.

🤖 Step 4 — Multimodal AI Enhancement (Ollama)

For chunks containing:

Tables

Images

We used the Ollama model to generate enriched, searchable summaries.

Enhancement includes:

Extracting key insights from tables

Interpreting structured data

Analyzing image content

Generating semantic summaries

Each processed chunk is stored as a LangChain Document containing:

📦 Stored Data

Enhanced AI summary (main content)

Raw extracted text (metadata)

HTML tables (metadata)

Base64 images (metadata)

This improves retrieval accuracy while preserving original content.

🗄 Step 5 — Vector Storage
Embeddings

Generated using OpenAI Embeddings

Vector Database

Stored in ChromaDB using:

Cosine similarity search

Persistent storage

Each chunk is embedded and indexed for efficient semantic retrieval.

🔎 Step 6 — Retrieval + Grounded Answer Generation

For every user query:

Embed the query

Retrieve top-k relevant chunks from Chroma

Inject:

Raw text

Tables

Images

Pass full multimodal context to Ollama

Generate a grounded, context-aware final answer

The model answers strictly based on retrieved document content.

🚀 Key Features

✅ Supports scanned + text PDFs
✅ Table-aware retrieval
✅ Image-aware retrieval
✅ Multimodal summarization
✅ Structured chunking
✅ High-quality semantic search
✅ Grounded answer generation

🛠 Tech Stack

Unstructured

LangChain

Ollama

ChromaDB

Tesseract OCR

Poppler

Python

🎯 Result

A production-ready, multimodal PDF-to-RAG system capable of:

Deep document understanding

Structured data interpretation

Image-aware reasoning

High-accuracy semantic retrieval

Grounded LLM responses
