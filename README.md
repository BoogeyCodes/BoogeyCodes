# Hi, I'm Abdul Raheem

**Software Engineer · Backend, Full-Stack & AI coding-agent evaluation · Lahore, Pakistan · Open to freelance and remote work**

I have a vast experience building and operating backend and full-stack systems with C#, .NET,
ASP.NET Core, PostgreSQL and AWS-hosted infrastructure. I design REST APIs, service-layer workflows and
data-access patterns for operationally important software: monitoring systems, simulation platforms,
data pipelines and customer-facing products. I care about correctness, maintainability and release
quality, and I'm comfortable owning a feature from database schema to React component to CI pipeline
to production troubleshooting.

I also build **tooling for evaluating AI coding agents** — reading an agent's run, scoring it on a
quality rubric, comparing runs side by side, and running its code against tests in a sandbox — the
kind of work frontier AI training and evaluation teams do. Strong in Python and TypeScript, fluent
with shell, Git, Docker and test pipelines, and comfortable running and modifying real projects
locally.

📫 abdulraheem07170@gmail.com

---

## What I build

- **REST APIs and microservice-style backends** with ASP.NET Core, clear service boundaries, OpenAPI
  contracts and integration tests that boot the real application.
- **Data access that performs**: Entity Framework Core for the model, Dapper where the SQL needs to be
  explicit, PostgreSQL and SQL Server query tuning, Redis caching.
- **Authentication and authorization**: JWT, claims-based and policy-based access control, Auth0 and
  Azure AD integrations.
- **Real-time and background processing**: SignalR, hosted services, System.Threading.Channels
  pipelines, scheduled jobs and crawlers.
- **Frontends** in React with TypeScript, Redux Toolkit and Redux-Saga.
- **Cloud and delivery**: Docker, Kubernetes, Amazon EKS, AWS Lambda, Helm, Pulumi, GitLab CI/CD,
  Azure DevOps, structured logging with Serilog, monitoring with New Relic.
- **Automated testing**: unit and integration suites for APIs, CQRS handlers, persistence and
  authorization paths; Python tooling for test-data generation and regression reporting.

## Skills

| Area | Technologies |
| --- | --- |
| **Languages** | C#, Python, SQL, JavaScript, TypeScript |
| **.NET** | .NET 8, ASP.NET Core, Minimal APIs, Web API, MVC, Entity Framework Core, Dapper, MediatR (CQRS), FluentValidation, SignalR, LINQ, ADO.NET, WCF, Active Reports |
| **Frontend** | React, Redux, Redux Toolkit, Redux-Saga, HTML5, CSS3, Bootstrap, jQuery, AJAX, Vite |
| **Databases** | PostgreSQL, SQL Server, MySQL, Redis, MongoDB, DynamoDB, SQLite, query optimisation, schema design, Apache Solr |
| **Auth & security** | JWT, OAuth 2.0, Auth0, Azure AD, claims-based authorization, policy-based authorization |
| **Cloud & DevOps** | AWS (EC2, S3, Lambda, EKS, RDS, DynamoDB), Docker, Docker Compose, Kubernetes, Helm, Pulumi, GitLab CI/CD, GitHub Actions, Azure DevOps, IIS |
| **Observability** | Serilog, structured logging, New Relic, Sumo Logic, health checks, production debugging |
| **Testing** | xUnit, integration testing with WebApplicationFactory, pytest, Vitest, Testing Library, code coverage, regression automation |
| **Architecture** | REST, OpenAPI/Swagger, microservices, CQRS, vertical slices, repository pattern, dependency injection, OOAD, design patterns |
| **Practices** | Agile/Scrum, code review, root-cause analysis, defect reproduction, CI/CD, Git, Jira, Bitbucket |
| **Other** | Web crawling and scraping, Windows services, Shopify, Postman, Visual Studio, VS Code |

## AI coding-agent evaluation toolkit

A suite for reviewing AI coding agents — the workflow of rating, ranking and verifying agent runs.

