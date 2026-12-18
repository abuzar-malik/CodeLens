# CodeLens-AI

Multi-language AI Code Review System that performs non-executing static analysis and generates developer-friendly explanations, fix suggestions, and improved code examples.

> **Phase 1 Scope:** Starting with the **Java** analysis module first, built on a modular analyzer abstraction so additional languages (Python, JavaScript, C/C++, TypeScript, Go, PHP, C#, Ruby, Kotlin) can be added incrementally.

> **Security & AI Notice:** Submitted code is never executed. Do not paste passwords, API keys, or proprietary company code. AI-generated explanations and fixes are suggestions only and should not be treated as a guarantee of correctness.

## Tech Stack

- **Frontend:** React + Tailwind CSS
- **Backend:** ASP.NET Core + Entity Framework Core
- **Database:** Microsoft SQL Server (MSSQL)
- **Static Analysis:** Semgrep + Java-specific tools (PMD / Checkstyle / SpotBugs configs)
- **AI Layer:** OpenAI Responses API with Structured Outputs (fixed JSON schema)
- **Testing & CI/CD:** xUnit, Postman, GitHub Actions

## Planned API Endpoints

- `GET /api/languages` — List supported programming languages (Phase 1: Java)
- `POST /api/reviews` — Submit code for static analysis and AI review
- `GET /api/reviews/{id}` — Retrieve a saved review report
- `DELETE /api/reviews/{id}` — Delete a saved review

## Folder Structure

```text
CodeLens-AI/
├── .github/
│   └── workflows/                    # GitHub Actions CI/CD workflows
├── analyzers/
│   ├── configs/
│   │   └── java/                     # Java-specific static tool configs (e.g., PMD, Checkstyle)
│   └── semgrep/                      # Shared & Java Semgrep rules
│       ├── common/
│       └── java/
├── backend/
│   ├── src/
│   │   ├── CodeLensAI.Api/           # ASP.NET Core controllers, DTOs, middleware
│   │   ├── CodeLensAI.Application/   # Orchestration, input validation, unified issue models
│   │   ├── CodeLensAI.Domain/        # Core entities and enums
│   │   ├── CodeLensAI.Infrastructure/# EF Core (MSSQL), OpenAI Responses API, CLI runner
│   │   └── CodeLensAI.Analyzers/     # Abstractions, Common parser, and Java module (extensible)
│   └── tests/
│       ├── CodeLensAI.UnitTests/     # xUnit unit tests (analyzers, services, AI schemas)
│       └── CodeLensAI.IntegrationTests/ # xUnit API and persistence integration tests
├── database/
│   ├── scripts/                      # MSSQL setup/helper scripts
│   └── seeds/                        # Initial seed data (Java language metadata)
├── docs/                             # Architecture, API spec, and adding-a-language guide
├── frontend/
│   ├── public/                       # Static public assets
│   └── src/
│       ├── api/                      # HTTP clients for /api/languages and /api/reviews
│       ├── components/               # UI components (editor, review report, history, warnings)
│       ├── hooks/                    # Custom React hooks
│       ├── pages/                    # Page views (workspace, report, history)
│       ├── styles/                   # Tailwind CSS entry and styles
│       ├── types/                    # Frontend data models matching backend DTOs
│       └── utils/                    # Severity helpers and formatting utilities
├── postman/                          # Postman collections and environment files
├── .env.example                      # Environment variable template
├── .gitignore                        # Git ignore rules for .NET, Node, and secrets
└── README.md                         # Project documentation
```
