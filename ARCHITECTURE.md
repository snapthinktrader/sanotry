# GenAI Stack - Architecture & Design Document

## Table of Contents
1. [High-Level Architecture](#high-level-architecture)
2. [System Components](#system-components)
3. [Data Flow](#data-flow)
4. [Technology Stack](#technology-stack)
5. [API Design](#api-design)
6. [Knowledge Base System](#knowledge-base-system)
7. [Deployment Architecture](#deployment-architecture)
8. [Design Patterns & Decisions](#design-patterns--decisions)

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      User Browser                               │
│           https://genai-khaki.vercel.app                        │
└────────────────────────┬────────────────────────────────────────┘
                         │ HTTP/HTTPS
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                  Frontend Application                            │
│                   React + ReactFlow                             │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Components:                                              │   │
│  │ • Drag-drop workflow builder                            │   │
│  │ • Node configuration panel                              │   │
│  │ • SSE streaming chat interface                          │   │
│  │ • Real-time response rendering                          │   │
│  └──────────────────────────────────────────────────────────┘   │
│                   Vercel Deployment                             │
└────────────────────────┬────────────────────────────────────────┘
                         │ HTTPS
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                  Backend API Server                              │
│               FastAPI + Groq LLM Integration                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Core Services:                                           │   │
│  │ • Workflow Engine (DAG execution)                        │   │
│  │ • Document Ingestion & Processing                        │   │
│  │ • Knowledge Base Management                              │   │
│  │ • LLM Integration (Groq)                                 │   │
│  └──────────────────────────────────────────────────────────┘   │
│             Vercel Serverless Functions                         │
└────────────────────────┬────────────────────────────────────────┘
                         │
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
    ┌─────────┐   ┌──────────────┐  ┌──────────┐
    │  Groq   │   │ Mock ChromaDB │  │PostgreSQL│
    │LLM API  │   │   (in-memory) │  │(optional)│
    └─────────┘   └──────────────┘  └──────────┘
    External      Document Storage  Database
    Service       (for Vercel)       (for future)
```

---

## System Components

### 1. Frontend Layer (React + ReactFlow)

**Location:** `/frontend/src/App.js`

**Responsibilities:**
- Visual workflow builder interface
- Node creation and configuration
- Real-time SSE streaming response rendering
- Document upload for knowledge base
- Chat history management

**Key Features:**
- Drag-and-drop node placement
- Dynamic node configuration panel
- Multiple node types (Input, LLM Engine, Knowledge Base, Output)
- Workflow validation before execution
- Streaming response buffer management

**Technologies:**
- React 18+
- ReactFlow (visual DAG builder)
- Lucide React (icons)
- Fetch API (SSE streaming)

---

### 2. Backend API Layer (FastAPI)

**Location:** `/backend/api/index.py`

**Responsibilities:**
- HTTP request handling
- Workflow validation and execution
- Document processing and ingestion
- Streaming response delivery
- CORS policy management

**Key Endpoints:**

| Endpoint | Method | Purpose | Response |
|----------|--------|---------|----------|
| `/` | GET | Health check | `{"message": "GenAI Stack API is running"}` |
| `/workflows/validate` | POST | Validate workflow DAG | `{"valid": bool, "plan": [node_ids]}` |
| `/run_workflow` | POST | Execute workflow with SSE | Streaming text events |
| `/documents/upload` | POST | Upload and ingest documents | `{"vector_collection_id": str, ...}` |

**Request/Response Schema:**

```python
# WorkflowRequest
{
  "nodes": [
    {
      "id": "node_123",
      "type": "inputNode|llmNode|knowledgeNode|outputNode",
      "data": {
        "label": "User Query",
        "config": {
          "model": "llama-3.3-70b-versatile",
          "system_prompt": "You are...",
          "vector_collection_id": "file_456"
        }
      },
      "position": {"x": 100, "y": 200}
    }
  ],
  "edges": [
    {
      "id": "edge_1",
      "source": "node_123",
      "target": "node_456"
    }
  ],
  "user_query": "What is in the knowledge base?"
}

# SSE Response Format
data: "This is a response chunk\n"

data: "continued response\n"

final: "Complete response text"
```

---

### 3. Workflow Engine

**Location:** `/backend/workflow_engine.py`

**Responsibilities:**
- DAG (Directed Acyclic Graph) parsing and validation
- Sequential node execution
- Data flow management between nodes
- Streaming response generation

**Execution Flow:**

```
User Query (INPUT)
    ↓
[Optional] Knowledge Base Query
    ↓
    ├─→ Query ChromaDB collection
    ├─→ Retrieve context documents
    └─→ Inject into LLM prompt
    ↓
LLM Processing (with context if available)
    ↓
SSE Stream Output
    ↓
Final Response (OUTPUT)
```

**Key Methods:**

- `stream_execution()` - Generator that yields status and data chunks
- `_execute_input_node()` - Extracts user query
- `_execute_knowledge_base_node()` - Queries vector database
- `_execute_llm_node()` - Calls Groq API with context
- `_execute_output_node()` - Formats final response

**Data Flow Between Nodes:**

```python
results = {
    'input_node_id': 'User query text',
    'knowledge_node_id': 'Retrieved context...',
    'llm_node_id': 'LLM response...',
    'output_node_id': 'Final output...'
}
```

---

### 4. Knowledge Base System

**Location:** `/backend/services.py`

**Components:**

#### 4.1 MockEmbeddingModel
- Generates fixed 384-dimensional embeddings
- Returns list of lists: `[[0.0]*384 for _ in texts]`
- Handles single strings and text lists

#### 4.2 MockChromaClient
- In-memory vector database (Vercel compatible)
- Collections stored as dictionary
- Methods:
  - `get_or_create_collection(name)` - Create/retrieve collection
  - `get_collection(name)` - Retrieve existing collection

#### 4.3 MockCollection
- Stores documents with embeddings and metadata
- Structure:
  ```python
  {
    'doc_id': {
      'embedding': [0.0]*384,
      'content': 'document text',
      'metadata': {'filename': '...'}
    }
  }
  ```

#### 4.4 Document Ingestion Pipeline

```
File Upload (PDF/TXT)
    ↓
Extract Text Content
├─ PDF: pdfplumber extraction
└─ TXT: UTF-8 decode
    ↓
Generate Embeddings
(MockEmbeddingModel → 384-dim vectors)
    ↓
Create ChromaDB Collection
(Name: col_{file_id})
    ↓
Store in Mock ChromaDB
(In-memory dictionary)
    ↓
Return Collection ID to Frontend
```

#### 4.5 Query Pipeline

```
User Query
    ↓
Generate Query Embedding
(MockEmbeddingModel)
    ↓
Query ChromaDB Collection
(col_{collection_id})
    ↓
Retrieve Documents
(Top-k results)
    ↓
Format as Context String
    ↓
Inject into LLM System Prompt
```

**Function:** `query_knowledge_base(collection_name, query_text, top_k=5)`

```python
# Returns context like:
"""
Retrieved Documents:
1. [From resume.pdf] The name of the person is Ajay Tiwari
2. [From resume.pdf] Experience: 5 years in software engineering
...
"""
```

---

### 5. LLM Integration

**Provider:** Groq API (Cost-optimized alternative to OpenAI)

**Configuration:**
- Environment Variable: `GROQ_API_KEY`
- Default Model: `llama-3.3-70b-versatile`
- Supported Models:
  - `llama-3.3-70b-versatile` (recommended)
  - `llama-3.1-8b-instant`
  - `mixtral-8x7b-32768`
  - `gemma2-9b-it`

**Prompt Structure:**

```
System Prompt: [User-configured system prompt]

Context: [Knowledge base retrieval results]

User Query: [The actual user question]
```

**Streaming Response:**
- Groq provides streaming responses via API
- Backend collects chunks and yields via SSE
- Frontend accumulates chunks in buffer for display

---

## Data Flow

### 1. Document Upload Flow

```
Frontend (File Selected)
    ↓
FormData with file
    ↓
POST /documents/upload
    ↓
Backend: Read file in-memory
    ↓
Extract text (PDF/TXT)
    ↓
Generate embeddings
    ↓
Create ChromaDB collection
    ↓
Return {vector_collection_id: "file_123"}
    ↓
Frontend: Store documentId on Knowledge Base node
```

### 2. Workflow Execution Flow

```
Frontend (User Query + Workflow)
    ↓
POST /run_workflow (JSON payload)
    ↓
Backend: Parse workflow JSON
    ↓
Build execution graph (networkx DAG)
    ↓
Execute nodes in order:
    ├─ INPUT: Extract query
    ├─ KNOWLEDGE_BASE: Query and get context
    ├─ LLM: Call Groq with context
    └─ OUTPUT: Format response
    ↓
Stream via SSE:
    - status: "Executing LLM..."
    - data: "Response chunk..."
    - final: "Complete response"
    ↓
Frontend: Parse SSE, buffer incomplete chunks
    ↓
Display in real-time chat interface
```

### 3. SSE Streaming Protocol

**Frontend Reception:**
```javascript
// Buffer-based chunking to handle multi-line responses
buffer += new_data
parts = buffer.split('\n\n')
buffer = parts[-1]  // Keep incomplete part
for each complete part:
    if starts with 'data: ':
        accumulate += content
```

**Backend Transmission:**
```python
# Yield format for SSE
yield f"status: Processing workflow...\n\n"
yield f"data: Generated response text here\n\n"
yield f"final: Complete response\n\n"
```

---

## Technology Stack

### Frontend
| Layer | Technology | Purpose |
|-------|-----------|---------|
| UI Framework | React 18+ | Component-based UI |
| Visualization | ReactFlow | DAG visualization |
| Icons | Lucide React | UI icons |
| Styling | CSS3 | Component styling |
| HTTP Client | Fetch API | API communication |
| Deployment | Vercel | Serverless hosting |

### Backend
| Layer | Technology | Purpose |
|-------|-----------|---------|
| Framework | FastAPI | Async HTTP API |
| Server | Uvicorn | ASGI server |
| LLM API | Groq | Language model inference |
| Vector DB | Mock ChromaDB | Document embedding storage |
| Document Processing | pdfplumber | PDF text extraction |
| DAG Processing | networkx | Graph analysis & execution |
| Validation | Pydantic | Type validation |
| Deployment | Vercel Functions | Serverless functions |

### Infrastructure
| Component | Solution | Status |
|-----------|----------|--------|
| Frontend Hosting | Vercel | ✅ Active |
| Backend Hosting | Vercel Serverless | ✅ Active |
| Domain/SSL | Vercel | ✅ Auto-configured |
| Database | PostgreSQL (optional) | ⏳ Configured, not primary |
| Vector Storage | Mock ChromaDB | ✅ In-memory (Vercel compatible) |
| LLM Provider | Groq API | ✅ Configured |

---

## API Design

### 1. REST Endpoint Design

**Workflow Validation:**
```
POST /workflows/validate
Content-Type: application/json

Request:
{
  "nodes": [...],
  "edges": [...],
  "user_query": ""
}

Response:
{
  "valid": true,
  "plan": ["node_1", "node_2", "node_3"],
  "error": null
}
```

**Workflow Execution:**
```
POST /run_workflow
Content-Type: application/json

Request:
{
  "nodes": [...],
  "edges": [...],
  "user_query": "What is in the knowledge base?"
}

Response: (Server-Sent Events)
status: Processing...\n\n
data: Initial chunk\n\n
data: More content\n\n
final: Complete response\n\n
```

**Document Upload:**
```
POST /documents/upload
Content-Type: multipart/form-data

Request:
file: <binary file data>

Response:
{
  "vector_collection_id": "file_123",
  "filename": "resume.pdf",
  "document_count": 1,
  "status": "success"
}
```

### 2. Response Format Standards

**Success Response:**
```json
{
  "status": "success",
  "data": {...},
  "message": "Operation completed"
}
```

**Error Response:**
```json
{
  "detail": "Error message describing what went wrong",
  "status_code": 400
}
```

**Streaming Response:**
```
data: <json-encoded or plain text content>\n\n
```

---

## Knowledge Base System

### Architecture

```
Knowledge Base Architecture:
┌──────────────────┐
│  Upload Interface│
│  (Knowledge Node)│
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ File Processing  │
│ - PDF extraction │
│ - TXT decoding   │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Embedding Gen    │
│ Mock Embeddings  │
│ (384-dim)        │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ ChromaDB Storage │
│ col_{file_id}    │
│ In-memory dict   │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Query Interface  │
│ (Knowledge Node) │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Context Injection│
│ Into LLM Prompt  │
└──────────────────┘
```

### Document Ingestion

**Supported Formats:**
- PDF (via pdfplumber)
- TXT (UTF-8 decoded)
- DOC/DOCX (planned)

**Storage:**
- MockChromaClient maintains in-memory collections
- Collection name: `col_{file_id}`
- Each document stored with embedding and metadata

**Retrieval:**
- Query converted to embedding
- Top-k similar documents retrieved
- Concatenated as context for LLM

### Example Usage

**Upload:**
```
User uploads: resume.pdf
System extracts: "Name: Ajay Tiwari, Experience: ..."
Creates embeddings and stores in col_abc123
Returns: vector_collection_id = "abc123"
```

**Query:**
```
User: "Tell me the person's name"
System queries: col_abc123 with embedding
Retrieves: "Name: Ajay Tiwari"
LLM receives context and generates: "The person's name is Ajay Tiwari"
```

---

## Deployment Architecture

### Frontend Deployment (Vercel)

**URL:** https://genai-khaki.vercel.app

**Configuration:**
```
Build Command: npm run build
Output Directory: build/
Environment Variables:
  - REACT_APP_API_URL = https://genaibackend-api.vercel.app
```

**Deployment Process:**
```
GitHub Commit (genaiFrontend repo)
    ↓
Vercel detects push
    ↓
Build: npm run build
    ↓
Deploy to CDN
    ↓
Available at stable URL alias
```

### Backend Deployment (Vercel Serverless)

**URL:** https://genaibackend-api.vercel.app

**Configuration:**
```
Runtime: Python 3.9+
Build: vercel build
Output: api/ functions
Environment Variables:
  - GROQ_API_KEY = <api_key>
```

**Serverless Function:**
- `api/index.py` acts as serverless entry point
- Handles all HTTP requests
- Scales automatically

**File Structure for Deployment:**
```
backend/
├── api/
│   └── index.py      (serverless entry point)
├── requirements.txt  (dependencies)
├── vercel.json       (deployment config)
└── [other modules]
```

### Database Strategy

**Current (Vercel-Compatible):**
- Mock ChromaDB: In-memory, no persistence
- Perfect for read-only Vercel filesystem

**Future Scaling:**
- PostgreSQL remote connection
- Persistent vector storage
- Distributed cache (Redis)

---

## Design Patterns & Decisions

### 1. Mock Implementations (Vercel Constraint)

**Decision:** Use mock implementations instead of full libraries

**Rationale:**
- Vercel has read-only filesystem
- Limited memory for serverless functions
- Large ML libraries (sentence-transformers, chromadb) cause memory overflows
- Mocks are sufficient for MVP and can be replaced later

**Components:**
- MockEmbeddingModel (replaces SentenceTransformer)
- MockChromaClient (replaces full ChromaDB)
- In-memory storage (replaces database persistence)

### 2. Streaming Architecture (SSE)

**Decision:** Use Server-Sent Events for real-time responses

**Rationale:**
- Native browser support
- Simpler than WebSockets
- Unidirectional: perfect for LLM streaming
- Automatic reconnection support

**Implementation:**
- Backend yields chunks as they arrive from Groq
- Frontend buffers incomplete messages
- Accumulates response without cutoff

### 3. DAG-Based Workflow

**Decision:** Directed Acyclic Graph for node execution

**Rationale:**
- Flexible component composition
- Clear data flow visualization
- Extensible for future nodes
- networkx library for validation

**Node Types:**
- INPUT: Accepts user query
- KNOWLEDGE_BASE: Queries vector DB
- LLM: Generates responses
- OUTPUT: Formats result

### 4. Separation of Concerns

**Frontend:** Presentation logic only
- UI/UX rendering
- Workflow visualization
- SSE stream processing

**Backend:** Business logic only
- Workflow execution
- Document processing
- LLM integration

**Benefits:**
- Easy to maintain and test
- Can deploy independently
- Scale differently as needed

### 5. Configuration Through UI

**Decision:** All LLM/Embedding parameters configurable in frontend

**Rationale:**
- No redeployment needed for config changes
- Users can experiment with different models
- System prompts can be customized per workflow

**Configurable Parameters:**
- LLM model selection
- System prompt
- Knowledge base settings
- Embedding model

---

## Error Handling Strategy

### Frontend Error Handling

```javascript
// User-facing error messages
if (response.ok) {
  // Success
} else {
  const error = await response.json();
  showToast(error.detail || 'Operation failed');
}

// Network errors
catch (error) {
  showToast(`Backend not available at ${API_BASE_URL}`);
}
```

### Backend Error Handling

```python
# Validation errors
if not valid_workflow:
    raise HTTPException(status_code=400, detail="Invalid workflow")

# Processing errors
try:
    result = execute_workflow(...)
except Exception as e:
    yield f"error: {str(e)}\n\n"
    
# CORS handled globally
@app.middleware("http")
async def cors_middleware(...):
    # Allow all origins for MVP
    return response with cors headers
```

---

## Performance Considerations

### Frontend Optimization
- Lazy load ReactFlow components
- Buffer SSE messages to reduce re-renders
- Memoize node components
- Use CSS for animations (not JavaScript)

### Backend Optimization
- Reuse ChromaDB collections (no recreation)
- Stream responses instead of buffering
- Async processing where possible
- LRU cache for frequent queries

### Scalability Roadmap

| Phase | Action | Impact |
|-------|--------|--------|
| MVP | Mock implementations | Fast, Vercel-compatible |
| Phase 2 | Add caching layer | 10x faster queries |
| Phase 3 | Real PostgreSQL | Persistent storage |
| Phase 4 | Distributed vector DB | Multi-tenant support |
| Phase 5 | Custom LLM fine-tuning | Better domain knowledge |

---

## Security Considerations

### Current Implementation
- **CORS:** Allows all origins (development mode)
- **API Keys:** Environment variables only
- **File Upload:** Size limits enforced
- **Input Validation:** Pydantic type checking

### Future Hardening
- Implement API authentication (JWT)
- Rate limiting per user/IP
- Restrict CORS to specific origins
- Sanitize user inputs
- Add request signing

---

## Testing Strategy

### Frontend Testing
- Component unit tests (Jest)
- Integration tests for SSE streaming
- E2E tests for workflow execution

### Backend Testing
- Unit tests for workflow engine
- Integration tests for API endpoints
- Load tests for streaming responses

### Knowledge Base Testing
- Document ingestion validation
- Query accuracy verification
- Context injection testing

---

## Deployment Checklist

- [x] GitHub repos created (genaiFrontend, genaibackend)
- [x] Frontend deployed to Vercel
- [x] Backend deployed to Vercel
- [x] Environment variables configured
- [x] Stable URL aliases set
- [x] CORS configured
- [x] Document upload working
- [x] Knowledge base integration verified
- [x] LLM streaming functional
- [x] End-to-end testing completed

---

## Future Enhancements

1. **Advanced Node Types**
   - Web scraper node
   - Database query node
   - API call node
   - Data transformation node

2. **Enhanced Knowledge Base**
   - Real ChromaDB integration
   - Multi-modal embeddings
   - Semantic search
   - Document versioning

3. **Workflow Features**
   - Workflow templates
   - Workflow versioning
   - Workflow scheduling
   - Batch processing

4. **User Management**
   - Authentication & authorization
   - Multi-tenant support
   - Usage analytics
   - Team collaboration

5. **Performance**
   - Caching layer
   - Database optimization
   - Load balancing
   - CDN integration

---

## Conclusion

The GenAI Stack is a modern, modular architecture designed for extensibility and ease of deployment. By leveraging Vercel's serverless capabilities and separating concerns between frontend and backend, the system achieves high maintainability while remaining cost-effective. The mock implementations allow rapid MVP iteration while maintaining a clear path to production-grade components.

**Key Achievements:**
- ✅ Fully functional end-to-end system
- ✅ Knowledge base working with document upload
- ✅ Real-time streaming LLM responses
- ✅ Visual workflow builder
- ✅ Production deployment with stable URLs
- ✅ Extensible architecture for future growth
