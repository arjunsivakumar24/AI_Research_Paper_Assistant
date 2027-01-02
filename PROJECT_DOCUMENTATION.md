# Project Documentation --- AI Research Paper Assistant

## 1. Overview

The AI Research Paper Assistant is designed to help users understand and
work with research papers. It combines Retrieval-Augmented Generation
(RAG), a Large Language Model (LLM), and the Model Context Protocol
(MCP).

The application is intended to support four broad tasks:

1.  Understand uploaded research papers.
2.  Compare multiple research papers.
3.  Discover related scholarly publications.
4.  Verify references and retrieve publication details.

This document follows the system design and technology choices described
in the project presentation.

## 2. Problem statement

Research-paper workflows can require users to read lengthy PDFs, locate
relevant passages, understand methodologies and findings, compare
papers, and verify citations manually.

The proposed application addresses these requirements by providing:

-   PDF upload and text extraction.
-   A searchable knowledge base of uploaded papers.
-   Question answering over uploaded documents.
-   Summaries of research objectives, methodologies, and findings.
-   Comparison of multiple papers.
-   Scholarly search across external sources.
-   Reference verification.

## 3. System architecture

The design is divided into four logical layers.

### Layer 1 --- User interface

**Technology:** React.js

Responsibilities:

-   Allow users to upload research-paper PDFs.
-   Accept questions and requests from users.
-   Display generated answers.
-   Display verdicts and source information.
-   Support paper selection and comparison through the application
    interface.

### Layer 2 --- Application orchestration

**Technology:** Python, FastAPI, MCP client and an LLM with tool-calling
capability.

Responsibilities:

-   Receive requests from the frontend.
-   Ingest uploaded PDF documents.
-   Coordinate RAG retrieval.
-   Maintain chat history.
-   Communicate with the MCP server.
-   Execute tool calls requested by the LLM.
-   Return tool results to the LLM.
-   Coordinate paper comparisons involving similarity, claims, and
    citations.
-   Return the final answer to the frontend.

The backend is the coordinator between the UI, retrieval system, MCP
tools, and LLM.

### Layer 3 --- RAG retriever

**Technologies identified:** PyMuPDF, Sentence Transformers, hybrid
search, reranking and ChromaDB.

Responsibilities:

1.  Parse uploaded PDFs and extract text.
2.  Divide extracted text into chunks.
3.  Generate embeddings for the chunks.
4.  Store chunks, embeddings, and source metadata in ChromaDB.
5.  Search using keyword and semantic meaning.
6.  Rerank retrieved results to prioritize relevant passages.
7.  Return the best passages with citation/source metadata.

The presentation identifies `search_uploaded_papers` as the RAG search
tool.

### Layer 4 --- MCP server

**Technology:** FastMCP

The MCP server exposes scholarly search and paper-information
capabilities to the application.

The external scholarly sources identified in the presentation are:

-   arXiv
-   PubMed
-   Semantic Scholar

The MCP layer is separate from the uploaded-paper RAG knowledge base.
RAG searches the papers uploaded by the user; MCP tools obtain
information from external scholarly services.

## 4. Technology responsibilities

  -----------------------------------------------------------------------
  Technology                          Role in the system
  ----------------------------------- -----------------------------------
  React.js                            Frontend interface for upload, chat
                                      and source display

  Python                              Backend application logic

  FastAPI                             Backend API framework

  LLM with tool calling               Generates answers, summaries and
                                      comparisons; requests tools when
                                      needed

  PyMuPDF                             Extracts text from PDF documents

  Sentence Transformers               Generates embeddings for semantic
                                      retrieval

  Hybrid search                       Combines keyword-based and
                                      meaning-based retrieval

  Reranker                            Reorders retrieved passages by
                                      relevance

  ChromaDB                            Stores and searches chunks,
                                      embeddings and metadata

  FastMCP                             Exposes scholarly tools through MCP

  arXiv                               External scholarly search source

  PubMed                              External scholarly search source

  Semantic Scholar                    External scholarly search source
  -----------------------------------------------------------------------

## 5. Data flow

### 5.1 PDF ingestion

``` text
User uploads PDF
      |
      v
React.js frontend
      |
      v
FastAPI backend
      |
      v
PDF text extraction (PyMuPDF)
      |
      v
Text chunking
      |
      v
Embedding generation
      |
      v
ChromaDB
(chunks + embeddings + metadata)
```

The indexed paper becomes available to the RAG retrieval workflow.

### 5.2 Question answering

``` text
User question
      |
      v
Backend / LLM tool-calling workflow
      |
      v
RAG tool: search_uploaded_papers
      |
      v
Hybrid retrieval + reranking
      |
      v
Relevant passages and citations
      |
      v
LLM generates grounded answer
      |
      v
Frontend displays answer and sources
```

The purpose of retrieval is to provide relevant source passages to the
LLM instead of relying only on the model's general knowledge.

### 5.3 LLM and tool-calling loop

The system design describes the following interaction:

1.  The backend provides the user's prompt and available tool schemas to
    the LLM.
