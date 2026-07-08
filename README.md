<div align="center">
  <h1>⬡ RAG Assistant</h1>
  <p>
    <strong>A production-ready Retrieval-Augmented Generation system with real-time streaming, multi-source indexing, and source attribution.</strong>
  </p>
  <p>
    <a href="#-features">Features</a> •
    <a href="#-quick-start">Quick Start</a> •
    <a href="#-how-it-works">How It Works</a> •
    <a href="#-usage">Usage</a> •
    <a href="#-api-reference">API Reference</a> •
    <a href="#-troubleshooting">Troubleshooting</a>
  </p>
</div>

---

## 🚀 Features

| Feature | Description |
|---------|-------------|
| 📄 **Multi-Format Indexing** | Support for PDFs, web URLs, and raw text in a single session |
| 🔄 **Session Persistence** | Separate vector stores per session, retained across restarts |
| 💬 **Conversation Memory** | Context-aware responses using last 5 chat turns |
| 📎 **Source Attribution** | Retrieve and display source chunks that ground each answer |
| ⚡ **Real-Time Streaming** | Token-by-token response streaming for immediate feedback |
| 🎛️ **Dynamic Configuration** | Switch models and adjust temperature without restarting |
| 🔍 **MMR Retrieval** | Maximum Marginal Relevance for diverse, relevant results |
| 🌐 **REST API** | Complete FastAPI backend with 14+ endpoints |
| 📊 **Session Management** | Track active sessions with metadata and source inventory |
| 🔐 **CORS Enabled** | Cross-origin requests supported out of the box |

---

## 📋 Tech Stack

| Component | Technology |
|-----------|-----------|
| **Backend** | FastAPI + Uvicorn |
| **Frontend** | Streamlit |
| **LLM Provider** | Groq (Llama 3, Mixtral, Gemma) |
| **Vector DB** | ChromaDB |
| **Embeddings** | Sentence Transformers (all-MiniLM-L6-v2) |
| **Document Processing** | LangChain, PyPDF, BeautifulSoup4 |
| **Runtime** | Python 3.11+ |

---

## 🏗️ How It Works

```
1. USER INTERACTION
   ┌─────────────────────────────────┐
   │   Streamlit Frontend (app.py)   │
   │  ┌─────────────────────────────┐│
   │  │ • Chat Interface             ││
   │  │ • Source Upload / URL Input  ││
   │  │ • Model Selection            ││
   │  └─────────────────────────────┘│
   └────────────┬────────────────────┘
                │ HTTP
                ▼
2. API PROCESSING
   ┌─────────────────────────────────┐
   │   FastAPI Backend (main.py)     │
   │  ┌─────────────────────────────┐│
   │  │ POST /ingest/pdf, /link     ││
   │  │ POST /query, /query/stream  ││
   │  │ GET  /session, /health      ││
   │  └─────────────────────────────┘│
   └────┬──────────────────────────┬──┘
        │ Load & Process           │ Retrieve
        ▼                          ▼
3. DATA LAYER
   ┌──────────────────────────────────────┐
   │  RAG Pipeline (rag/)                 │
   │  ┌──────────────────────────────────┐│
   │  │ loader.py       → Extract text  ││
   │  │ splitter.py     → Chunk text    ││
   │  │ embeddings.py   → Generate vectors ││
   │  │ vectorstore.py  → ChromaDB ops  ││
   │  │ rag_chain.py    → LLM inference ││
   │  └──────────────────────────────────┘│
   │           ↕              ↕            │
   │    ┌─────────────┐  ┌─────────────┐ │
   │    │  ChromaDB   │  │  Groq LLM   │ │
   │    │  (Vectors)  │  │ (Generator) │ │
   │    └─────────────┘  └─────────────┘ │
   └──────────────────────────────────────┘
        ▲
        │ Stream response
        ▼
   ┌─────────────────────────────────┐
   │   Browser                       │
   │   • Real-time token display     │
   │   • Source citations            │
   │   • Chat history                │
   └─────────────────────────────────┘
```

## ⚡ Quick Start

### Prerequisites

