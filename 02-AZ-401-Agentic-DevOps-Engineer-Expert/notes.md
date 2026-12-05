# AZ-401 — My Notes

## Azure Pipelines vs GitHub Actions cheat sheet
| Concept | Azure Pipelines | GitHub Actions |
|---|---|---|
| Trigger | `trigger:` / `pr:` | `on:` |
| Unit of work | stage → job → step | workflow → job → step |
| Reuse | templates | reusable workflows / composite actions |
| Secrets | variable groups / Key Vault | secrets / environments |
| Approvals | environments + checks | environments + required reviewers |
| Identity to Azure | service connection (workload identity federation) | OIDC with `azure/login` |

## Authentication options
| Option | Use when | Avoid when |
|---|---|---|
| Managed identity | | |
| Service principal + federation (OIDC) | | |
| GitHub App | | |
| GITHUB_TOKEN | | |
| PAT | | |

## Deployment strategies
| Strategy | Use when | Azure / GitHub feature |
|---|---|---|
| Blue-green | | |
| Canary | | |
| Ring | | |
| Feature flags | | |
| A/B | | |

## AI agents in DevOps
| Agent / tool | What it does | Where it fits |
|---|---|---|
| GitHub Copilot coding agent | | |
| MCP servers (Azure DevOps, GitHub) | | |
| GitHub Agentic Workflows | | |
| Azure SRE Agent | | |
| Azure Copilot Observability Agent | | |

## Exam traps I found
