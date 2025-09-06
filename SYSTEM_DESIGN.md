# SYSTEM DESIGN: AI-Powered Consulting Report Generator

## 1. Introduction

This document outlines the system architecture and design for an advanced AI system capable of generating structured, evidence-backed consulting outputs from multimodal sources. The system is designed to be highly interactive and transparent, allowing users to conversationally define the output structure and easily trace every claim back to its original source.

The core of the system is a Retrieval-Augmented Generation (RAG) pipeline powered by Google's Gemini model, which leverages semantic chunking to ensure the highest degree of accuracy and traceability. The user experience is centered around an intuitive interface that facilitates a collaborative workflow between the user and the AI.

## 2. High-Level System Architecture

The system is designed with a microservices-oriented architecture to ensure scalability, maintainability, and separation of concerns. The major components are illustrated below.

```
+-----------------+      +---------------------+      +--------------------------+
|                 |      |                     |      |                          |
|   Frontend      |<---->|    Backend API      |<---->|   AI Core (RAG Pipeline) |
| (React/Vue/etc) |      |   (Python/FastAPI)  |      |   (Gemini, LangChain)    |
|                 |      |                     |      |                          |
+-----------------+      +----------+----------+      +-------------+------------+
                                    |                           |
                                    |                           |
        +---------------------------v---------------------------+
        |                                                       |
        |            +--------------------------+      +-----------------+
        |            |                          |      |                 |
        +----------->| Data Ingestion Service   |<---->|  Vector DB      |
        |            | (Python, Tika, PyMuPDF)  |      |  (Chroma/Pinecone) |
        |            |                          |      |                 |
        |            +--------------------------+      +-----------------+
        |
        |
        |            +--------------------------+
        |            |                          |
        +----------->|   Document Store         |
                     |   (S3, GCS, etc.)        |
                     |                          |
                     +--------------------------+

```

### Component Descriptions:

*   **Frontend:** A modern, single-page application (SPA) built with a framework like React or Vue. It is responsible for all user interactions, including the chat interface, the dynamic template editor, and the final report viewer with hover-to-cite functionality.
*   **Backend API:** A central API gateway, likely built with Python (e.g., FastAPI), that serves as the bridge between the frontend and the various backend services. It handles user authentication, project management, and orchestrates the calls to the AI Core and Data Ingestion services.
*   **Data Ingestion Service:** This service handles the intake of multimodal source documents. It uses libraries like Apache Tika, PyMuPDF, and python-pptx to extract raw text and metadata. It then performs "semantic chunking" and coordinates with the AI Core to generate vector embeddings for these chunks.
*   **AI Core (RAG Pipeline):** The brain of the operation. This component receives prompts and context, retrieves relevant chunks from the Vector DB, and uses the Gemini model to generate structured, evidence-backed text. It is also responsible for generating the citations that link generated content back to the source chunks.
*   **Vector Database:** A specialized database (e.g., Chroma, Pinecone, or a managed solution) that stores the vector embeddings of the document chunks. It provides fast and efficient similarity search capabilities, which are crucial for the retrieval step of the RAG pipeline.
*   **Document Store:** A scalable object storage solution (like AWS S3 or Google Cloud Storage) that holds the original, unmodified source documents uploaded by the user. This ensures that the original evidence is always preserved and accessible.

## 3. Data Ingestion and RAG Pipeline

The effectiveness of this system hinges on its ability to process diverse data types and retrieve the most relevant information for any given query. This section details that process.

### 3.1. Multimodal Data Ingestion

The Data Ingestion Service is responsible for converting a wide array of document types into a standardized format (text chunks with metadata).

