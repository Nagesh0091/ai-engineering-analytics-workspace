# AI Engineering & Analytics Workspace

An AI workspace where one person can work like four technology professionals: **Data Scientist, Data Analyst, Generative AI Engineer and Agentic AI Engineer**. The user gives the direction, the AI brings professional judgment, and the user keeps final control.

> **Status:** 🚧 Under development. Nothing is deployed yet. Version 1 focuses on the Data Scientist environment only.

---

## The core idea

Most AI tools run whatever they are told. This workspace works like an experienced colleague. Before it runs an instruction, it checks the task for hidden problems, explains what it found, and waits for the user to decide.

> **The user decides WHAT to do. The AI helps decide HOW to do it correctly. The user approves every important step.**

### The Run loop

Every request becomes a **Run** made of recorded **Steps**. This is the backbone of the whole platform: it powers approvals, history, replay, live progress and recovery after a failure.

```mermaid
flowchart TD
    A[User gives an instruction] --> B[AI understands the goal]
    B --> C[Risk detectors check the task and the data]
    C --> D[AI explains findings and recommendations]
    D --> E{User decision}
    E -->|Approve| F[Execute in a sandbox]
    E -->|Modify| B
    E -->|Reject| H[Stop and record why]
    F --> G[AI validates the result]
    G --> I[Suggest improvements]
    I --> A
```

### Autonomy levels

The user chooses how much freedom the AI has:

| Level | Behaviour |
|---|---|
| **Manual** | Approval is required for every step. |
| **Guided** | Approval is required for important operations such as training, deleting data and exporting. |
| **Auto** | The AI runs the plan and stops only for risky or irreversible actions. |

### Risk detection is real code, not only prompts

The "hidden problem" checks are tested functions that the AI calls as tools, so every finding can be verified. Planned detectors for Data Science include:

- Data leakage, including target leakage and duplicate rows across train and test
- Wrong train/test splits, including time-ordered data split randomly
- Class imbalance and unsuitable metrics
- Overfitting and underfitting signals
- Missing values, outliers and ID-like columns used as features
- Multicollinearity and constant columns
- Unrealistically high scores that suggest a mistake

---

## Four environments

Each environment follows the same Run loop and shares the same infrastructure.

### 1. Data Scientist (Version 1)
- Data preprocessing and cleaning
- Exploratory data analysis (EDA)
- Feature engineering and selection
- Statistical analysis
- Model selection, training and hyperparameter tuning
- Model evaluation and comparison
- Explainable AI with SHAP
- Automatic notebook and Python script generation
- Model export and deployment help

### 2. Data Analyst (Version 2)
- Excel and CSV analysis
- SQL generation and execution
- Data cleaning and transformation
- KPIs and business metrics
- Pivot tables and summaries
- Interactive dashboards and charts
- Business insights and recommendations
- Automatic Excel and PDF reports

### 3. Generative AI Engineer (Version 3)
- LLM application development
- Prompt engineering and optimization
- Retrieval-Augmented Generation (RAG)
- Document intelligence
- Embeddings and vector search
- AI chatbot development
- Multimodal applications
- Evaluation and fine-tuning workflows

### 4. Agentic AI Engineer (Version 4)
- AI agent development
- Tool calling and function execution
- Multi-agent architectures
- Agent memory and planning
- MCP integration
- Workflow automation
- Human-in-the-loop workflows
- Agent evaluation and monitoring

---

## Architecture

```mermaid
flowchart LR
    U[User] --> W[Web app]
    W -->|REST and live streaming| API[API]
    API --> R[Run engine]
    R --> G[AI core: LangGraph workflows]
    G --> L[LLM providers]
    G --> E[Engines: DS, DA, GenAI, Agentic]
    E --> T[Tools and risk detectors]
    T --> S[Sandbox: isolated code execution]
    R --> DB[(Postgres and pgvector)]
    S --> ST[(File and artifact storage)]
```

### Shared platform components

| Component | Responsibility |
|---|---|
| Web app | Dashboard, workspaces, live progress and approvals |
| API | Authentication, projects, files, runs and streaming |
| Run engine | Runs, steps, approval gates, history, replay and resume |
| AI core | LLM calls, LangGraph workflows, prompts, memory and guardrails |
| Specialist engines | Role-specific workflows, all following one shared interface |
| Risk detectors | Verified checks the AI calls as tools |
| Sandbox | Safe, limited execution of generated code |
| Artifact engine | Notebooks, scripts, reports, models and their versions |
| Background jobs | Long tasks such as training, with progress streaming |

---

## Safety, security and privacy

Running AI-generated code on user data is the riskiest part of this project, so it is designed in from the start:

