# Tekdi Configurable RAG Assistant with Skills and MCP

A configurable, citation-backed Retrieval-Augmented Generation (RAG) assistant that allows users to upload documents, search information, and receive answers grounded in document content.

The project supports three main ways of working:

1. **Web Chat Interface** – Ask questions, upload documents, select collections and skills, and receive answers with source citations.
2. **MCP Server** – Connect the RAG assistant with MCP-compatible clients using tools, prompts, and resources.
3. **Skills System** – Customize the assistant's behaviour using individual `SKILL.md` files without changing the core application code.

---

## 1. Project Overview

The main objective of this project is to build an assistant that can understand documents and answer questions based on their contents.

Instead of depending only on general AI knowledge, the assistant retrieves relevant information from uploaded documents before generating an answer.

### Key Features

- Document upload and ingestion.
- Support for multiple document formats.
- Document chunking and processing.
- Vector-based document storage.
- Semantic and keyword-based retrieval.
- Retrieval-Augmented Generation (RAG).
- Source-based answers and citations.
- Multiple document collections.
- Configurable AI skills.
- MCP server integration.
- Streaming responses.
- Feedback and evaluation support.

---

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | Backend API |
| Streamlit | Web interface |
| ChromaDB | Vector database |
| Sentence Transformers | Text embeddings |
| BM25 | Keyword-based retrieval |
| Groq | LLM integration |
| MCP | AI tool integration |
| SQLite | Structured data storage |
| Git & GitHub | Version control |

---

## 3. Project Architecture

The application follows a modular architecture.

```text
                    USER
                      |
          +-----------+-----------+
          |                       |
      Web Interface          MCP Client
          |                       |
          |                    MCP Server
          |                       |
          +-----------+-----------+
                      |
                 RAG Backend
                      |
             Document Retrieval
                      |
          +-----------+-----------+
          |                       |
      Vector Search           BM25 Search
          |                       |
          +-----------+-----------+
                      |
               Relevant Chunks
                      |
                LLM Processing
                      |
             Answer with Sources
                      |
                    USER
```

### How the Project Works

1. The user uploads a document.
2. The backend extracts the document text.
3. The text is divided into smaller chunks.
4. Embeddings are generated for the chunks.
5. The chunks and their metadata are stored.
6. When the user asks a question, the system searches for relevant chunks.
7. The retrieved information is passed to the language model.
8. The assistant generates an answer based on the retrieved information.
9. The answer includes source references wherever applicable.

---

## 4. Supported Document Formats

The application is designed to process multiple document formats, including:

- PDF
- DOCX
- TXT
- Markdown
- HTML

---

## 5. Project Structure

```text
Tekdi_Rag/
│
├── backend/
│   ├── main.py
│   ├── rag_engine.py
│   ├── document_processor.py
│   ├── vector_store.py
│   ├── skill_manager.py
│   └── test_skills.py
│
├── frontend/
│   └── Streamlit application files
│
├── skills/
│   ├── executive-summarizer/
│   ├── hr-policy/
│   ├── mcp-use/
│   └── technical-explainer/
│
├── data/
│   └── Sample documents
│
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

*Note: The structure above describes the main project areas. Actual filenames and folders may differ depending on the final implementation.*

---

## 6. Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/mahindrakarvaishnavi05-bit/Tekdi_Archive.git
```

### Step 2: Open the Project Folder