1.  **Document Loading:** The user uploads files (PDF, PPTX, XLSX, DOCX, JPG, PNG, MP3, WAV) to the system. The files are saved in the Document Store.
2.  **Content Extraction:** Based on the file type, the appropriate extractor is used:
    *   **PDFs:** `PyMuPDF` is used to extract text, tables, and images.
    *   **PPTs:** `python-pptx` extracts text from slides, speaker notes, and tables.
    *   **Excel:** `pandas` or `openpyxl` reads sheets, tables, and charts.
    *   **Images:** An Optical Character Recognition (OCR) model (e.g., Google's Vision API) is used to extract text from images.
    *   **Audio:** A speech-to-text model (e.g., OpenAI's Whisper) transcribes the audio content.
3.  **Metadata Association:** All extracted content is stored with metadata linking it back to the original file, page number, slide number, or timestamp.

### 3.2. Semantic Chunking

Instead of naive, fixed-size chunking, we will employ semantic chunking to keep related concepts together.

*   **Strategy:** The system will prioritize chunking along natural boundaries in the document, such as paragraphs, bullet points, or table rows. For prose documents, NLP libraries can be used to identify sentence boundaries and group related sentences into a single chunk.
*   **Chunk Object:** Each chunk will be a JSON object containing:
    *   `chunk_id`: A unique identifier.
    *   `content`: The extracted text of the chunk.
    *   `source_document_id`: The ID of the original document.
    *   `metadata`: Page numbers, slide numbers, timestamps, etc.

### 3.3. Embedding and Indexing

Once the documents are chunked, they are vectorized and indexed for fast retrieval.

1.  **Embedding Generation:** Each chunk's `content` is passed to a text embedding model (e.g., `text-embedding-004`). This model converts the text into a high-dimensional vector that captures its semantic meaning.
2.  **Indexing:** The generated vector, along with the `chunk_id`, is stored in the Vector Database.

### 3.4. Retrieval-Augmented Generation (RAG) Pipeline

This is the core of the evidence-backed generation process.

1.  **Query Formulation:** A query is generated either from the user's conversational input or from the requirements of a specific field in the output template.
2.  **Retrieval:** The query is embedded using the same model as the documents. The Vector DB is then queried to find the top-k most semantically similar chunks.
3.  **Context Augmentation:** The content of these retrieved chunks is assembled into a "context" block.
4.  **Generation with Gemini:** The final prompt sent to the Gemini model includes:
    *   **The original query/instruction.**
    *   **The augmented context from the retrieved chunks.**
    *   **A strict instruction set:** This is crucial. The prompt will command Gemini to:
        *   "Answer the query using *only* the information provided in the context."
        *   "For every claim you make, you *must* cite the `chunk_id` of the source information."
        *   "If the context does not contain the answer, respond with 'I do not have enough information to answer this question.'"
5.  **Output Parsing:** The generated output from Gemini is parsed to extract the text and the associated `chunk_id` citations. This structured data is then sent back to the frontend.

## 4. Interactive and Conversational UI/UX

The user interface is designed to be intuitive and to facilitate a seamless, conversational workflow. The goal is to make the user feel like they are collaborating with a junior consultant, not just using a tool.

### 4.1. Main UI Layout

The interface is built around a three-panel design:

1.  **Conversational Chat Panel (Left):** This is the primary interaction point. Users can issue commands, ask questions, and refine the scope of the report here.
2.  **Dynamic Template Panel (Center):** This panel displays the live structure of the consulting output. It acts as a "shared understanding" between the user and the AI. It is directly editable and updates in real-time based on the conversation.
3.  **Content Panel (Right):** This panel is context-sensitive. It can be used to view the list of source documents, read a specific document, or view the generated report.

### 4.2. The Conversational Template Engine

Users shape the final report through conversation. The system uses Natural Language Understanding (NLU) to interpret user requests and modify the output template.

*   **User:** "Start a new report on the global AI market. I need an executive summary, a section on market trends, and a competitive analysis."
*   **System:**
    *   (Updates Template Panel to show those three sections).
    *   "I have created the structure. For the competitive analysis, which companies should I focus on?"

The user can also be more specific:

*   **User:** "Under market trends, add a subsection for 'Generative AI adoption in Enterprises'."
*   **System:** (Updates the template). "Done. How should I populate this section? Should I look for growth statistics, use cases, or challenges?"

### 4.3. Populating the Template

Once the template is defined, the user can instruct the system to fill it in.

*   **User:** "Go ahead and populate the 'Market Trends' section."
*   **System:** The backend formulates a query for the RAG pipeline based on the section title ("Market Trends"). The pipeline retrieves relevant chunks, generates the text with citations, and streams the output into the Content Panel, under the correct heading.

### 4.4. Hover-to-Cite Mechanism

This is the key to traceability and trust.

*   **Functionality:** In the final report view (in the Content Panel), as the user hovers their mouse over any sentence or paragraph, a small pop-up or tooltip appears.
*   **Content:** This pop-up displays the original text from the source chunk(s) that were used to generate the hovered-over content. It will also include a direct link to open the source document to that specific page or slide.
*   **Implementation:** The frontend receives the generated text with embedded `chunk_id` metadata. When a user hovers over a span of text, the frontend uses the associated `chunk_id` to look up the original chunk data (which would be pre-loaded or fetched from the backend) and display it.

## 5. API and Data Models

A well-defined API is crucial for decoupling the frontend and backend. The system will expose a RESTful API for all client-server communication.

### 5.1. Data Models

These are the core data structures that will be passed between services.

```json
// The main report template structure
{
  "template_id": "uuid",
  "project_id": "uuid",
  "root_node": {
    "node_id": "uuid",
    "title": "Main Report Title",
    "level": 0,
    "prompt": "Generate a comprehensive report on...", // The high-level prompt for this section
    "content": "", // The generated content for this node
    "children": [
      {
        "node_id": "uuid",
        "title": "Executive Summary",
        "level": 1,
        "prompt": "Write a brief executive summary...",
        "content": "...",
        "citations": [{"chunk_id": "uuid", "start_char": 15, "end_char": 50}],
        "children": []
      }
    ]
  }
}

// A single chunk of data in the Vector DB
{
    "chunk_id": "uuid",
    "source_document_id": "uuid",
    "source_document_name": "Market_Analysis_2024.pdf",
    "content": "The global AI market is projected to reach $1.5 trillion by 2030.",
    "metadata": {
        "page": 5,
        "type": "paragraph"
    }
}
```

### 5.2. API Endpoints

The Backend API will expose the following key endpoints:

*   **Projects**
    *   `POST /projects`: Create a new project.
    *   `GET /projects/{project_id}`: Get project details.

*   **Documents**
    *   `POST /projects/{project_id}/documents`: Upload one or more documents. Kicks off the ingestion process. Returns a list of document objects with ingestion status.
    *   `GET /projects/{project_id}/documents`: List all documents in a project.

*   **Chat & Generation**
    *   `POST /projects/{project_id}/chat`: The main endpoint for interacting with the AI. The request body will contain the user's message. The response could be a simple text answer or a complex object indicating that the template has been updated.
    *   `POST /projects/{project_id}/template/nodes/{node_id}/populate`: A specific request to populate a single node (section) of the template. This triggers the RAG pipeline for that specific task.

*   **Template**
    *   `GET /projects/{project_id}/template`: Get the current state of the report template.
    *   `PUT /projects/{project_id}/template`: Overwrite or make changes to the template structure (e.g., reordering sections).

## 6. Proposed File Structure for Prototype

To ground this design in a practical implementation, here is a proposed file structure for a prototype. This structure separates concerns and aligns with the microservices-oriented architecture.

```
/consulting-ai-generator
|
|-- docker-compose.yml        # Orchestrates all services for local development
|
|-- frontend/                 # React/Vue SPA
|   |-- src/
|   |   |-- components/       # Reusable UI components (Chat, TemplateEditor, etc.)
|   |   |-- services/         # API client for backend communication
|   |   |-- App.js
|   |-- package.json
|
|-- backend/                  # Python backend services
|   |-- api/                  # FastAPI application
|   |   |-- main.py           # API entrypoint
|   |   |-- routers/          # API endpoint definitions (projects, chat, etc.)
|   |   |-- models.py         # Pydantic data models for API
|   |
|   |-- ingestion/            # Data ingestion service logic
|   |   |-- main.py           # Service entrypoint (e.g., listens to a message queue)
|   |   |-- extractors/       # Modules for PDF, PPTX, etc. extraction
|   |   |-- chunking.py       # Semantic chunking logic
|   |
|   |-- rag_core/             # The core RAG and Gemini logic
|   |   |-- pipeline.py       # The main RAG pipeline
|   |   |-- llm.py            # Gemini client and prompt templates
|   |   |-- vector_db.py      # Interface for the vector database
|   |
|   |-- tests/                # Backend unit and integration tests
|   |-- requirements.txt
|
|-- docs/                     # Project documentation
|   |-- SYSTEM_DESIGN.md      # This file
|   |-- api_reference.md
|
|-- scripts/                  # Utility scripts
|   |-- deploy.sh
|   |-- test.sh
```
