# Vibe Coding — My Learning Journey

> A hands-on learning repository where I document how I use AI tools to plan, build, test, secure, deploy, and maintain real software projects.

This is my learning journey in AI-assisted software development, covering prompt engineering, context engineering, AI coding agents, development workflows, code debugging, testing, and building real-world projects with AI tools.

I'm learning Vibe Coding step by step. My goal is not just to generate code with AI, but to understand the software being built, give AI clear instructions, review its output, and verify that the result works.

**Current focus:** Python fundamentals and developer foundations.

---

## Learning approach

For every topic, I aim to follow this cycle:

1. **Learn** the concept from reliable documentation or a course.
2. **Understand** it by writing notes in my own words.
3. **Practice** with small exercises and code examples.
4. **Build** a small feature or project using the concept.
5. **Verify** the result by running, testing, and reviewing the code.
6. **Reflect** on what I learned, what went wrong, and what I need to improve.

I will only mark a topic as complete when I can explain it and use it without blindly depending on AI-generated code.

## Quick links

- [Detailed roadmap](ROADMAP.md)
- [Learning log](LEARNING-LOG.md)
- [Resources](RESOURCES.md)
- [Reusable prompts](PROMPTS/README.md)
- [Python learning area](00-foundations/python/README.md)
- [Projects index](projects/README.md)

## Roadmap

The roadmap moves from software foundations to advanced AI-assisted software engineering. I will progress in order, while revisiting earlier topics whenever a project requires them.

### Stage 0 — Software Engineering Foundations

- [ ] **Programming:** Python, JavaScript basics, TypeScript basics, variables, data types, conditions, loops, functions, classes, objects, collections, async programming, exceptions, modules, packages, debugging, stack traces.
- [ ] **Web fundamentals:** HTML, CSS, JavaScript ES6+, TypeScript, HTTP/HTTPS, JSON, REST APIs, client-server architecture, browser and server basics.
- [ ] **Developer tools:** terminal, shell commands, VS Code, Git, GitHub, branches, commits, pull requests, npm/pnpm, environment variables, Linux fundamentals.

**Current learning focus — Python**

- [ ] Python installation and interpreter
- [ ] Syntax, indentation, comments
- [ ] Variables and data types
- [ ] Operators and expressions
- [ ] Strings and string methods
- [ ] Conditional statements
- [ ] `for` and `while` loops
- [ ] Lists, tuples, sets, and dictionaries
- [ ] Functions, parameters, return values, and scope
- [ ] Modules, packages, and imports
- [ ] File handling
- [ ] Exceptions and error handling
- [ ] Object-oriented programming
- [ ] Virtual environments and `pip`
- [ ] Debugging and writing clean code
- [ ] Small Python practice projects

**Stage 0 milestone:** Run a project locally, understand its structure, modify the code, debug it, and publish changes to GitHub.

### Stage 1 — Product Thinking and Requirements Engineering

- [ ] Problem identification and user research
- [ ] User personas, user stories, and use cases
- [ ] Product Requirements Document (PRD)
- [ ] Functional and non-functional requirements
- [ ] MVP planning and feature prioritization
- [ ] Acceptance criteria
- [ ] User journeys and wireframes
- [ ] Product roadmap and technical feasibility

**Documents to practice:** `PRD.md`, `REQUIREMENTS.md`, `USER-STORIES.md`, `SCOPE.md`, `ACCEPTANCE-CRITERIA.md`.

**Milestone:** Turn an idea into a clear PRD with testable acceptance criteria.

### Stage 2 — Prompt and Context Engineering

- [ ] Role, instruction, zero-shot, and few-shot prompting
- [ ] Structured and constraint-based prompts
- [ ] Task decomposition and prompt chaining
- [ ] Reusable prompt templates and prompt libraries
- [ ] Context windows, token limits, and context selection
- [ ] Codebase mapping and repository understanding
- [ ] Project instructions and documentation-driven context
- [ ] Managing long-running sessions and avoiding irrelevant context
- [ ] Planning, research, implementation, debugging, testing, and review prompts

**Practical output:** Maintain project-specific instructions such as `AGENTS.md` and reusable prompts.

### Stage 3 — AI Coding Tools and Agentic IDEs

- [ ] IDE assistants: Cursor, Windsurf, GitHub Copilot
- [ ] Terminal coding agents: Claude Code, OpenCode, OpenAI Codex, Gemini CLI
- [ ] AI app builders: Lovable, Bolt, Replit, v0
- [ ] Chat, edit, autocomplete, plan, and agent modes
- [ ] Codebase indexing and multi-file editing
- [ ] Terminal execution, diffs, checkpoints, and rollback
- [ ] Model selection, project rules, permissions, and MCP integrations

