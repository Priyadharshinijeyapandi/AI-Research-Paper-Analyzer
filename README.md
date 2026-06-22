# AI Research Paper Analyzer

## Overview
AI-powered application that analyzes research papers and extracts key insights and research gaps using Retrieval-Augmented Generation (RAG).

## Features
- PDF Upload
- Research Gap Detection
- Key Insight Extraction
- Semantic Search using FAISS
- Gemini API Integration

## Tech Stack
- Python
- FastAPI
- LangChain
- Gemini API
- FAISS
- Gradio

## Architecture
PDF → Text Chunking → Embeddings → FAISS Vector Store → Retrieval → Gemini → Response