2.  The LLM decides whether a tool is needed.
3.  The LLM requests a tool call; it does not directly execute the tool.
4.  The backend executes the requested RAG or MCP tool.
5.  The backend returns the tool result to the LLM.
6.  The LLM may request another tool if additional information is
    needed.
7.  Once no further tool call is required, the LLM writes the final
    answer.
8.  The backend returns the answer and sources to the frontend.

The tool-call and result steps can repeat until the LLM has enough
information to answer.

## 6. MCP tool catalogue

The presentation lists the following tools. The descriptions below
explain their intended responsibilities based on their names and the
architecture; exact input/output schemas are not specified in the
presentation.

  -----------------------------------------------------------------------
  Tool                                Intended responsibility
  ----------------------------------- -----------------------------------
  `search_arxiv`                      Search arXiv for scholarly papers

  `search_pubmed`                     Search PubMed for biomedical and
                                      life-science publications

  `search_semantic_scholar`           Search Semantic Scholar for
                                      scholarly publications

  `verify_reference`                  Check whether a supplied reference
                                      can be found or validated

  `get_paper_details`                 Retrieve available metadata or
                                      details for a paper

  `find_related_papers`               Find publications related to a
                                      selected paper or research topic

  `get_citation_count`                Retrieve available citation-count
                                      information

  `search_by_author`                  Search scholarly records by author

  `compare_paper_metadata`            Compare metadata for multiple
                                      papers

  `get_paper_url`                     Retrieve a paper's available URL
  -----------------------------------------------------------------------

### Why are there multiple search tools?

The tools target different scholarly services and different operations.
arXiv, PubMed, and Semantic Scholar are separate data sources, so each
search integration can handle the query and response format of its
source. Other tools perform tasks beyond searching, such as reference
checking, paper-detail retrieval, and citation lookup.

A single higher-level search function could be designed to route
requests to multiple providers, but the presentation describes separate
MCP tools. This makes the available operations explicit to the LLM and
backend.

## 7. Core application workflows

### 7.1 Upload and index

-   Accept a PDF from the frontend.
-   Extract text from the PDF.
-   Split text into chunks.
-   Generate embeddings.
-   Store chunks, embeddings and metadata in ChromaDB.

### 7.2 Ask and understand

-   Retrieve relevant passages from uploaded papers.
-   Provide the passages and source metadata to the LLM.
-   Generate an answer with citations.
-   Support explanations of objectives, methodologies and major
    findings.

### 7.3 Compare papers

-   Retrieve relevant passages from each selected paper.
-   Compare the papers' content.
-   Consider similarity, claims and citations.
-   Present the comparison to the user.

### 7.4 Search and verify

-   Request external scholarly search through MCP.
-   Search arXiv, PubMed or Semantic Scholar as appropriate.
-   Retrieve matching publications or metadata.
-   Use reference verification for supplied citations.
-   Present the results to the user.

## 8. Team responsibilities

  -----------------------------------------------------------------------
  Team member                         Responsibility in the presentation
  ----------------------------------- -----------------------------------
  Sudharsan                           Frontend owner --- React.js

  Arjun                               Backend owner --- Python / FastAPI
                                      and LLM workflow

  Monika                              RAG owner --- PDF processing,
                                      embeddings and ChromaDB

  Shirenitha                          MCP owner --- scholarly search
                                      integrations and MCP server
  -----------------------------------------------------------------------

These are the ownership areas stated in the presentation.

## 9. Repository layout

Suggested layout only; replace it with the actual structure used by the
implementation.

``` text
AI-Research-Paper-Assistant/
├── frontend/
│   ├── src/
│   └── package.json
├── backend/
│   ├── app/
│   └── requirements.txt
├── mcp-server/
│   └── ...
├── docs/
│   └── PROJECT_DOCUMENTATION.md
├── README.md
└── .gitignore
```

## 10. Configuration and execution details to add

The presentation does not specify the exact commands or configuration
required to run the implementation. Complete this section after
inspecting the actual source code.

Recommended information to document:

-   Supported Python version.
-   Supported Node.js version.
-   Frontend dependency installation and start commands.
-   Backend dependency installation and start commands.
-   MCP server start command.
-   LLM provider and model configuration.
-   Embedding model configuration.
-   Required API keys and environment variables.
-   ChromaDB persistence location and initialization.
-   Backend API endpoints and request/response formats.

Do not commit `.env` files, API keys, access tokens, or other
credentials to GitHub. Provide a `.env.example` containing variable
names and placeholder values instead.

## 11. Limitations of this document

This documentation is based on the project presentation. It describes
the proposed architecture, named technologies, tools, workflows, and
team responsibilities. It does not establish that every feature is
implemented, tested, or production-ready.

The presentation does not provide:

-   Source-code implementation details.
-   Exact API endpoint definitions.
-   MCP tool input/output schemas.
-   Dependency versions or installation commands.
-   Authentication, authorization, or deployment design.
-   Test results or performance measurements.

Update this document as the implementation evolves so that the GitHub
repository remains an accurate description of the working software.
