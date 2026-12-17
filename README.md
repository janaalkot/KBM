# KBM — Knowledge Base Management & AI RAG Platform

A full-stack **Knowledge Base Management (KBM)** system that lets teams organize structured lessons across departments, functions, and industries—and query both lessons and uploaded PDF documentation through a **Retrieval-Augmented Generation (RAG)** semantic search service.

---

## Architecture

```mermaid
flowchart LR
    UI["React + TypeScript<br/>(Vite + Tailwind CSS)"]
    API[".NET 10 Web API<br/>Clean Architecture · JWT · API Versioning"]
    DB[("SQL Server<br/>EF Core")]
    RAG["Python FastAPI<br/>RAG Service v3.0"]
    VDB[("ChromaDB<br/>Vector Store")]

    UI -->|REST / JWT| API
    API --> DB
    UI -->|Semantic Search & PDF Upload| RAG
    API -.->|Lesson Sync| RAG
    RAG -->|Embeddings & Chunking| VDB
```

---

## Key Features

- **Clean Architecture Backend (.NET 10):** Strict separation across `Domain`, `Application`, `Infrastructure`, and `API` layers with dependency injection.
- **Authentication & API Versioning:** JWT Bearer authentication (`/api/Auth/register`, `/api/Auth/login`) and versioned REST endpoints (`/api/v1/Lesson`, `/api/v1/Lookup`).
- **Domain Modeling & Lookups:** Structured lessons linked to `Department`, `Function`, `DepartmentFunction`, and `Industry` entities backed by Entity Framework Core migrations.
- **RAG Retrieval Service (Python FastAPI):**
  - PDF ingestion, page parsing (`pypdf`), and text chunking with metadata (`LangChain`).
  - Persistent semantic vector indexing using **ChromaDB** and embeddings.
  - Real-time lesson synchronization (`new`, `update`, `delete`) and both global and lesson-scoped semantic search.
- **Modern Web Client:** React 18 + TypeScript + Tailwind CSS interface featuring lesson browsing, creation, detailed views, an AI chatbot page, and theme switching.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend API** | C#, .NET 10, ASP.NET Core, Entity Framework Core, SQL Server, JWT, Asp.Versioning, Swagger/OpenAPI |
| **AI / RAG Service** | Python, FastAPI, Uvicorn, LangChain, ChromaDB, OpenAI, Sentence Transformers, PyPDF |
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, React Router, Axios, Lucide Icons |

---

## Core API Endpoints

### .NET Backend API
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/Auth/register` | Register a new user account |
| `POST` | `/api/Auth/login` | Authenticate and receive a JWT token |
| `GET` | `/api/v1/Lesson` | Retrieve all lessons |
| `GET` | `/api/v1/Lesson/{id}` | Retrieve a lesson by ID (authenticated) |
| `POST` | `/api/v1/Lesson` | Create a new lesson (authenticated) |
| `PUT` | `/api/v1/Lesson/{id}` | Update an existing lesson (authenticated) |
| `DELETE` | `/api/v1/Lesson/{id}` | Delete a lesson (authenticated) |
| `GET` | `/api/v1/Lookup/departments` | List available departments |
| `GET` | `/api/v1/Lookup/functions` | List available functions |

### FastAPI RAG Service
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/process-lesson` | Index, update, or delete lesson embeddings in ChromaDB |
| `GET` | `/search?query=...&k=5` | Semantic search across indexed lessons and PDFs |
| `GET` | `/search-lesson/{lesson_id}?query=...` | Semantic search scoped to a specific lesson |

---

## Getting Started

### 1. Run the .NET Backend
```bash
cd KBM/KBM
dotnet ef database update --project ../Infrastructure
dotnet run
```

### 2. Run the FastAPI RAG Service
```bash
cd AI
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

### 3. Run the React Frontend
```bash
cd kbm-frontend
npm install
npm run dev
```
