# CLAUDE.md — kazel AWS Infra MCP

## Project Overview

This repository contains the **kazel-mcp-server** — an MCP server that automates AWS infrastructure creation for the RORR project via Claude CLI.

- AWS region: `us-east-1` (fixed)
- External URL: `https://mcp-dev-aws.rorr.club/mcp`
- Git repo: `https://github.com/kazel-piepie/AWS_INFRA_MCP_2.git`

## Quick Rules

- All resource names: `kazel` prefix required
- MCP infra resources: include `mcp` in name (e.g., `kazel-mcp-vpc`)
- AWS `description` fields: ASCII only (no Korean/CJK — causes Terraform errors)
- Claude calls: subprocess only (`claude` CLI) — **never** import `@anthropic-ai/sdk`
- `.env`: never commit (`.gitignore` enforced)
- PR auto-created on every change; merge is manual

## Docs

| Document | Description |
|----------|-------------|
| [01-project-overview.md](docs/01-project-overview.md) | Project purpose, naming rules, directory structure |
| [02-mcp-server.md](docs/02-mcp-server.md) | MCP server code structure, tools, deployment |
| [03-infrastructure.md](docs/03-infrastructure.md) | AWS infra rules, size policy |
| [04-git-management.md](docs/04-git-management.md) | Branch strategy, PR flow, GitHub Environments |
| [05-development-rules.md](docs/05-development-rules.md) | Claude autonomy rules, workspace logs |
| [06-service-architecture.md](docs/06-service-architecture.md) | RORR service components and data flow |

## Directory Structure

```
mcp-server/
├── src/              ← TypeScript source (index.ts, server.ts, claude.ts, credentials.ts)
│   └── tools/        ← MCP tools (infrastructure.ts, status.ts)
├── infra/            ← Terraform for ECS deployment
├── Dockerfile        ← Multi-stage build (builder + runtime)
└── .dockerignore
connect-mcp.sh        ← ECS Exec interactive shell
.github/workflows/    ← CI/CD (deploy-mcp-server.yml)
```

## Autonomous Execution Scope

Claude may execute without confirmation:
- AWS CLI, Terraform (init/plan/apply), Docker build/push
- gh CLI, git push, PR creation
- GitHub Actions Secrets registration (`gh secret set --env <env>`)

**Not automated:** git merge, PR merge (manual by maintainer)