```bash
cd Tekdi_Archive
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Environment

**Windows:**

```bash
venv\Scripts\activate
```

**macOS/Linux:**

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Configure Environment Variables

Create a `.env` file in the project root and add the required API configuration.

Example:

```env
GROQ_API_KEY=your_groq_api_key
```

Do not upload your actual API key or `.env` file to GitHub.

### Step 7: Run the Application

For the Streamlit interface:

```bash
streamlit run frontend/app.py
```

For the FastAPI backend, if the entry point is `backend.main`:

```bash
uvicorn backend.main:app --reload
```

Use the actual entry-point filenames configured in your project.

---

## 7. RAG Implementation

RAG stands for Retrieval-Augmented Generation.

It combines document retrieval with AI-generated answers.

### Main Steps

**1. Document Ingestion**

Uploaded documents are read and their text is extracted.

**2. Text Chunking**

Large documents are divided into smaller pieces to make searching easier.

**3. Embedding Generation**

Text chunks are converted into numerical representations called embeddings.

**4. Vector Storage**

Embeddings and document information are stored in ChromaDB.

**5. Retrieval**

When a user asks a question, the system searches for relevant document chunks.

**6. Answer Generation**

The language model uses the retrieved information to generate an answer.

**7. Source References**

The assistant provides source information to help users identify where the answer came from.

---

## 8. Document Collections

The application supports separate collections for organizing documents.

Example collections:

- Finance
- HR_Policies
- Technical_Documentation
- company_documents

Collections help organize documents by category and make retrieval more manageable.

---

## 9. AI Skills System

The Skills System allows the assistant to perform different tasks based on the selected skill.

Each skill has its own `SKILL.md` file containing instructions.

### Included Skills

| Skill | Purpose |
|---|---|
| Executive Summarizer | Creates short summaries of information |
| HR Policy | Answers HR-related questions using policy documents |
| MCP Use | Provides guidance for MCP-related tasks |
| Technical Explainer | Explains technical concepts in simple language |

### How Skills Work

1. The user selects a skill.
2. The Skill Manager loads the corresponding instructions.
3. The instructions customize the assistant's behaviour.
4. The assistant processes the question using the selected skill.
5. The response follows the selected skill's instructions.

This makes the assistant configurable without modifying the main RAG logic.

---

## 10. MCP Integration

MCP stands for Model Context Protocol.

It allows AI applications to communicate with external tools and resources through a standardized protocol.

The project includes MCP integration to expose RAG functionality to compatible AI clients.

### Main MCP Capabilities

- Search documents.
- Ask questions.
- List available collections.
- List available skills.

The MCP server makes it possible for compatible clients to access the document assistant's functionality.

---

## 11. Testing

The project includes testing for important application components.

To run the skill-related test:

```bash
python backend/test_skills.py
```

The test checks the available AI skills.

### Example Test Output

```text
========================================
AVAILABLE AI SKILLS
========================================

- executive-summarizer
- hr-policy
- mcp-use
- technical-explainer

TEST COMPLETED
```

Additional tests can be added for document ingestion, retrieval, API endpoints, and answer generation.

---

## 12. Example Use Case

Consider an HR policy document containing the company's annual leave information.

A user asks:

**Question:** How many annual leave days are available?

**Assistant:** According to the uploaded HR policy document, employees receive 20 annual leave days.

**Source:** HR policy document.

If the user asks a question that is not covered by the uploaded documents, the assistant should avoid making up an answer.

---

## 13. Limitations

- Answer quality depends on the quality of uploaded documents.
- Incorrect or incomplete documents can affect retrieval results.
- Large documents may require additional processing time.
- AI-generated responses may not always be perfect.
- API-based LLM functionality requires the relevant API configuration.
- The project is a demonstration and can be extended for production use.

---

## 14. Future Improvements

Possible improvements include:

- User authentication and role-based access.
- Support for additional document formats.
- Improved document retrieval and ranking.
- More advanced evaluation metrics.
- Better document management.
- Additional AI skills.
- Production-ready database and deployment.
- More MCP-compatible client integrations.

---

## 15. Learning Outcomes

Through this project, I explored:

- How Retrieval-Augmented Generation works.
- Document processing and text chunking.
- Vector databases and embeddings.
- Semantic and keyword-based search.
- Backend development using Python.
- Building an interface for an AI application.
- Creating configurable AI skills.
- Understanding MCP integration.
- Testing and debugging a modular application.