- **Python 3.11+**
- **Groq API key** (free at [console.groq.com/keys](https://console.groq.com/keys))
- **Git** (to clone the repo)

### 1️⃣ Setup

```bash
# Clone repository
git clone <repository-url>
cd rag

# Create virtual environment (optional but recommended)
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### 2️⃣ Configure Environment

```bash
# Create .env file
echo "GROQ_API_KEY=gsk_your_key_here" > .env
echo "LLM_MODEL=llama3-8b-8192" >> .env
echo "EMBEDDING_MODEL=all-MiniLM-L6-v2" >> .env
echo "API_BASE_URL=http://localhost:8000" >> .env
```

Or manually create `.env`:
```env
GROQ_API_KEY=gsk_your_key_here
LLM_MODEL=llama3-8b-8192
EMBEDDING_MODEL=all-MiniLM-L6-v2
API_BASE_URL=http://localhost:8000
API_HOST=0.0.0.0
API_PORT=8000
```

### 3️⃣ Run the Application

**Option A: Local Development (2 terminals)**

Terminal 1 — Backend API:
```bash
python -m uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Terminal 2 — Streamlit Frontend:
```bash
streamlit run app.py --server.port 8501
```

Then open **http://localhost:8501** in your browser.

## 📖 Usage

### Web Interface Workflow

1. **Index Content** (Choose one):
   - **PDF:** Click upload and select a PDF file
   - **URL:** Paste a website link (automatically scrapes text)
   - **Text:** Paste raw text directly
   
2. **View Indexed Sources**
   - Shows all indexed documents with ingestion timestamp
   - Track multiple sources per session

3. **Ask Questions**
   - Type your question in the chat input
   - Get streaming responses with real-time token display
   - Responses include source citations

4. **Configure Settings** (Sidebar)
   - **Model:** Switch between Llama 3, Mixtral, Gemma
   - **Temperature:** Adjust creativity (0.0 = deterministic, 1.0 = creative)
   - **Session ID:** Identify your session
   - **Top K:** Number of context chunks to retrieve (default: 6)

5. **Export & Share**
   - Download your conversation as Markdown
   - Share session ID to collaborate

### Example Session

```
1. Upload "research_paper.pdf"
   ↓ Indexed: 15 pages, 45 chunks
2. Ask: "What are the main findings?"
   ↓ Streams response using relevant excerpts
3. Follow-up: "How does this compare to related work?"
   ↓ Uses conversation history for context
4. View source chunks
   ↓ Expand to see exact quotes that grounded the answer
```

### API Usage

All functionality is available via REST endpoints (see below).

## 🔌 API Reference

### Core Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | API info & version |
| `GET` | `/health` | Health check with active session count |
| `GET` | `/models` | Available LLM models |

### Ingestion Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/ingest/pdf` | Upload PDF file |
| `POST` | `/ingest/link` | Index URL content |
| `POST` | `/ingest/text` | Index raw text |

### Query Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/query` | Query (full response) |
| `POST` | `/query/stream` | Query (token-by-token streaming) |

### Session Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/session/{id}/sources` | List sources in session |
| `GET` | `/session/{id}/history` | Get chat history |
| `POST` | `/session/{id}/config` | Update model/temperature |
| `DELETE` | `/session/{id}` | Clear session |
| `GET` | `/session/{id}/export` | Export as Markdown |

### API Examples

**1. Index a PDF**
```bash
curl -X POST http://localhost:8000/ingest/pdf \
  -F "file=@document.pdf" \
  -F "session_id=my_session"
```

**2. Index a URL**
```bash
curl -X POST http://localhost:8000/ingest/link \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/article",
    "session_id": "my_session"
  }'
```

**3. Ask a Question**
```bash
curl -X POST http://localhost:8000/query \
  -H "Content-Type: application/json" \
  -d '{
    "question": "What is the main topic?",
    "session_id": "my_session"
  }'
```

**4. Stream Response**
```bash
curl -X POST http://localhost:8000/query/stream \
  -H "Content-Type: application/json" \
  -d '{
    "question": "Summarize the content",
    "session_id": "my_session"
  }' \
  --no-buffer
```

**5. Update Session Config**
```bash
curl -X POST http://localhost:8000/session/my_session/config \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3-70b-8192",
    "temperature": 0.5
  }'
```

**6. Export Chat History**
```bash
curl -X GET http://localhost:8000/session/my_session/export \
  -o conversation.md
```

### Response Format

**Query Response:**
```json
{
  "answer": "The main findings indicate...",
  "session_id": "my_session",
  "sources": [
    {
      "content": "Key excerpt from document...",
      "source_name": "document.pdf",
      "page": 5
    }
  ]
}
```

**Stream Response (NDJSON):**
```json
{"token":"The","index":0}
{"token":" main","index":1}
{"token":" topic","index":2}
...
```


## 📁 Project Structure

```
rag/
├── rag/                      # Core RAG pipeline
│   ├── embeddings.py        # Sentence-Transformer wrapper (cached)
│   ├── loader.py            # PDF, URL, text extraction
│   ├── rag_chain.py         # LLM inference & streaming
│   ├── splitter.py          # Recursive text chunking
│   └── vectorstore.py       # ChromaDB operations
│
├── vectorstore/             # Persistent vector databases
│   └── {session_id}/        # Per-session Chroma instance
│
├── main.py                  # FastAPI backend (14 endpoints)
├── app.py                   # Streamlit frontend
├── requirements.txt         # Python dependencies
├── .env.example             # Environment template
├── .gitignore               # Git rules
└── README.md                # This file
```

---

## 🔧 Configuration Guide

### Environment Variables

```env
# Groq API (Required)
GROQ_API_KEY=gsk_xxxxxxxxxxxxx

# Model & Inference
LLM_MODEL=llama3-8b-8192           # or: llama3-70b-8192, mixtral-8x7b-32768, gemma2-9b-it
EMBEDDING_MODEL=all-MiniLM-L6-v2

# API Configuration
API_BASE_URL=http://localhost:8000
API_HOST=0.0.0.0
API_PORT=8000

# Frontend
STREAMLIT_SERVER_PORT=8501
```

### Available Models

| Model | Context | Speed | Best For |
|-------|---------|-------|----------|
| `llama3-8b-8192` | 8K | ⚡ Fast | General Q&A (default) |
| `llama3-70b-8192` | 8K | 🐢 Slow | Complex reasoning |
| `mixtral-8x7b-32768` | 32K | ⚡ Fast | Long documents |
| `gemma2-9b-it` | 8K | ⚡ Fast | Instruction tasks |

### Temperature

- **0.0–0.2:** Deterministic, factual (recommended for Q&A)
- **0.3–0.7:** Balanced
- **0.8–1.0:** Creative, varied

---

## 🐛 Troubleshooting

### Error: `GROQ_API_KEY not found`
**Solution:** Ensure `.env` exists in project root with valid key
```bash
echo "GROQ_API_KEY=gsk_..." > .env
```

### Error: `Connection refused` (frontend ↔ backend)
**Solution:** 
- Verify backend running on port 8000: `http://localhost:8000/health`
- Check `API_BASE_URL` in `.env`
- On Docker, use `http://api:8000` (service name)

### Error: `Module not found` (sentence-transformers, torch)
**Solution:**
```bash
pip install --upgrade -r requirements.txt
python -m pip cache purge
```

### Error: `ChromaDB corrupted or outdated`
**Solution:** Rebuild vector stores
```bash
rm -rf vectorstore/
python -m uvicorn main:app --port 8000
```

### Frontend: Streamlit slow or refreshing excessively
**Solution:**
- Use faster model: `llama3-8b-8192`
- Add caching: `@st.cache_resource`
- Reduce `top_k` (default: 6)

### Error: First run takes very long
**Solution:** Model downloads on first use (~80MB). Pre-download:
```bash
python -c "from sentence_transformers import SentenceTransformer; SentenceTransformer('all-MiniLM-L6-v2')"
```

### Error: `Port 8000/8501 already in use`
**Solution:**
```bash
# Find process using port
lsof -i :8000          # macOS/Linux
netstat -ano | findstr :8000   # Windows

# Run on different ports
python -m uvicorn main:app --port 9000
streamlit run app.py --server.port 9501
```

---

## 💡 Advanced Features

### Session Management
- Each session maintains independent vector store, chat history, and configuration
- Sessions persist via `vectorstore/{session_id}/` directory
- Clear with: `DELETE /session/{id}`

### Streaming Responses
- Real-time token generation (NDJSON format)
- Useful for UI/UX feedback while generating
- Endpoint: `POST /query/stream`

### Maximum Marginal Relevance (MMR)
- Balances relevance + diversity in retrieved chunks
- Avoids repetitive source citations
- Automatic in all retrievals

### Context Window Management
- Conversation limited to last 5 turns (10 messages)
- Prevents token overflow on longer documents
- Configurable in `rag/rag_chain.py`

### Multi-Source Indexing
- Index PDFs, URLs, and text in same session
- Sources tracked with metadata and timestamps
- Retrieve from all sources together

---

## 🧠 Under the Hood

### Document Processing Pipeline
```
Input (PDF/URL/Text)
    ↓
    ├─ load_data()         # Extract raw text
    │  ├─ PDFReader.extract_text()
    │  ├─ BeautifulSoup.get_text()
    │  └─ String as-is
    ↓
    ├─ get_splitter()       # Chunk text
    │  └─ Recursive splitting (1024 chars, 200 overlap)
    ↓
    ├─ STEmbeddingWrapper   # Generate embeddings
    │  └─ all-MiniLM-L6-v2 (384 dims)
    ↓
    └─ add_texts_to_chroma()    # Store vectors + metadata
       └─ ChromaDB collection
```

### Query Pipeline
```
Question (User)
    ↓
    ├─ Vector similarity search via ChromaDB (MMR)
    │  └─ Retrieve top_k chunks with relevance score
    ↓
    ├─ Format context
    │  └─ [Source 1]: ..., [Source 2]: ...
    ↓
    ├─ Build prompt with:
    │  ├─ System prompt
    │  ├─ Context chunks
    │  ├─ Chat history (last 5 turns)
    │  └─ Current question
    ↓
    ├─ Send to Groq API
    │  └─ ChatGroq.invoke() or .stream()
    ↓
    ├─ Extract source chunks
    │  └─ Store metadata + content
    ↓
    └─ Return answer + sources
```

---

## 🤝 Contributing

Contributions welcome! Process:

1. Fork repo
2. Create feature branch: `git checkout -b feature/your-feature`
3. Test locally
4. Commit: `git commit -m "Add feature: description"`
5. Push: `git push origin feature/your-feature`
6. Open Pull Request

---

## 📄 License

MIT License — free for personal & commercial use. See [LICENSE](LICENSE).

---

<div align="center">
  <p>
    <strong>Built with ❤️ using LangChain, Groq, and Streamlit</strong>
  </p>
  <p>
    Questions? <a href="https://github.com/issues">Open an issue</a> •
    <a href="https://groq.com">Groq Docs</a> •
    <a href="https://docs.streamlit.io">Streamlit Docs</a>
  </p>
</div>