**Milestone:** Build and modify a small application with one primary AI coding agent, reviewing every important change.

### Stage 4 — Software Architecture and Spec-Driven Development

- [ ] Monolithic and modular architecture
- [ ] Microservices and event-driven architecture fundamentals
- [ ] Frontend, backend, API, database, and authentication architecture
- [ ] Scalability fundamentals
- [ ] Convert an idea into a PRD, technical specification, architecture, and implementation tasks
- [ ] Convert tasks into code, tests, and verification steps
- [ ] Architecture Decision Records (ADRs)

**Documents to practice:** `SYSTEM-DESIGN.md`, `ARCHITECTURE.md`, `DATABASE-SCHEMA.md`, `API-DOCUMENTATION.md`, `TECH-STACK.md`, `IMPLEMENTATION-PLAN.md`.

**Milestone:** Give an AI agent a small, complete feature specification and verify the implementation against it.

### Stage 5 — Frontend Development

- [ ] HTML, CSS, JavaScript, and TypeScript
- [ ] React and Next.js fundamentals
- [ ] Components, reusable UI, responsive design, and design systems
- [ ] State management, routing, forms, and validation
- [ ] API integration, loading states, and error states
- [ ] Accessibility and UI consistency
- [ ] Tailwind CSS, shadcn/ui, Material UI, Framer Motion, and Figma
- [ ] Client-side rendering, server-side rendering, and static generation
- [ ] Frontend performance, SEO, component tests, and visual regression tests

**Milestone:** Build a responsive dashboard with forms, authentication, and API integration.

### Stage 6 — Backend and Database Engineering

- [ ] Python FastAPI and Node.js with Express or NestJS
- [ ] REST API design, versioning, and request validation
- [ ] Authentication, authorization, JWT, sessions, and role-based access
- [ ] File uploads, webhooks, background jobs, and rate limiting
- [ ] PostgreSQL, SQL, relational schema design, and relationships
- [ ] Indexes, migrations, transactions, and query optimization
- [ ] Redis, caching, and connection pooling
- [ ] Message queues, event processing, idempotency, and pagination
- [ ] Distributed systems fundamentals, backups, and recovery

**Milestone:** Build a full-stack application with user authentication, roles, a database, and REST APIs.

### Stage 7 — AI Application Development and LLM Integration

- [ ] LLMs, tokens, context windows, and model selection
- [ ] Model APIs, generation settings, structured outputs, and streaming
- [ ] OpenAI, Anthropic, and Gemini API integration
- [ ] Prompt management, fallback strategies, token and cost tracking
- [ ] Embeddings and vector databases
- [ ] Retrieval-Augmented Generation (RAG)
- [ ] Document parsing, chunking, semantic search, and hybrid search
- [ ] Reranking, knowledge bases, hallucination reduction, and AI evaluation

**Milestone:** Build an AI assistant that answers questions using relevant source documents.

### Stage 8 — AI Agents and Automation

- [ ] Agent concepts, planning, execution loops, and task decomposition
- [ ] Tool/function calling, state, memory, and human approval
- [ ] LangGraph, LangChain, LlamaIndex, CrewAI, and Microsoft Agent Framework
- [ ] Model Context Protocol (MCP): clients, servers, and tools
- [ ] External APIs, database, file, and browser tools
- [ ] Reusable agent skills and workflows
- [ ] Orchestration, subagents, and multi-agent systems
- [ ] Parallel execution, context sharing, retries, and recovery
- [ ] Permissions, sandboxing, evaluation, and tracing

**Milestone:** Build a single agent that uses approved tools, completes a bounded task, and reports what it did.

### Stage 9 — Code Quality, Testing, and Verification

- [ ] Code reviews, clean code, design patterns, and refactoring
- [ ] SOLID principles, dependency management, and technical debt
- [ ] Static analysis and formatting
- [ ] Unit, integration, end-to-end, API, and database testing
- [ ] Browser automation, UI, regression, performance, and accessibility testing
- [ ] Tools: Pytest, Jest, Vitest, Playwright, Postman, ESLint, Prettier
- [ ] Review AI-generated diffs, dependencies, database changes, and edge cases
- [ ] Verify error handling and independently retest AI-generated fixes

**Milestone:** Give each feature acceptance criteria and a repeatable verification process.

### Stage 10 — Security, Privacy, and Reliability

