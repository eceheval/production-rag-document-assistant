# Production RAG Document Assistant

A production-style Retrieval-Augmented Generation (RAG) application that enables PDF ingestion and question answering using vector search and LLMs.  
The project focuses on clean architecture, event-driven workflows, and practical RAG fundamentals.


## 1. Overview

This project demonstrates an end-to-end RAG pipeline where PDF documents are ingested, chunked, embedded, stored in a vector database, and queried using a language model.  
It is designed as a reference implementation for production-oriented RAG systems.


## 2. Technologies Used

- Python
- FastAPI
- Inngest (event-driven workflows)
- OpenAI API (embeddings & generation)
- Qdrant (vector database)
- Streamlit (frontend demo)
- Docker
- uv / virtualenv


## 3. Features

- PDF loading and text chunking
- Embedding generation
- Vector storage and similarity search
- Event-driven ingestion and querying
- Context-aware LLM responses
- Simple frontend for interaction


## 4. Project Workflow

1. Upload or reference a PDF document
2. Split text into chunks
3. Generate embeddings
4. Store vectors in Qdrant
5. Embed user query
6. Retrieve relevant chunks
7. Generate an answer using retrieved context


## 5. What I Learned

- Designing RAG pipelines end-to-end
- Working with vector databases
- Event-based background processing
- Chunking and retrieval strategies
- Integrating LLMs into backend services
- Structuring production-style AI projects


## 6. Possible Improvements

- Better error handling and retries
- Reranking retrieved chunks
- Multi-document support
- Authentication and access control
- Evaluation metrics for retrieval quality
- Docker Compose–based deployment


## 7. How to Run

1. Clone the repository
   
   ```bash
   git clone https://github.com/your-username/production-rag-document-assistant.git
   cd production-rag-document-assistant


2.Create and activate a virtual environment

   ```bash
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1   
```

3.Install dependencies

   ```bash
   uv sync
```

4.Start Qdrant

   ```bash
   docker run -d --name qdrantRagDb -p 6333:6333 qdrant/qdrant
```

5.Set environment variables
   ```bash
   OPENAI_API_KEY=your_api_key_here
```

6.Run the backend
   ```bash
   uv run uvicorn main:app --reload
```

7.Run Inngest dev server
   ```bash
   npx inngest-cli@latest dev -u http://127.0.0.1:8000/api/inngest --no-discovery
```

8.Run the frontend
   ```bash
   streamlit run streamlit_app.py
```

## 8. Results
<img width="980" height="484" alt="image" src="https://github.com/user-attachments/assets/e131e4c1-d3c5-4c57-b81a-882c8d82e1cf" />
<img width="980" height="481" alt="image" src="https://github.com/user-attachments/assets/28739987-e0de-48b5-ad18-a393dfa115a7" />

