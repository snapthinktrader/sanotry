# ModulusSellMobile: No-Code LLM Workflow Builder

A powerful, cyber-aesthetic visual editor for building and executing LLM workflows.

![App Screenshot](frontend/public/screenshot.png) *(Placeholder if you have one)*

## 🚀 Features

-   **Visual Graph Editor**: Drag-and-drop React Flow interface.
-   **No-Code Builder**: Connect Data, Models, and Outputs visually.
-   **RAG Integration**: Upload PDFs and chat with them using Vector Search (ChromaDB).
-   **Real-time Streaming**: Chat with your stack via Server-Sent Events (SSE).
-   **Linear Execution Engine**: Backend topological sort ensures robust workflow execution.

## 🛠 Tech Stack

-   **Frontend**: React (Vite), Tailwind CSS, React Flow, Zustand.
-   **Backend**: Python (FastAPI), NetworkX, SQLModel.
-   **Database**: PostgreSQL (Metadata), ChromaDB (Vectors).
-   **Infrastructure**: Docker Compose.

## 🏁 Getting Started

### Prerequisites

-   Docker & Docker Compose
-   Node.js 18+ (for local dev)
-   Python 3.10+ (for local dev)

### Quick Start (Docker)

1.  Clone the repository.
2.  Create an `.env` file:
    ```bash
    cp .env.example .env
    ```
3.  Add your OpenAI API Key to `.env`.
4.  Run the stack:
    ```bash
    docker-compose up --build
    ```
5.  Open [http://localhost:3000](http://localhost:3000) to view the app.
6.  Open [http://localhost:8000/docs](http://localhost:8000/docs) for API Swagger UI.

### Manual Setup (Local Dev)

#### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

#### Frontend
```bash
cd frontend
npm install
npm run dev
```

## 🏗 Architecture

```mermaid
graph TD
    UI[React Frontend] -->|JSON| API[FastAPI Backend]
    API -->|Validation| Engine[Workflow Engine]
    API -->|SSE Stream| Chat[Chat Interface]
    
    Engine -->|Linear Plan| Orchestrator
    Orchestrator -->|Query| Chroma[ChromaDB]
    Orchestrator -->|Prompt| LLM[OpenAI/Gemini]
    
    Ingestion[File Upload] -->|Hash & Embed| Chroma
    Ingestion -->|Metadata| PG[(PostgreSQL)]
```

## 📂 Project Structure

-   `/frontend`: React application.
-   `/backend`: FastAPI application.
    -   `workflow_engine.py`: Core graph traversal logic.
    -   `schema.py`: SQLModel database definitions.
    -   `services.py`: Document ingestion logic.

## 📝 License
MIT
