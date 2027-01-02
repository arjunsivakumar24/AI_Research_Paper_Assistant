# AI Research Paper Assistant

An AI-powered application concept for working with research papers using
**Retrieval-Augmented Generation (RAG)**, **Model Context Protocol
(MCP)**, and a **Large Language Model (LLM)**.

The system is designed to let users upload research-paper PDFs, ask
questions about their contents, compare papers, discover related
publications, and check references.

## Key capabilities

-   Upload research papers in PDF format.
-   Extract and process PDF text.
-   Split documents into chunks, generate embeddings, and store them in
    ChromaDB.
-   Ask questions about uploaded papers and receive answers grounded in
    retrieved passages.
-   Summarize research objectives, methodologies, and major findings.
-   Compare multiple papers using their retrieved passages.
-   Search scholarly sources, including arXiv, PubMed, and Semantic
    Scholar.
-   Check whether references exist and retrieve publication information.
-   Display answers, verdicts, and source information in the user
    interface.

## Architecture at a glance

``` text
User
  |
  v
React.js frontend
  |  Uploads PDFs and sends questions
  v
Python backend (FastAPI + MCP client)
  |-- PDF ingestion and chat-history coordination
  |-- RAG retrieval --------------------> ChromaDB
  |                                      (chunks, embeddings,
  |                                       source metadata)
  |
  |-- MCP tool requests ---------------> MCP server
                                         |-- arXiv
                                         |-- PubMed
                                         |-- Semantic Scholar
  |
  v
LLM with tool-calling capability
  |
  v
Answer, comparison, verdict and sources
```

The backend coordinates the workflow. The LLM can request relevant RAG
or MCP tools; the backend executes the requested tools, returns their
results to the LLM, and obtains the final response.

## Technology stack

  -----------------------------------------------------------------------
  Component               Technology              Responsibility
  ----------------------- ----------------------- -----------------------
  Frontend                React.js                PDF upload, chat,
                                                  answer and source
                                                  display

  Backend                 Python, FastAPI         API layer, tool-call
                                                  loop and chat history

  LLM                     LLM with tool calling   Answers, summaries and
                                                  paper comparisons

  PDF processing          PyMuPDF                 Extracts text from PDF
                                                  files

  Embeddings / retrieval  Sentence Transformers,  Represents and
                          hybrid search and       retrieves relevant
                          reranking               paper passages

  Vector database         ChromaDB                Stores chunks,
                                                  embeddings and source
                                                  metadata

  MCP                     FastMCP                 Exposes scholarly
                                                  search and reference
                                                  tools

  External scholarly      arXiv, PubMed, Semantic Publication discovery
  sources                 Scholar                 and metadata
  -----------------------------------------------------------------------

## MCP tools in the design

The presentation identifies the following scholarly tools:

-   `search_arxiv`
-   `search_pubmed`
-   `search_semantic_scholar`
-   `verify_reference`
-   `get_paper_details`
-   `find_related_papers`
-   `get_citation_count`
-   `search_by_author`
-   `compare_paper_metadata`
-   `get_paper_url`

The MCP server exposes these capabilities to the backend/LLM workflow.
The tools have distinct responsibilities: searching different scholarly
indexes, checking references, retrieving paper details, and finding
citation or author information.

## Main workflows

### 1. Upload and index a paper

1.  The user uploads a PDF through the React interface.
2.  The backend processes the PDF and extracts its text.
3.  The text is split into smaller chunks.
4.  An embedding model converts chunks into vector representations.
5.  Chunks, embeddings, and source metadata are stored in ChromaDB.

### 2. Ask a question about an uploaded paper

1.  The user submits a question.
2.  The backend sends the request into the LLM/tool-calling workflow.
3.  The RAG retriever searches the uploaded-paper knowledge base.
4.  Relevant passages and citation metadata are returned.
5.  The LLM produces an answer grounded in the retrieved passages.
6.  The interface displays the answer and its sources.

### 3. Compare research papers

The application retrieves relevant passages from each selected paper and
asks the LLM to compare them. The design includes comparison of
similarity, claims, and citations, with results presented side by side.

### 4. Search for related work and verify references

The LLM can request MCP tools for scholarly searches and reference
checking. The backend executes the selected tool and returns the result
to the LLM, which incorporates the retrieved publication information
into its response.

## Team responsibilities

  Team member   Project responsibility
  ------------- -----------------------------------------------
  Sudharsan     Frontend --- React.js
  Arjun         Backend --- Python / FastAPI and LLM workflow
  Monika        RAG, PDF processing, embeddings and ChromaDB
  Shirenitha    MCP server and scholarly search tools

## Project structure

The following is a suggested repository layout. Adjust it to match the
actual source-code folders before publishing:

``` text
AI-Research-Paper-Assistant/
├── frontend/                 # React.js user interface
├── backend/                  # Python / FastAPI application
├── mcp-server/               # FastMCP scholarly tools
├── docs/
│   └── PROJECT_DOCUMENTATION.md
├── README.md
└── .gitignore
```

## Setup and execution

The project presentation specifies the technology stack and system
design, but does not provide repository-specific installation commands,
dependency versions, environment-variable names, API routes, or run
scripts. Those details should be added after checking the actual source
code.

Before publishing, document at least:

1.  Required Python and Node.js versions.
2.  Backend and frontend dependency installation commands.
3.  Required environment variables and API keys (never commit secrets).
4.  Commands to start the FastAPI backend, React frontend, and MCP
    server.
5.  Supported LLM provider/model and embedding model.
6.  Any database initialization or persistence requirements.

## Project status and scope

This README describes the architecture and intended capabilities shown
in the project presentation. It should not be interpreted as
confirmation that every listed feature is already implemented or tested.
Update the feature list and setup instructions to reflect the current
codebase.

## Documentation

See [`docs/PROJECT_DOCUMENTATION.md`](docs/PROJECT_DOCUMENTATION.md) for
the architecture, component responsibilities, data flow, and workflows
in more detail.

## License

No license has been specified yet. Add a `LICENSE` file before
describing this repository as open source.
