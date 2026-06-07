# analytics-engineering-lab

## What this project is
Hands-on analytics engineering learning project built by Aditya Gupta. 12 projects across 4 phases covering the modern data stack — from standing up a local platform to building AI agents that automate data engineering tasks.

## Stack
| Tool | Role |
|------|------|
| Docker + Docker Compose | Local container orchestration |
| Apache Airflow | Pipeline orchestration |
| MinIO | Local S3-compatible object storage |
| Trino | SQL query engine over MinIO files |
| Hive Metastore | Table schema catalog for Trino |
| dbt (dbt-trino adapter) | SQL transformation layer |
| PySpark | Complex transformations beyond SQL |
| Kubernetes (Kind) | Container orchestration — introduced P6 |
| AWS S3 | Cloud storage — introduced P9 |
| Claude API | AI agents — introduced P11 |

## Phases and projects
### Phase 1 — Local Data Platform (P1–P3)
- P1: Docker Compose platform — Airflow, MinIO, Trino, Hive Metastore
- P2: First DAG — synthetic data → MinIO → Trino
- P3: dbt on Trino — staging models, marts, tests, docs

### Phase 2 — Integration and Depth (P4–P6)
- P4: Airflow + dbt unified pipeline via Cosmos
- P5: Data lake patterns + PySpark
- P6: Kubernetes — read pod logs, deploy Trino via Helm

### Phase 3 — Real Data and Resilience (P7–P9)
- P7: Live API pipeline end to end
- P8: Breaking things on purpose — failure diagnosis
- P9: Graduate to AWS free tier

### Phase 4 — Advanced Orchestration and Agents (P10–P12)
- P10: Advanced Airflow orchestration patterns
- P11: Agent — pipeline debugger
- P12: Agent — pipeline generator and data quality monitor

## Folder structure
analytics-engineering-lab/
├── infra/          # docker-compose.yml, Trino configs, Helm charts
├── dags/           # Airflow DAG files
├── dbt/            # dbt project
├── spark/          # PySpark job scripts
├── agents/         # Phase 4 Claude-powered agents
├── docs/           # Mental models, concept sheets, reference docs
├── README.md       # Project overview and roadmap
└── CLAUDE.md       # This file — project context for Claude Code

## Git conventions
- Branch per project: `project/p1-docker-platform`, `project/p2-first-dag`
- PR into main when project works end to end
- Commit prefixes: `feat:` `fix:` `docs:` `chore:`

## Current status
- Environment setup complete (WSL2, Docker, Git, Claude Code)
- Starting Project 1 — Docker Compose platform

## How to use this file
Update the Current status section at the end of each project. Add a brief note on what was built, key decisions made, and any conventions established. This keeps Claude Code context current across sessions.