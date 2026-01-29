 RAG over VLM Blog with Groq

A simple Retrieval-Augmented Generation (RAG) example that:
- Scrapes Lilian Weng's VLM blog post
- Indexes it in Chroma with HuggingFace embeddings
- Answers questions using Groq's Llama 3.1 8B Instant via LangChain

## Setup

1. Create virtual env (conda or venv).
2. `pip install -r requirements.txt`
3. Create `.env` with `GROQ_API_KEY=your_key_here`
4. Run: `python rag_vlm.py`