- **Sandboxed execution.** Generated code never runs on the main server. The sandbox has CPU, memory, time and network limits, and no access to secrets.
- **Per-user isolation.** Row-level security in the database. Users can only reach their own projects and files.
- **Untrusted input.** Uploaded files are validated by type and size. Text inside uploaded documents is treated as data and never as instructions (prompt-injection defence).
- **Secrets.** API keys live only in environment variables and are never committed.
- **Audit log.** Every step, approval and execution is recorded.
- **Limits.** Rate limits, file size limits and a token and cost budget per run.
- **Privacy.** Users can delete their projects and data. Sensitive columns can be flagged before anything is sent to an LLM.

## Quality and evaluation

- Unit and integration tests for the Run engine, tools and detectors
- An **evaluation suite**: datasets with deliberately planted problems (a leaked column, imbalanced classes, a bad split) that measure how many problems the AI finds and how many false alarms it raises
- Structured logging, tracing, and token and cost tracking per run
- Security tests for the sandbox and file handling

---

## Planned technology

| Area | Choice | Notes |
|---|---|---|
| Frontend | React, TypeScript, TanStack Start | Hosted on Cloudflare |
| Backend | Python, FastAPI | Needs a host that can run Python containers |
| AI orchestration | LangGraph | LangChain components only where useful |
| LLMs | Gemini API behind a provider interface | Other models can be added later |
| Data and ML | Pandas, NumPy, SciPy, Scikit-learn, XGBoost, LightGBM, CatBoost, SHAP | |
| Visualization | Plotly | |
| Excel and reports | OpenPyXL, XlsxWriter | |
| Database and auth | Supabase (PostgreSQL, Auth, Row Level Security) | |
| Vector search | pgvector first | Qdrant only if scale requires it |
| File storage | Supabase Storage first | Cloudflare R2 if storage grows |
| Background jobs | To be chosen (for example ARQ or Celery) | |
| Code sandbox | To be chosen (Docker with limits, or a hosted sandbox) | |
| Observability | Structured logging, OpenTelemetry, an LLM tracing tool | |
| Deployment | Cloudflare for the web app, container host for the API | |

*Items marked "to be chosen" will be decided when their milestone starts.*

---

## Roadmap

Each version ends with something that works and can be demonstrated.

### Version 0.1: Foundation
- [ ] Repository, README, `.gitignore` and `.env.example`
- [ ] FastAPI project with configuration, logging and a health route
- [ ] Web app skeleton connected to the API

### Version 0.2: The Run engine
- [ ] Run and Step data models and database tables
- [ ] Approval gate: pause, approve, modify, reject, resume
- [ ] Live step streaming to the web app
- [ ] LLM provider interface with Gemini

### Version 0.3: Accounts, projects and files
- [ ] Authentication and per-user data isolation
- [ ] Projects and dataset upload with validation
- [ ] Automatic data profiling

### Version 0.4: Data Scientist MVP
- [ ] Risk detectors for leakage, imbalance, splits and overfitting
- [ ] User-controlled preprocessing, EDA and model training
- [ ] Evaluation, comparison and SHAP explanations
- [ ] Evaluation suite for the detectors

### Version 0.5: Safe execution and artifacts
- [ ] Sandbox for generated code
- [ ] Background jobs for training
- [ ] Notebook, script and model export with versioning

### Version 0.6: Public demo
- [ ] Interface polish and error handling
- [ ] Security review and tests
- [ ] First deployment

### Version 1.0: Data Scientist environment complete

### Later versions
- [ ] **2.0** Data Analyst environment
- [ ] **3.0** Generative AI Engineer environment (RAG, embeddings, document intelligence)
- [ ] **4.0** Agentic AI Engineer environment (agents, tools, MCP)
- [ ] **5.0** Cross-environment projects, shared memory and deployment workflows

## Out of scope for now
- Replacing human professionals. The workspace assists and the user stays in charge.
- Training very large models. Work is limited to what a single sandbox can handle.
- Mobile apps and real-time multi-user collaboration.

---

## Project structure (planned)

```
ai-engineering-analytics-workspace/
├── README.md
├── .env.example
├── docs/                 # architecture notes and decision records
├── apps/
│   ├── web/              # TanStack Start frontend
│   └── api/              # FastAPI backend
├── packages/
│   └── contracts/        # API contract and generated types
├── infra/                # container and deployment files
└── .github/workflows/    # tests and checks
```

Folders are created when a milestone needs them.

## Getting started
Setup instructions will be added when Version 0.1 runs.

## Deployment
Not deployed yet. A public demo is planned for Version 0.6.

## Author
**Nagesh Agrawal**, Project Mentor and Data Scientist
[LinkedIn](https://www.linkedin.com/in/nagesh-agrawal-3b0922260/) · [GitHub](https://github.com/Nagesh0091)

---

<<<<<<< HEAD
**One platform. Four professional roles. Intelligent execution. Complete user control.**
=======
**One platform. Four professional roles. Intelligent execution. Complete user control.**
>>>>>>> a9210ac52ddbc9a3cd5186947118256eb8996860
