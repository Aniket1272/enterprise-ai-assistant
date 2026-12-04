# Enterprise AI Knowledge Assistant

An AI-powered document question-answering system built using **Python, FastAPI, LangChain, Ollama, and ChromaDB**. The application uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from uploaded PDF documents and generate context-aware responses using a locally hosted Large Language Model (LLM).

The project focuses on building a modular AI backend with clean separation of concerns, configurable AI components, vector-based semantic search, and REST API integration.

## 1. Problem Statement

Traditional document search relies heavily on keyword matching and manual reading. Finding specific information in lengthy enterprise documents can be time-consuming.

This project addresses that problem by allowing users to:
- Upload PDF documents.
- Extract and process document text.
- Split documents into smaller, meaningful chunks.
- Generate vector embeddings using a local embedding model.
- Store embeddings in ChromaDB.
- Perform semantic search based on user questions.
- Generate context-aware answers using a locally hosted LLM.

## 2. Architecture

The application follows a modular, layered architecture with separate responsibilities for document processing, AI model integration, retrieval, persistence, and API handling.

### High-Level RAG Architecture

```text
                 User
                  |
                  v
              FastAPI
                  |
          +-------+-------+
          |               |
          v               v
     Document API      Chat API
          |               |
          v               v
   Document Processing  RAG Service
          |               |
          v               v
      PDF Loader       Retriever
          |               |
          v               v
    Text Processor   Embedding Factory
          |               |
          v               v
     Chunk Service    Ollama Embeddings
          |               |
          v               v
   Embedding Factory  Chroma Repository
          |               |
          v               v
    Ollama Embeddings   ChromaDB
          |
          v
   Chroma Repository
          |
          v
       ChromaDB

Chat generation:

Retrieved Context
       |
       v
  Prompt Builder
       |
       v
    Ollama LLM
       |
       v
  Generated Answer
       |
       v
    Chat API
```

## 3. Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | FastAPI |
| API Documentation | Swagger UI / OpenAPI |
| LLM Integration | LangChain, LangChain-Ollama |
| Local LLM Runtime | Ollama |
| Embedding Model | nomic-embed-text |
| Vector Database | ChromaDB |
| PDF Processing | PyPDF |
| Data Validation | Pydantic |
| Configuration | Python-dotenv, Pydantic Settings |
| Architecture | Factory Pattern, Repository Pattern, Service Layer |
| Version Control | Git, GitHub |

## 4. Project Structure

```text
enterprise-ai-assistant/
│
├── app/
│   ├── main.py
│   │
│   ├── api/
│   │   └── routes/
│   │       ├── document_routes.py
│   │       ├── chat_routes.py
│   │       └── __init__.py
│   │
│   ├── ai/
│   │   ├── embeddings/
│   │   │   ├── base_embedding.py
│   │   │   ├── ollama_embedding.py
│   │   │   └── factory.py
│   │   │
│   │   └── llm/
│   │       ├── base_llm.py
│   │       ├── ollama_llm.py
│   │       └── factory.py
│   │
│   ├── chunking/
│   │   └── chunk_service.py
│   │
│   ├── core/
│   │   ├── settings.py
│   │   ├── logging_config.py
│   │   └── startup.py
│   │
│   ├── loaders/
│   │   └── pdf_loader.py
│   │
│   ├── processors/
│   │   └── text_processor.py
│   │
│   ├── prompts/
│   │   └── prompt_builder.py
│   │
│   ├── repositories/
│   │   └── chroma_repository.py
│   │
│   ├── retriever/
│   │   └── retriever_service.py
│   │
│   ├── schemas/
│   │   ├── document_schema.py
│   │   └── chat_schema.py
│   │
│   ├── services/
│   │   ├── document_service.py
│   │   └── rag_service.py
│   │
│   └── vectorstore/
│       └── chroma_service.py
│
├── data/
│   └── chroma/
│
├── tests/
│   ├── test_pdf_loader.py
│   ├── test_chunk_service.py
│   ├── test_embedding.py
│   ├── test_pipeline.py
│   ├── test_chroma.py
│   ├── test_retriever.py
│   └── test_rag.py
│
├── uploads/
│   └── sample.pdf
│
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

*Note: This represents the project structure discussed during development. Keep only files that actually exist in your repository.*

## 5. Key Components

### PDF Loader
- Extracts text from PDF files using PyPDF.
- Provides extracted text to the processing pipeline.

### Text Processor
- Removes unnecessary whitespace.
- Normalizes multiple blank lines.
- Cleans extracted document text.

### Chunk Service
- Splits large document text into smaller chunks.
- Makes information easier to embed and retrieve.
- Helps control the amount of context passed to the LLM.

### Embedding Factory
- Provides an abstraction for embedding model creation.
- Uses Ollama embeddings through LangChain.
- Generates document embeddings and query embeddings.

### Chroma Service
- Initializes a persistent ChromaDB client.
- Creates or retrieves the configured collection.

### Chroma Repository
- Stores document chunks, their embeddings, IDs, and metadata.
- Provides vector similarity search functionality.

### Retriever Service
- Converts user questions into query embeddings.
- Retrieves the most relevant chunks from ChromaDB.
- Prepares retrieved context for the generation layer.

### Prompt Builder
- Combines retrieved context and user questions.
- Instructs the LLM to answer using the supplied context.
- Includes fallback instructions when information is unavailable.

### RAG Service
- Coordinates retrieval, prompt construction, and LLM generation.
- Provides the central question-answering workflow.

### LLM Factory
- Provides an abstraction for creating the configured LLM.
- Currently uses a locally hosted Ollama model.
- Separates model implementation from business logic.

## 6. Retrieval-Augmented Generation Workflow

The application follows these steps:

### Document Ingestion

1. User provides a PDF document.
2. PDF Loader extracts text.
3. Text Processor cleans the extracted content.
4. Chunk Service divides text into smaller chunks.
5. Embedding Factory generates vector embeddings.
6. Chroma Repository stores the chunks and embeddings in ChromaDB.

### Question Answering

1. User submits a question through the Chat API.
2. Retriever Service generates an embedding for the question.
3. ChromaDB performs similarity search.
4. The most relevant document chunks are retrieved.
5. Prompt Builder combines retrieved context with the question.
6. Ollama generates an answer based on the supplied context.
7. FastAPI returns the answer to the user.

## 7. Design Patterns

### Factory Pattern
Used for creating embedding and LLM implementations.

Benefits:
- Reduces tight coupling.
- Makes model replacement easier.
- Allows different providers to be introduced without changing the business layer.

### Repository Pattern
Used to abstract ChromaDB persistence and retrieval operations.

Benefits:
- Separates database operations from business logic.
- Improves maintainability.
- Makes it easier to replace or extend the persistence layer.

### Service Layer
Used to coordinate application workflows.

Benefits:
- Separates business logic from API endpoints.
- Improves testability.
- Keeps route handlers lightweight.

## 8. Prerequisites

Install the following:

- Python 3.13 (the development environment used for this project).
- Git.
- Ollama.
- A locally supported chat model.
- The `nomic-embed-text` embedding model.

## 9. Installation and Setup

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd enterprise-ai-assistant
```

