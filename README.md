# Analytics Engineering Lab

Hands-on analytics engineering learning project — 12 projects across 4 phases covering the modern data stack. Built on Docker locally, graduating to AWS in Phase 3.

## Prerequisites

Before cloning this repo, ensure your environment is set up:

- Windows: WSL2 + Ubuntu (see `docs/step0-environment-setup.md`)
- Docker Desktop (WSL2 backend enabled)
- Git (installed inside WSL2)
- Claude Code (`npm install -g @anthropic-ai/claude-code`)

## Repo structure
analytics-engineering-lab/
├── infra/          # docker-compose.yml, Trino configs, Helm charts
├── dags/           # Airflow DAGs
├── dbt/            # dbt project
├── spark/          # PySpark jobs
├── agents/         # Phase 4 AI agents
├── docs/           # Mental models and reference docs
├── README.md       # This file
└── CLAUDE.md       # Claude Code project context

## Roadmap

### Phase 1 — Local Data Platform
| Project | Description | Tools |
|---------|-------------|-------|
| P1 | Docker Compose platform | Docker, Airflow, MinIO, Trino, Hive Metastore |
| P2 | First DAG: synthetic data → MinIO → Trino | Airflow, Python, MinIO, Trino |
| P3 | dbt on Trino: staging → marts → tests | dbt, dbt-trino, Trino |

### Phase 2 — Integration and Depth
| Project | Description | Tools |
|---------|-------------|-------|
| P4 | Airflow + dbt unified pipeline via Cosmos | Airflow, dbt, Cosmos, MinIO |
| P5 | Data lake patterns + PySpark | Spark, Airflow, MinIO |
| P6 | Kubernetes: deploy Trino, read pod logs | Kubernetes, Helm, kubectl |

### Phase 3 — Real Data and Resilience
| Project | Description | Tools |
|---------|-------------|-------|
| P7 | Live API pipeline end to end | Airflow, PySpark, dbt, Trino |
| P8 | Breaking things on purpose | Airflow, Spark, dbt, Trino |
| P9 | Graduate to AWS free tier | AWS S3, IAM, Glue |

### Phase 4 — Advanced Orchestration and Agents
| Project | Description | Tools |
|---------|-------------|-------|
| P10 | Advanced Airflow orchestration patterns | Airflow |
| P11 | Agent: pipeline debugger | Claude API, Python |
| P12 | Agent: pipeline generator and data quality monitor | Claude API, Airflow, dbt |

## How each project works

Each project follows the same loop:

1. **Learn** — mental model discussion in Claude Chat
2. **Spec** — write what needs to be built in plain English
3. **Build** — Claude Code generates files, you review everything
4. **Debug** — run it, hit errors, diagnose with mental model
5. **Commit** — git add, commit, push manually
6. **Document** — concept one-pager saved to docs/

## Status

- [x] Step 0 — Environment setup
- [ ] P1 — Docker Compose platform
- [ ] P2 — First DAG
- [ ] P3 — dbt on Trino
- [ ] P4 — Unified pipeline
- [ ] P5 — Data lake + PySpark
- [ ] P6 — Kubernetes
- [ ] P7 — Live API pipeline
- [ ] P8 — Breaking things
- [ ] P9 — AWS
- [ ] P10 — Advanced orchestration
- [ ] P11 — Pipeline debugger agent
- [ ] P12 — Pipeline generator agent