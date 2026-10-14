# AI Startup Idea Validator

**An Agentic AI System for Intelligent Startup Idea Validation**

Developed as part of the **Infosys Springboard Virtual Internship 7.0** project, AI Startup Idea Validator is an AI-powered application that helps evaluate startup ideas through market research, competitor analysis, SWOT and risk assessment, MVP recommendations, and go-to-market planning.

The application uses a multi-agent workflow to organize research and analysis into a structured validation report, with a conversational AI Advisor for follow-up questions.

## Table of Contents

- [Overview](#overview)
- [Application Preview](#application-preview)
- [Key Features](#key-features)
- [Agentic AI Workflow](#agentic-ai-workflow)
- [Technology Stack](#technology-stack)
- [Technical Contributions](#technical-contributions)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Running the Application](#running-the-application)
- [API Endpoints](#api-endpoints)
- [Testing and Evaluation](#testing-and-evaluation)
- [Environment Variables](#environment-variables)
- [License](#license)

## Overview

Evaluating a startup idea requires understanding its target market, competitors, business risks, product requirements, and launch strategy. Gathering these insights manually can be time-consuming and requires information from multiple sources.

AI Startup Idea Validator brings these activities together in one application. It uses specialized AI agents to analyze different aspects of a startup idea and combines their outputs into a structured report.

### Project Objectives

- Analyze startup ideas using AI-assisted research and reasoning.
- Gather relevant market information and identify potential competitors.
- Evaluate business strengths, weaknesses, opportunities, and risks.
- Recommend an initial Minimum Viable Product (MVP) and a go-to-market strategy.
- Generate a consolidated validation report with PDF export support.
- Provide a conversational interface for startup-related follow-up questions.
- Support workflow monitoring, validation checks, and AI evaluation.

## Application Preview

### 1. Home Page

The main interface introduces the startup validation workflow and provides access to the idea validation process.

![AI Startup Idea Validator Home Page](assets/home-page.png)

### 2. Validation Report

The report interface presents the validation score, competitor and risk summaries, executive summary, and detailed analysis sections.

![Startup Validation Report](assets/validation-report.png)

### 3. Agent Workflow Progress

This screenshot illustrates the agent execution and progress through the startup validation workflow.

![Multi-Agent Workflow Progress](assets/agent-workflow.png)

### 4. AI Advisor

The conversational AI Advisor allows users to ask follow-up questions and explore insights related to their startup idea.

![AI Advisor Interface](assets/ai-advisor.png)

## Key Features

### Multi-Agent Startup Validation

Specialized agents handle individual analysis tasks, helping organize the overall validation process into focused stages.

### Market Research

Collects relevant market information and research context to support the evaluation of a startup idea.

### Competitor Analysis

Identifies potential competitors and examines their positioning, strengths, and weaknesses.

### SWOT and Risk Assessment

Evaluates business strengths, weaknesses, opportunities, threats, and potential execution risks.

### MVP Recommendations

Suggests an initial product scope and features that can help guide early development.

### Go-to-Market Strategy

Provides recommendations related to market positioning, potential channels, and launch planning.

### Consolidated Reports and PDF Generation

Combines agent outputs into a structured validation report and supports PDF generation for sharing or future reference.

### Conversational AI Advisor

Supports follow-up questions and conversational exploration of validation results, with PostgreSQL-backed conversation history integrated into the API.

### Guardrails and Evaluation

Includes report validation checks and DeepEval-related evaluation components to help assess output quality.

### Observability

Includes tracing and metrics components to support workflow monitoring and debugging.

## Agentic AI Workflow

The application organizes validation tasks through specialized agents coordinated by a graph-based workflow.

```mermaid
flowchart TD
    A[Startup Idea Input] --> B[Agent Workflow]
    B --> C[Web Search Agent]
    C --> D[Market Analysis Agent]
    D --> E[Competitor Agent]
    E --> F[SWOT and Risk Agent]
    F --> G[MVP Recommendation Agent]
    G --> H[GTM Strategy Agent]
    H --> I[Report Agent]
    I --> J[Validation Report]
    J --> K[PDF Generation]
    J --> L[Conversational AI Advisor]
```

The workflow is implemented using LangGraph, with supporting components for shared state and context passing. The diagram provides a conceptual overview; exact execution order and dependencies are determined by the implemented graph.

### Agent Responsibilities

| Agent | Responsibility |
|---|---|
| Web Search Agent | Retrieves relevant external information for research. |
| Market Analysis Agent | Analyzes market context and opportunity. |
| Competitor Agent | Identifies and evaluates potential competitors. |
| SWOT & Risk Agent | Examines business factors and potential risks. |
| MVP Recommendation Agent | Suggests initial product scope and features. |
| GTM Strategy Agent | Recommends positioning and launch strategies. |
| Report Agent | Consolidates analysis into a structured report. |
| Conversational Advisor | Supports follow-up questions and startup-related guidance. |

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Large Language Models | Google Gemini |
| AI Frameworks | LangChain |
| Agent Orchestration | LangGraph |
| Frontend | Streamlit |
| Backend API | FastAPI |
| Database | PostgreSQL |
| Research and Search | Tavily / DuckDuckGo, depending on configuration |
| Evaluation | DeepEval |
| Observability | Custom tracing and metrics |
| Reports | PDF generation |
| Development Assistance | Claude-assisted frontend development |

## Technical Contributions

The project involved work across the agentic AI workflow, backend components, evaluation, reporting, and application interface.

- **Agent Integration:** Worked on integrating specialized agents into the startup validation workflow.
- **Workflow Engineering:** Contributed to graph-based orchestration and context flow between components.
- **Observability:** Worked on tracing and metrics to improve workflow visibility.
- **Guardrails:** Contributed to validation checks for generated reports and outputs.
- **AI Evaluation:** Worked on DeepEval-related evaluation components and testing.
- **Database Integration:** Contributed to PostgreSQL-backed conversational history and AI Advisor integration.
- **PDF Generation:** Worked on generating downloadable validation reports.
- **Frontend Development:** Contributed to the Streamlit interface, using Claude as a development assistant.

These points describe the areas of contribution; individual ownership should be interpreted according to the work completed by each project member.

## Project Structure

```text
AI-Startup-Idea-Validator/
│
├── agents/
│   ├── __init__.py
│   ├── competitor_agent.py
│   ├── conversational_advisor.py
│   ├── gtm_strategy_agent.py
│   ├── market_analysis_agent.py
│   ├── mvp_recommendation_agent.py
│   ├── report_agent.py
│   ├── swot_risk_agent.py
│   └── web_search_agent.py
│
├── api/
│   ├── __init__.py
│   ├── main.py
│   └── schemas.py
│
├── app/
│   ├── config.py
│   ├── llm.py
│   ├── main.py
│   └── orchestrator.py
│
├── assets/
│   ├── home-page.png
│   ├── validation-report.png
│   ├── agent-workflow.png
│   └── ai-advisor.png
│
├── database/
│   ├── __init__.py
│   ├── db.py
│   └── models.py
│
├── docs/
│   ├── agent_roles.md
│   ├── architecture.md
│   ├── final_report.md
│   └── diagrams/
│       ├── HLD.drawio
│       ├── HLD.png
│       ├── LLD.drawio
│       └── LLD.png
│
├── guardrails/
│   ├── __init__.py
│   ├── report_guard.py
│   └── validators.py
│
├── observability/
│   ├── __init__.py
│   ├── metrics.py
│   └── tracing.py
│
├── pipeline/
│   ├── __init__.py
│   ├── context_passer.py
│   └── graph.py
│
├── prompts/
│   ├── competitor_agent.md
│   ├── conversational_advisor.md
│   ├── gtm_agent.md
│   ├── market_analysis_agent.md
│   ├── mvp_agent.md
│   ├── report_agent.md
│   ├── swot_risk_agent.md
│   ├── system_orchestrator.md
│   └── web_search_agent.md
│
├── reports/
│   └── generated/
│       └── .gitkeep
│
├── state/
│   ├── __init__.py
│   ├── memory.py
│   └── schema.py
│
├── tests/
│   ├── sample_ideas.json
│   ├── test_api.py
│   ├── test_competitor_agent.py
│   ├── test_market_agent.py
│   ├── test_mvp_agent.py
│   ├── test_pipeline_e2e.py
│   ├── test_swot_agent.py
│   ├── test_web_search_agent.py
│   └── evaluation/
│       ├── deepeval_config.py
│       ├── evaluation_dataset.py
│       └── test_validation_report.py
│
├── tools/
│   ├── __init__.py
│   ├── file_tools.py
│   ├── planning_tool.py
│   ├── retrieval_utils.py
│   └── web_search_tool.py
│
├── ui/
│   ├── streamlit_app.py
│   └── components/
│       ├── __init__.py
│       ├── advisor_page.py
│       ├── ai_advisor_widget.py
│       ├── deepeval_evaluation.py
│       ├── idea_input.py
│       ├── pdf_generator.py
│       ├── processing_page.py
│       └── report_viewer.py
│
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
├── research.md
└── structure.txt
```

**Note:** The `assets/` directory and screenshot filenames above are intended for the README preview. Create the directory and upload the four images with these exact names. The remaining structure follows the project tree provided during development.

## Installation and Setup

### Prerequisites

- Python 3.11 or a compatible Python version.
- Git.
- Google Gemini API key.
- Optional external search API credentials, depending on the configured search provider.
- PostgreSQL, if using the database-backed conversation history features.

### 1. Clone the Repository

Replace the placeholder URL with your fork's GitHub URL.

```bash
git clone <your-repository-url>
cd <repository-folder>
```

### 2. Create a Virtual Environment

**Windows PowerShell**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a local `.env` file from the example configuration:

```powershell
Copy-Item .env.example .env
```

Open `.env` and configure the required API keys and settings before running the application.

Refer to [Environment Variables](#environment-variables) for the main configuration options.

## Running the Application

### Start the Streamlit Interface

From the project root, with the virtual environment activated:

```bash
python -m streamlit run .\ui\streamlit_app.py
```

Streamlit will display a local URL in the terminal, typically:

`http://localhost:8501`

### Start the FastAPI Service

Open another terminal in the project root, activate the virtual environment, and run:

```bash
uvicorn api.main:app --reload
```

The API documentation is available at:

`http://127.0.0.1:8000/docs`

The Streamlit interface and FastAPI service are separate processes. Start the API service when using features that depend on its endpoints, such as the API-backed AI Advisor and conversation history.

## API Endpoints

The application includes the following API routes:

| Endpoint | Purpose |
|---|---|
| `GET /health` | Checks API health and, where configured, database connectivity. |
| `POST /validate` | Accepts a startup validation request. |
| `POST /chat` | Handles AI Advisor conversations. |
| `GET /chat/history/{conversation_id}` | Retrieves conversation history for a conversation ID. |

Use the interactive API documentation at `/docs` to inspect request schemas and test available endpoints.

## Testing and Evaluation

The repository contains tests for individual agents, API functionality, end-to-end pipeline execution, and report evaluation.

Run the test suite from the project root:

```bash
python -m pytest
```

For a more focused run:

```bash
python -m pytest tests/test_api.py
python -m pytest tests/test_pipeline_e2e.py
```

DeepEval-related tests and evaluation configuration are located in `tests/evaluation/`. Run them according to the project's installed dependencies and evaluation configuration.

Some tests may require API keys, a configured database, or external service access.

## Environment Variables

The following variables are used by the project configuration. Actual requirements depend on the code path and enabled integrations.

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEYS` | Gemini API key or keys for model access and key rotation. |
| `GEMINI_API_KEY` | Alternative single-key setting accepted by the model configuration. |
| `STARTUP_VALIDATOR_MODEL` | Configures the startup validation model. |
| `SEARCH_ENGINE` | Selects the configured search provider. |
| `MAX_RESULTS` | Sets the maximum number of search results. |
| `LOG_LEVEL` | Configures logging verbosity. |
| `DEEPEVAL_GEMINI_API_KEY` | Optional separate key for DeepEval-related evaluation. |
| `DATABASE_URL` | PostgreSQL connection string for database-backed functionality. |
| `API_BASE_URL` | Base URL used by the Streamlit AI Advisor to reach the FastAPI service. |

## Future Scope

- Cloud deployment and improved scalability.
- Expansion across industries and global markets.
- SaaS model for startups and entrepreneurs.
- Enhanced reliability through continuous AI improvements.

## Author

**Sharayu S. Kadu**