- [ ] OWASP Top 10 and common web vulnerabilities
- [ ] SQL injection, XSS, CSRF, and SSRF
- [ ] Authentication, authorization, and API security
- [ ] Dependency scanning and secrets management
- [ ] Prompt injection and untrusted input handling
- [ ] Data leakage prevention and agent permission boundaries
- [ ] Tool restrictions and human approval for sensitive actions
- [ ] Privacy, consent, encryption, and access control
- [ ] Audit logs, backups, disaster recovery, and service reliability

**Milestone:** Complete a security review before exposing an application to real users.

### Stage 11 — DevOps, Cloud, and Production Deployment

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

**Milestone:** Deploy an application with automated checks, monitoring, and a rollback plan.

### Stage 12 — Advanced AI Software Engineering and Maintenance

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

**Milestone:** Maintain an existing application, ship features safely, and improve it without breaking existing behavior.

---

## Project-based learning

I will use projects to apply the concepts instead of only collecting notes.

| Project | What I will practice | Status |
|---|---|---|
| Python mini-projects | Python fundamentals, functions, files, and error handling | Not started |
| AI-built landing page | Prompting, context, frontend, and responsive UI | Not started |
| Full-stack task manager | PRD, architecture, authentication, database, and APIs | Not started |
| AI document assistant | LLM APIs, RAG, embeddings, and evaluation | Not started |
| AI agent system | Tools, MCP, workflows, permissions, and tracing | Not started |
| Production-ready SaaS | Testing, security, Docker, CI/CD, and monitoring | Not started |

I will update each project's own folder with its requirements, implementation notes, screenshots (where useful), tests, and lessons learned.

## Repository structure

```text
Vibe-Coding/
├── README.md
├── ROADMAP.md
├── LEARNING-LOG.md
├── RESOURCES.md
├── PROMPTS/
│   ├── README.md
│   ├── planning.md
│   ├── implementation.md
│   ├── debugging.md
│   └── code-review.md
├── 00-foundations/
│   ├── python/
│   │   ├── README.md
│   │   ├── notes/
│   │   ├── exercises/
│   │   └── mini-projects/
│   ├── web-fundamentals/
│   └── developer-tools/
├── 01-product-and-requirements/
├── 02-prompt-and-context-engineering/
├── 03-ai-coding-tools/
├── 04-architecture-and-specs/
├── 05-frontend/
├── 06-backend-and-databases/
├── 07-llm-applications/
├── 08-ai-agents-and-automation/
├── 09-testing-and-code-quality/
├── 10-security-and-reliability/
├── 11-devops-and-deployment/
├── 12-advanced-engineering-and-maintenance/
└── projects/
    ├── README.md
    ├── 01-python-mini-projects/
    ├── 02-ai-landing-page/
    ├── 03-full-stack-task-manager/
    ├── 04-ai-document-assistant/
    ├── 05-ai-agent-system/
    └── 06-production-saas/
```

## How I document a topic

For each topic, I will try to include:

- **Concept:** What it is, in my own words.
- **Why it matters:** Where and why it is used.
- **How it works:** A simple explanation of the workflow.
- **Syntax or commands:** Important examples.
- **Code examples:** Small examples I have run and understood.
- **Common mistakes:** Errors I faced and how I fixed them.
- **Practice:** Exercises or a small implementation.
- **References:** Official documentation and useful learning resources.
- **Status:** Not started, learning, practicing, or completed.

## Learning log

I will keep a dated record of my progress in `LEARNING-LOG.md`.

```md
## YYYY-MM-DD — Topic

### What I learned
- 

### What I practiced
- 

### Problems I faced
- 

### How I solved them
- 

### Next step
- 
```

## Progress rules

- `Not started` — I have not begun the topic.
- `Learning` — I am studying the concept and taking notes.
- `Practicing` — I am solving exercises or building something with it.
- `Completed` — I can explain it, use it, and demonstrate it with working code or a project.

I will not mark a topic complete just because an AI tool generated the code for me.

## Useful resources

- [roadmap.sh — Vibe Coding](https://roadmap.sh/vibe-coding)
- [Python official tutorial](https://docs.python.org/3/tutorial/)
- [Git documentation](https://git-scm.com/doc)
- [GitHub documentation](https://docs.github.com/)
- [MDN Web Docs](https://developer.mozilla.org/)
- [FastAPI documentation](https://fastapi.tiangolo.com/)
- [React documentation](https://react.dev/)
- [Next.js documentation](https://nextjs.org/docs)
- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [Docker documentation](https://docs.docker.com/)
- [Model Context Protocol documentation](https://modelcontextprotocol.io/)

---

## Goal

Build the skills to turn an idea into a well-designed, tested, secure, deployed, and maintainable software product—with AI as a development partner, not as a replacement for understanding.