| Project | What it is | Stack |
| --- | --- | --- |
| [**AgentScore**](https://github.com/BoogeyCodes/agentscore) | Web app to rate three agent runs on a 10-dimension rubric, rank them, and export the review | React, TypeScript |
| [**agentrubric**](https://github.com/BoogeyCodes/agentrubric) | Agent-evaluation **platform**: score & rank runs against a 10-dimension rubric, a web dashboard, a REST API, and a cross-evaluation agent leaderboard | Python, FastAPI, SQLite, Docker |
| [**runtrace**](https://github.com/BoogeyCodes/runtrace) | Normalise heterogeneous agent run transcripts into one schema **and a browser run-comparison dashboard**: metrics table, side-by-side bars, and shared-file detection | TypeScript, Vite, Docker |
| [**patchkit**](https://github.com/BoogeyCodes/patchkit) | Parse, summarise and apply unified diffs **and a web review console**: a SQLite-backed library of saved patches, a cross-patch dashboard (churn by language, busiest files, timeline), and a per-patch review view with unified/split diffs, per-file reviewed tracking, notes and dry-run apply | Python, FastAPI, SQLite, Docker |
| [**sandrun**](https://github.com/BoogeyCodes/sandrun) | Sandbox-execution **service**: run agent work against tests (local or Docker), a web dashboard, a REST API, and pass-rate tracking across runs | Python, FastAPI, SQLite, Docker |
| [**difflens**](https://github.com/BoogeyCodes/difflens) | Multi-run diff library **and DiffLens**, an interactive browser app: per-agent side-by-side diffs, divergence badges, filters and a summary bar | TypeScript, Vite, Docker |

## Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| [**Gambit**](https://github.com/BoogeyCodes/gambit) | A chess engine you can play in the browser: a from-scratch, **perft-verified** legal move generator (matches the published node counts for Kiwipete et al.), alpha-beta search with piece-square evaluation, and a dependency-free click-to-play board | TypeScript, Vite, Vitest, zero runtime deps, Docker |
| [**Upcheck**](https://github.com/BoogeyCodes/upcheck) | Self-hosted uptime & incident monitor: a background scheduler probes endpoints on their interval, an up/down state machine with a failure threshold opens and resolves incidents, rolling uptime stats, a JSON API and a live server-rendered status page | ASP.NET Core 8, hosted BackgroundService, EF Core, SQLite, Serilog, xUnit, Docker |
| [**FairShare**](https://github.com/BoogeyCodes/fairshare) | Shared-expense tracker (Splitwise-style): groups, four split strategies (equal/exact/percent/shares) in integer cents, per-member balances, and a minimal "settle-up" that collapses debts into the fewest payments. JSON API **and** a server-rendered HTMX web UI | Python, FastAPI, SQLAlchemy 2.0, SQLite, Jinja2 + HTMX, Pydantic, pytest, Docker |
| [**TaskForge**](https://github.com/BoogeyCodes/taskforge) | Team project & issue-tracker API: JWT auth, projects/members/roles, Kanban boards, issues with labels/assignees/comments, filtered+paginated queries, and real-time board updates over SignalR | ASP.NET Core 8, MediatR (CQRS), FluentValidation, EF Core, SignalR, JWT, Serilog, xUnit, Docker |
| [**Trackpense**](https://github.com/BoogeyCodes/trackpense) | Personal finance tracker built entirely in C# with Blazor: transactions, budgets, and a live dashboard with inline-SVG charts | C# / .NET 8, Blazor Server, EF Core, SQLite, Docker |
| [**pulseboard**](https://github.com/BoogeyCodes/pulseboard) | Real-time fleet monitoring console: telemetry pipeline, alert rules, role-based operations, live dashboard | ASP.NET Core 8, SignalR, Channels, EF Core + Dapper, JWT, React 19, TypeScript, Redux Toolkit, Recharts, Docker |
| [**shortlink-api**](https://github.com/BoogeyCodes/shortlink-api) | Production-shaped URL shortener: CQRS slices, validation pipeline, RFC 7807 errors, integration tests | ASP.NET Core 8 Minimal API, MediatR, FluentValidation, EF Core, Serilog, xUnit, Docker |
| [**statemachine**](https://github.com/BoogeyCodes/statemachine) | A declarative finite state machine **and Flowforge**, a workflow engine + dashboard: JSON-defined workflows, durable guarded instances, an SVG diagram per instance, and a REST API | Python, FastAPI, SQLite, Docker |
| [**expreval**](https://github.com/BoogeyCodes/expreval) | Safe arithmetic expression evaluator (shunting-yard, no `eval`) **and a web calculator + function plotter**: variable bindings, a function palette, and an inline-SVG curve | Python, FastAPI, Docker |
| [**globlite**](https://github.com/BoogeyCodes/globlite) | Glob matcher (`*`, `**`, `?`, classes, braces) compiled to RegExp **and an interactive playground**: live path matching, the compiled RegExp, brace expansion and negation | TypeScript, Vite, Docker |
| [**tinycsv**](https://github.com/BoogeyCodes/tinycsv) | RFC 4180 CSV parser and stringifier **and tinycsv Studio**, a full in-browser CSV workbench: a transform pipeline (filter/sort/select/rename/derive), group-by aggregation, a two-file join, per-column charts, and CSV/TSV/JSON/Markdown export — all over a DOM-free, unit-tested engine | TypeScript, Vite, Docker |
| [**Outcome**](https://github.com/BoogeyCodes/outcome) | Result and Option functional types (Map, Bind, Match) **and Outcome Studio**, a four-page railway playground: run demo pipelines, compose your own railway from a step catalogue, batch-run a whole table with a derail-by-step histogram, and gather every form error at once with an accumulating `Validation<T>` — all over server-rendered SVG | C# / .NET 8, ASP.NET Core, Docker |
| [**tabulate**](https://github.com/BoogeyCodes/tabulate) | Render CSV/TSV as aligned ASCII/Unicode-box/Markdown/HTML tables (CLI) **and Tabulate Studio**, an ASP.NET Core web app + JSON API with live preview | C# / .NET 8, ASP.NET Core, Docker |
| [**cronparse**](https://github.com/BoogeyCodes/cronparse) | Parse/describe cron expressions **and a web crontab console**: import & validate a whole crontab, a merged agenda, **collision (thundering-herd) detection**, lint, a combined load heatmap, and per-job pages with command + enable/disable | Python, FastAPI, SQLite, Docker |
| [**fuzzykit**](https://github.com/BoogeyCodes/fuzzykit) | String similarity + fuzzy search (Levenshtein, Jaro-Winkler, Dice) **and an interactive explorer** that ranks a dataset live, with matched-character highlighting and tunable algorithm/threshold | TypeScript, Vite, Docker |
| [**bytefmt**](https://github.com/BoogeyCodes/bytefmt) | A `DataSize` value type **and DiskScope**, a disk-usage explorer built on it: a scan engine + an ASP.NET Core dashboard and REST API showing the biggest folders, file types and files | C# / .NET 8, ASP.NET Core, xUnit, Docker |
| [**quickpoll**](https://github.com/BoogeyCodes/quickpoll) | A **full live-polling web platform** — single or **pick-many** polls, vote once per browser (signed-cookie identity), live results; a token-gated **manage console** (vote/voter analytics, votes-over-time timeline, CSV export, close/reopen/delete), an **embeddable widget**, and a clean JSON API underneath | Ruby on Rails 7.1, SQLite, Minitest, Docker |
| [**recall**](https://github.com/BoogeyCodes/recall) | Spaced-repetition flashcards driven by the SM-2 algorithm; signals and localStorage | Angular 18, TypeScript, Jasmine |
| [**contrastcheck**](https://github.com/BoogeyCodes/contrastcheck) | WCAG colour-contrast checker: live ratio, accessibility-level breakdown, suggested accessible colour | React 19, TypeScript, Vitest |
| [**gridcalc**](https://github.com/BoogeyCodes/gridcalc) | Spreadsheet formula engine (Pratt-parsed formulas, ranges, a dependency graph, circular-reference detection) **and gridcalc Studio**, an interactive grid: live recompute, a precedent/dependent inspector, cycle highlighting and shareable sheets | TypeScript, Vite, Docker |
| [**sketchkit**](https://github.com/BoogeyCodes/sketchkit) | Probabilistic data structures (Bloom, Count-Min, HyperLogLog) **and Sketchkit Explorer**, a web app measuring each estimate against exact ground truth with the memory it saves | Python, FastAPI, Docker |
| [**ratekit**](https://github.com/BoogeyCodes/ratekit) | Zero-dependency keyed rate limiter (token-bucket + sliding-window) **and the Ratekit Gateway**, a rate-limiting reverse proxy built on it: per-route policies, a live dashboard, admin API and CLI | TypeScript, Node, tsup, Vitest, Docker |
| [**flagpole**](https://github.com/BoogeyCodes/flagpole) | Feature-flag service with deterministic percentage rollouts **and a management dashboard**: flag CRUD, an evaluate tester that visualizes a user's rollout bucket, a cohort rollout simulator, and SQLite persistence | Python, FastAPI, SQLite, Docker |
| [**jsondiff**](https://github.com/BoogeyCodes/jsondiff) | Structural JSON diff by path (CLI + dotnet tool) **and JSONDiff Studio**, a web app: paste two documents, see added/removed/changed grouped and located with old → new values, plus a `/api/diff` JSON API | C# / .NET 8, ASP.NET Core, Docker |
| [**logsift**](https://github.com/BoogeyCodes/logsift) | Log filtering/summarising CLI **and a web observability console**: dashboard + live filtered viewer, **field facets with p50/p90/p99 latency**, saved alert rules, **before/after deploy compare**, timeline spike flags, and JSONL/CSV export | Python 3.10+, FastAPI, SQLite, Docker |

More coming regularly. Each repo has a README that explains the design decisions, a test suite and CI.

📚 **Deeper write-ups** for every project — purpose, stack, architecture and the decisions behind
them — live in [**project-docs**](https://github.com/BoogeyCodes/project-docs).

## Experience

- **Software Engineer, NorthBay Solutions** (Dec 2022 – present). C#/.NET backend services and REST
  APIs, CQRS workflows, EF Core and Dapper over PostgreSQL, JWT and claims-based auth, automated test
  coverage, GitLab CI/CD and AWS deployments, production troubleshooting.
- **Software Engineer, Digital Mandee** (Dec 2021 – Nov 2022). Backend components for simulation and
  operational software, MediatR command/query handlers, PostgreSQL optimisation, Python test tooling.
- **Intern, Alchemative** (Jun 2021 – Oct 2021). Shopify and web application projects.

**BSc Computer Science**, Lahore Garrison University (2018 – 2022).

## Working with me

I take on freelance and contract work: new backend services, API design, modernising legacy .NET
applications, performance and database work, adding tests and CI to codebases that have none, and
full-stack features with React. Email me at **abdulraheem07170@gmail.com** with a short description
of what you need and I'll reply within a day.
