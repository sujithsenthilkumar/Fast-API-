# Employee Knowledge Assistant using FastAPI & RAG

An AI-powered document question-answering application that allows users to upload PDF documents and ask questions based on their content. The application uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant information and generate context-aware answers using a locally running Large Language Model (LLM).

## Project Overview

Searching through lengthy PDF documents manually can be time-consuming. This project provides an interactive solution where users can upload documents, process their content, and ask questions to get relevant answers.

The application combines document processing, text embeddings, vector search, and LLM-based response generation.

## Key Features

- **PDF Upload:** Upload PDF documents through the Gradio interface.
- **Text Extraction:** Extract text from uploaded PDF files.
- **Text Chunking:** Split extracted text into smaller chunks for efficient retrieval.
- **Embedding Generation:** Generate vector embeddings using Nomic Embeddings.
- **Vector Storage:** Store and retrieve document embeddings using ChromaDB.
- **Semantic Search:** Retrieve relevant document content based on user questions.
- **AI Response Generation:** Generate context-based answers using Ollama and Llama 3.2.
- **Interactive Interface:** Use Gradio for document uploading and question answering.
- **API Integration:** Handle backend operations through FastAPI endpoints.

## RAG Workflow

```text
       PDF Upload
           |
           v
     Text Extraction
           |
           v
      Text Chunking
           |
           v
    Nomic Embeddings
           |
           v
       ChromaDB
           |
     User Question
           |
           v
    Semantic Retrieval
           |
           v
       Ollama LLM
           |
           v
     AI Generated Answer
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| FastAPI | Backend API development |
| Gradio | Interactive user interface |
| Ollama | Local LLM integration |
| Llama 3.2 | Answer generation |
| Nomic Embeddings | Text embedding generation |
| ChromaDB | Vector database |
| PyPDF | PDF text extraction |

## Project Structure

```text
Fast-API-/
│
├── Fast_API_RAG.py
├── README.md
└── requirements.txt
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/sujithsenthilkumar/Fast-API-.git
```

### 2. Navigate to the Project Folder

```bash
cd Fast-API-
```

### 3. Install Required Packages

```bash
py -3.12 -m pip install fastapi uvicorn gradio ollama chromadb pypdf python-multipart
```

### 4. Install Ollama Models

Make sure Ollama is installed and running.

Pull the required models:

```bash
ollama pull llama3.2
ollama pull nomic-embed-text
```

### 5. Run the Application

```bash
py -3.12 -m uvicorn Fast_API_RAG:app --reload
```

### 6. Access the Application

Open your browser:

**Gradio Interface:**
http://127.0.0.1:8000/gradio/

**FastAPI Documentation:**
http://127.0.0.1:8000/docs

## Application Screenshots

### 1. PDF Document Upload

Upload a PDF document and process it to generate text chunks and embeddings.

### 2. Ask Questions

Enter questions related to the uploaded document and receive AI-generated answers based on the retrieved content.

## Learning Outcomes

Through this project, I gained practical experience in:

- Understanding Retrieval-Augmented Generation architecture.
- Building REST APIs using FastAPI.
- Working with vector embeddings and semantic search.
- Integrating local LLMs using Ollama.
- Managing vector data using ChromaDB.
- Connecting backend services with Gradio.
- Developing an end-to-end AI-powered application.

## Future Enhancements

- Support for multiple document formats.
- Improved document retrieval and ranking.
- Conversation history.
- Enhanced user interface.
- Support for multiple PDF documents.

## Author

**Sujith S**

BE Artificial Intelligence and Data Science

GitHub: https://github.com/sujithsenthilkumar

---

⭐ If you find this project useful, consider giving the repository a star!

**Built with Python, FastAPI, RAG and Generative AI.**
