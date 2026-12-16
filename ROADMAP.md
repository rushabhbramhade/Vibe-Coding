# Vibe Coding Roadmap

This is the detailed version of the roadmap in the [main README](README.md). It moves from software foundations to advanced AI-assisted software engineering. I will progress in order and revisit earlier stages whenever a project needs them.

**How to use this roadmap**

- Work through one stage at a time.
- Check off a topic only after I can explain it and demonstrate it with working code or a small project.
- Keep notes in the matching stage folder and record progress in the [learning log](LEARNING-LOG.md).
- Use the [reusable prompts](PROMPTS/README.md) for planning, implementation, debugging, and review.
- A stage is done when its milestone is met, not when its checkboxes are read.

**Progress key:** `Not started` → `Learning` → `Practicing` → `Completed`. The full definitions are in the [main README](README.md#progress-rules).

## Roadmap stages

| Stage | Focus | Status |
|---|---|---|
| [0](#stage-0--software-engineering-foundations) | Software engineering foundations | Learning |
| [1](#stage-1--product-thinking-and-requirements-engineering) | Product thinking and requirements | Not started |
| [2](#stage-2--prompt-and-context-engineering) | Prompt and context engineering | Not started |
| [3](#stage-3--ai-coding-tools-and-agentic-ides) | AI coding tools and agentic IDEs | Not started |
| [4](#stage-4--software-architecture-and-spec-driven-development) | Architecture and spec-driven development | Not started |
| [5](#stage-5--frontend-development) | Frontend development | Not started |
| [6](#stage-6--backend-and-database-engineering) | Backend and database engineering | Not started |
| [7](#stage-7--ai-application-development-and-llm-integration) | AI applications and LLM integration | Not started |
| [8](#stage-8--ai-agents-and-automation) | AI agents and automation | Not started |
| [9](#stage-9--code-quality-testing-and-verification) | Code quality, testing, and verification | Not started |
| [10](#stage-10--security-privacy-and-reliability) | Security, privacy, and reliability | Not started |
| [11](#stage-11--devops-cloud-and-production-deployment) | DevOps, cloud, and deployment | Not started |
| [12](#stage-12--advanced-ai-software-engineering-and-maintenance) | Advanced engineering and maintenance | Not started |

---

## Stage 0 — Software Engineering Foundations

[Stage folder](00-foundations/README.md) · [Python area](00-foundations/python/README.md)

**Goal:** Understand the basic building blocks of software and become comfortable with the tools I will use every day.

**Topics**

- [ ] **Programming:** Python, JavaScript basics, TypeScript basics, variables, data types, conditions, loops, functions, classes, objects, collections, async programming, exceptions, modules, packages, debugging, stack traces.
- [ ] **Web fundamentals:** HTML, CSS, JavaScript ES6+, TypeScript, HTTP/HTTPS, JSON, REST APIs, client-server architecture, browser and server basics.
- [ ] **Developer tools:** terminal, shell commands, VS Code, Git, GitHub, branches, commits, pull requests, npm/pnpm, environment variables, Linux fundamentals.

**Current Python checklist**

Follow the ordered checklist in the [Python learning area](00-foundations/python/README.md). It starts with installing Python and ends with small mini-projects.

**Practice**

- Run Python scripts and use the REPL.
- Complete small exercises for each Python topic.
- Make Git commits for each finished exercise or note page.
- Build one or two small Python mini-projects.

**Milestone:** Run a project locally, understand its structure, modify the code, debug it, and publish changes to GitHub.

**Status:** Learning

---

## Stage 1 — Product Thinking and Requirements Engineering

[Stage folder](01-product-and-requirements/README.md)

**Goal:** Turn a vague idea into clear, testable requirements before writing code.

**Topics**

- [ ] Problem identification and user research
- [ ] User personas, user stories, and use cases
- [ ] Product Requirements Document (PRD)
- [ ] Functional and non-functional requirements
- [ ] MVP planning and feature prioritization
- [ ] Acceptance criteria
- [ ] User journeys and wireframes
- [ ] Product roadmap and technical feasibility

**Documents to practice:** `PRD.md`, `REQUIREMENTS.md`, `USER-STORIES.md`, `SCOPE.md`, `ACCEPTANCE-CRITERIA.md`.

**Practice**

- Write one PRD for a small project idea.
- Write user stories with clear acceptance criteria.
- List what is out of scope for the first version.

**Milestone:** Turn an idea into a clear PRD with testable acceptance criteria.

**Status:** Not started

---

## Stage 2 — Prompt and Context Engineering

[Stage folder](02-prompt-and-context-engineering/README.md)

**Goal:** Give AI tools the right instructions and the right context, and nothing more.

**Topics**

- [ ] Role, instruction, zero-shot, and few-shot prompting
- [ ] Structured and constraint-based prompts
- [ ] Task decomposition and prompt chaining
- [ ] Reusable prompt templates and prompt libraries
- [ ] Context windows, token limits, and context selection
- [ ] Codebase mapping and repository understanding
- [ ] Project instructions and documentation-driven context
- [ ] Managing long-running sessions and avoiding irrelevant context
- [ ] Planning, research, implementation, debugging, testing, and review prompts

**Practice**

- Use the prompts in [PROMPTS](PROMPTS/README.md) and improve them after each use.
- Write a project-specific `AGENTS.md` for a real project.
- Split one large task into small prompts with clear outputs.

**Milestone:** Complete a small feature using prompts I wrote and can explain.

**Status:** Not started

---

## Stage 3 — AI Coding Tools and Agentic IDEs

[Stage folder](03-ai-coding-tools/README.md)

**Goal:** Use AI coding tools deliberately, with review and verification instead of blind acceptance.

**Topics**

- [ ] IDE assistants: Cursor, Windsurf, GitHub Copilot
- [ ] Terminal coding agents: Claude Code, OpenCode, OpenAI Codex, Gemini CLI
- [ ] AI app builders: Lovable, Bolt, Replit, v0
- [ ] Chat, edit, autocomplete, plan, and agent modes
- [ ] Codebase indexing and multi-file editing
- [ ] Terminal execution, diffs, checkpoints, and rollback
- [ ] Model selection, project rules, permissions, and MCP integrations

**Practice**

- Pick one primary AI coding agent and learn its plan, edit, and review workflow.
- Review every diff before accepting it.
- Practice rolling back a bad change.

**Milestone:** Build and modify a small application with one primary AI coding agent, reviewing every important change.

**Status:** Not started

---

## Stage 4 — Software Architecture and Spec-Driven Development

[Stage folder](04-architecture-and-specs/README.md)

**Goal:** Describe a system clearly enough that an AI agent can implement one small piece of it.

**Topics**

- [ ] Monolithic and modular architecture
- [ ] Microservices and event-driven architecture fundamentals
- [ ] Frontend, backend, API, database, and authentication architecture
- [ ] Scalability fundamentals
- [ ] Convert an idea into a PRD, technical specification, architecture, and implementation tasks
- [ ] Convert tasks into code, tests, and verification steps
- [ ] Architecture Decision Records (ADRs)

**Documents to practice:** `SYSTEM-DESIGN.md`, `ARCHITECTURE.md`, `DATABASE-SCHEMA.md`, `API-DOCUMENTATION.md`, `TECH-STACK.md`, `IMPLEMENTATION-PLAN.md`.

**Practice**

- Write an architecture note for one small app.
- Break a feature into implementation tasks small enough for one prompt each.
- Record one meaningful decision as an ADR.

**Milestone:** Give an AI agent a small, complete feature specification and verify the implementation against it.

**Status:** Not started

---

## Stage 5 — Frontend Development

[Stage folder](05-frontend/README.md)

**Goal:** Build responsive, accessible interfaces and connect them to real APIs.

**Topics**

- [ ] HTML, CSS, JavaScript, and TypeScript
- [ ] React and Next.js fundamentals
- [ ] Components, reusable UI, responsive design, and design systems
- [ ] State management, routing, forms, and validation
- [ ] API integration, loading states, and error states
- [ ] Accessibility and UI consistency
- [ ] Tailwind CSS, shadcn/ui, Material UI, Framer Motion, and Figma
- [ ] Client-side rendering, server-side rendering, and static generation
- [ ] Frontend performance, SEO, component tests, and visual regression tests

**Practice**

- Build a small page from a wireframe.
- Add loading, empty, and error states to every data view.
- Check keyboard navigation and basic accessibility.

**Milestone:** Build a responsive dashboard with forms, authentication, and API integration.

**Status:** Not started

---

## Stage 6 — Backend and Database Engineering

[Stage folder](06-backend-and-databases/README.md)

**Goal:** Build secure APIs and design databases that hold up over time.

**Topics**

- [ ] Python FastAPI and Node.js with Express or NestJS
- [ ] REST API design, versioning, and request validation
- [ ] Authentication, authorization, JWT, sessions, and role-based access
- [ ] File uploads, webhooks, background jobs, and rate limiting
- [ ] PostgreSQL, SQL, relational schema design, and relationships
- [ ] Indexes, migrations, transactions, and query optimization
- [ ] Redis, caching, and connection pooling
- [ ] Message queues, event processing, idempotency, and pagination
- [ ] Distributed systems fundamentals, backups, and recovery

**Practice**

- Build a small CRUD API with validation and clear error responses.
- Design a relational schema and write the migrations.
- Add authentication and role checks to one endpoint.

**Milestone:** Build a full-stack application with user authentication, roles, a database, and REST APIs.

**Status:** Not started

---

## Stage 7 — AI Application Development and LLM Integration

[Stage folder](07-llm-applications/README.md)

**Goal:** Build applications that use language models reliably and measure their quality.

**Topics**

- [ ] LLMs, tokens, context windows, and model selection
- [ ] Model APIs, generation settings, structured outputs, and streaming
- [ ] OpenAI, Anthropic, and Gemini API integration
- [ ] Prompt management, fallback strategies, token and cost tracking
- [ ] Embeddings and vector databases
- [ ] Retrieval-Augmented Generation (RAG)
- [ ] Document parsing, chunking, semantic search, and hybrid search
- [ ] Reranking, knowledge bases, hallucination reduction, and AI evaluation

**Practice**

- Call one model API with structured output.
- Build a small RAG pipeline over a few documents.
- Create a small evaluation set and record results.

**Milestone:** Build an AI assistant that answers questions using relevant source documents.

**Status:** Not started

---

## Stage 8 — AI Agents and Automation

[Stage folder](08-ai-agents-and-automation/README.md)

**Goal:** Build agents that use approved tools, stay inside their permissions, and report what they did.

**Topics**

- [ ] Agent concepts, planning, execution loops, and task decomposition
- [ ] Tool/function calling, state, memory, and human approval
- [ ] LangGraph, LangChain, LlamaIndex, CrewAI, and Microsoft Agent Framework
- [ ] Model Context Protocol (MCP): clients, servers, and tools
- [ ] External APIs, database, file, and browser tools
- [ ] Reusable agent skills and workflows
- [ ] Orchestration, subagents, and multi-agent systems
- [ ] Parallel execution, context sharing, retries, and recovery
- [ ] Permissions, sandboxing, evaluation, and tracing

**Practice**

- Build one tool and connect it to an agent.
- Add a human approval step before a sensitive action.
- Log every tool call and its result.

**Milestone:** Build a single agent that uses approved tools, completes a bounded task, and reports what it did.

**Status:** Not started

---

## Stage 9 — Code Quality, Testing, and Verification

[Stage folder](09-testing-and-code-quality/README.md)

**Goal:** Make correctness verifiable and review AI-generated changes properly.

**Topics**

- [ ] Code reviews, clean code, design patterns, and refactoring
- [ ] SOLID principles, dependency management, and technical debt
- [ ] Static analysis and formatting
- [ ] Unit, integration, end-to-end, API, and database testing
- [ ] Browser automation, UI, regression, performance, and accessibility testing
- [ ] Tools: Pytest, Jest, Vitest, Playwright, Postman, ESLint, Prettier
- [ ] Review AI-generated diffs, dependencies, database changes, and edge cases
- [ ] Verify error handling and independently retest AI-generated fixes

**Practice**

- Add tests before or alongside each feature.
- Reproduce each bug with a failing test before fixing it.
- Review a generated diff for edge cases and unnecessary changes.

**Milestone:** Give each feature acceptance criteria and a repeatable verification process.

**Status:** Not started

---

## Stage 10 — Security, Privacy, and Reliability

[Stage folder](10-security-and-reliability/README.md)

**Goal:** Find and fix the common ways applications and AI tools expose data or break.

**Topics**

- [ ] OWASP Top 10 and common web vulnerabilities
- [ ] SQL injection, XSS, CSRF, and SSRF
- [ ] Authentication, authorization, and API security
- [ ] Dependency scanning and secrets management
- [ ] Prompt injection and untrusted input handling
- [ ] Data leakage prevention and agent permission boundaries
- [ ] Tool restrictions and human approval for sensitive actions
- [ ] Privacy, consent, encryption, and access control
- [ ] Audit logs, backups, disaster recovery, and service reliability

**Practice**

- Review one project against the OWASP Top 10.
- Scan dependencies and check that no secrets are committed.
- Write a threat note for a feature that accepts untrusted input.

**Milestone:** Complete a security review before exposing an application to real users.

**Status:** Not started

---

## Stage 11 — DevOps, Cloud, and Production Deployment

[Stage folder](11-devops-and-deployment/README.md)

**Goal:** Ship applications with automated checks, monitoring, and a way back if something breaks.

**Topics**

- [ ] Linux, Docker, and Docker Compose
- [ ] Nginx and environment configuration
- [ ] Cloud fundamentals: AWS, Azure, or Google Cloud
- [ ] Deployment platforms: Vercel, Render, or Railway
- [ ] GitHub Actions and CI/CD pipelines
- [ ] Automated tests, builds, and deployments
- [ ] Staging, production, and rollback strategies
- [ ] Logs, metrics, tracing, OpenTelemetry, and Sentry
- [ ] Uptime monitoring, alerting, and performance monitoring
- [ ] Domains, DNS, HTTPS, CDN, caching, and load balancing
- [ ] Scaling, cost optimization, backups, and recovery

**Practice**

- Containerize one small app.
- Add a CI workflow that runs tests on every push.
- Deploy to a staging environment and document the rollback steps.

**Milestone:** Deploy an application with automated checks, monitoring, and a rollback plan.

**Status:** Not started

---

## Stage 12 — Advanced AI Software Engineering and Maintenance

[Stage folder](12-advanced-engineering-and-maintenance/README.md)

**Goal:** Work safely in existing codebases and keep software healthy over time.

**Topics**

- [ ] Understand and navigate large codebases
- [ ] Modify legacy code safely
- [ ] Autonomous coding workflows and parallel agents
- [ ] Repository-wide refactoring and AI-assisted code review
- [ ] Automated documentation
- [ ] Architecture, performance, database, and infrastructure optimization
- [ ] Production debugging and incident investigation
- [ ] Dependency, version, and release management
- [ ] User feedback and product analytics
- [ ] AI, cloud, and infrastructure cost optimization

**Practice**

- Read and map an unfamiliar repository before changing it.
- Refactor a small area with tests protecting the existing behavior.
- Write an incident note after debugging a real failure.

**Milestone:** Maintain an existing application, ship features safely, and improve it without breaking existing behavior.

**Status:** Not started

---

[Back to main README](README.md) · [Learning log](LEARNING-LOG.md) · [Resources](RESOURCES.md) · [Python area](00-foundations/python/README.md)