### Step 2: Create a Virtual Environment

Windows PowerShell:

```powershell
python -m venv .venv
```

Activate:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 3: Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 4: Install and Configure Ollama

Install Ollama from:

https://ollama.com/download

Download the embedding model:

```bash
ollama pull nomic-embed-text
```

Download your configured chat model:

```bash
ollama pull <YOUR_CHAT_MODEL>
```

Ensure the chat model name matches the configuration in your `.env` file.

Check downloaded models:

```bash
ollama list
```

### Step 5: Configure Environment Variables

Create a `.env` file in the project root.

Example configuration (adjust names to match the fields in your actual Settings class):

```env
OLLAMA_BASE_URL=http://localhost:11434
EMBEDDING_MODEL=nomic-embed-text
CHAT_MODEL=<YOUR_CHAT_MODEL>

CHROMA_PATH=data/chroma
CHROMA_COLLECTION=documents

DEFAULT_TOP_K=4
```

Do not commit API keys, passwords, or other secrets to GitHub.

## 10. Running the Application

Start the FastAPI application:

```bash
uvicorn app.main:app --reload
```

The application will be available at:

```text
http://127.0.0.1:8000
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

Alternative documentation:

```text
http://127.0.0.1:8000/redoc
```

## 11. Testing Individual Components

Run commands from the project root with the virtual environment activated.

### PDF Loader

```bash
python -m tests.test_pdf_loader
```

### Text Processing and Pipeline

```bash
python -m tests.test_pipeline
```

### Chunking

```bash
python -m tests.test_chunk_service
```

### Embedding Generation

```bash
python -m tests.test_embedding
```

### ChromaDB Ingestion

```bash
python -m tests.test_chroma
```

### Semantic Retrieval

```bash
python -m tests.test_retriever
```

### End-to-End RAG Testing

```bash
python -m tests.test_rag
```

Note: Test module names must match the actual filenames in the `tests` directory.

## 12. Testing the APIs

Open:

```text
http://127.0.0.1:8000/docs
```

### Document Upload

Locate the document upload endpoint registered by the application.

1. Expand the endpoint.
2. Click Try it out.
3. Select a PDF file.
4. Click Execute.
5. Verify the response and document processing result.

### Chat API

Locate:

```text
POST /chat/
```

Click Try it out and provide:

```json
{
  "question": "What technologies are used in the Health Consultation Platform?"
}
```

Click Execute.

Expected response structure:

```json
{
  "answer": "The platform uses Java, Spring Boot, MySQL, Docker, Kubernetes, Jenkins and Ansible."
}
```

The exact answer depends on the indexed PDF content and retrieved context.

## 13. Why Ollama?

The project uses Ollama to run LLMs locally instead of depending on paid external model APIs.

Benefits:

- No per-request API charges for local inference.
- Document data and prompts can remain on the local machine.
- Easy experimentation with different models.
- Useful for learning LLM integration and RAG architecture.

Local inference still requires sufficient RAM, CPU resources, and storage. Performance depends on the selected model and hardware.

## 14. Future Enhancements

- Source citations with document names and page numbers.
- Multiple document ingestion and management.
- Conversation history and multi-turn chat.
- Streaming LLM responses.
- Metadata-based filtering.
- Duplicate document detection.
- Improved retrieval and reranking.
- Centralized exception handling.
- Comprehensive unit and integration tests.
- Docker and Docker Compose deployment.
- Cloud deployment and monitoring.

## 15. Learning Outcomes

This project demonstrates practical understanding of:

- Python backend development.
- REST API development using FastAPI.
- Large Language Model integration.
- Retrieval-Augmented Generation.
- Text embeddings and semantic search.
- Vector database persistence using ChromaDB.
- Prompt engineering.
- Factory and Repository design patterns.
- Modular software architecture.
- Local AI model deployment using Ollama.

---

**Author:** Aniket Khalasi  
**GitHub:** https://github.com/Aniket1272  
**LinkedIn:** https://www.linkedin.com/in/khalasi-aniket-230401/
