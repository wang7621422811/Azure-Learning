# 02 — AZ-401: Designing and Implementing Microsoft Agentic DevOps Solutions

> This track replaces **AZ-400 / DevOps Engineer Expert**, which retires on **2027-02-01**.
> AZ-401 covers the same DevOps foundation (Azure DevOps + GitHub, CI/CD, security, monitoring) and adds **AI agents**: GitHub Copilot, MCP servers, GitHub Agentic Workflows, and the Azure SRE Agent.

## 🎯 Goal

Earn **Microsoft Certified: Agentic DevOps Engineer Expert**: design and implement AI-assisted DevOps with **Azure DevOps**, **GitHub** and **GitHub Copilot**, covering CI/CD, source control, security/compliance and observability.

| Item | Detail |
|---|---|
| Exam | AZ-401 (English only) |
| Status (checked 2026-12-05) | **Beta.** General availability was announced for December 2026. Beta results come after the beta period closes. Passing score 700. |
| Level | Expert, renew yearly (free online assessment) |
| Required exams | ⚠️ **Sources conflict.** The certification page lists only AZ-401. Microsoft's launch blog says you also need **one** of **AZ-104** (Azure Administrator) or **GH-300** (GitHub Copilot). Check the certification page before booking. |
| Study guide updated | 2026-11-30 |
| Time needed | ~8 weeks part-time after AZ-104 |

## Skills measured

| Domain | Weight | Key topics |
|---|---|---|
| Design and implement processes and communications | 15–20% | Flow of work and feedback, Azure Boards, DevOps metrics/KPIs, AI-generated documentation, agent requirements, **MCP servers** (Azure DevOps, GitHub), webhooks, Boards ↔ GitHub integration |
| Design and implement a source control strategy | 10–15% | Branching (trunk, feature, release, worktree, Git flow, GitHub flow), branch policies/protection **including for GitHub Copilot**, Git hooks, Azure DevOps → GitHub migration, Git data recovery |
| **Design and implement build and release pipelines** | **35–40%** | Azure Artifacts / GitHub Packages, SemVer & CalVer, test strategy and quality gates, code coverage with Copilot + MCP, Azure Pipelines and GitHub Actions, runners/agents, YAML templates, approvals, **GitHub Agentic Workflows**, deployment strategies (blue-green, canary, ring, feature flags, A/B), hotfix paths, deployment slots, IaC, pipeline optimization |
| Design and implement a security and compliance plan | 15–20% | Service principals vs managed identities, GitHub Apps, GITHUB_TOKEN, PATs, secretless (OIDC) auth, service connections, Key Vault, GitHub Advanced Security, Defender for Cloud DevOps Security |
| Implement an instrumentation strategy | 15–20% | Dashboards (cycle time, lead time, time to recovery), Azure Monitor, Log Analytics, alerts, **Azure Copilot Observability Agent** and **Azure SRE Agent**, Application Insights tracing, GitHub Copilot agent logs, natural-language and basic KQL queries |

**Compared with AZ-400:** pipelines drop from 50–55% to 35–40%, while security and instrumentation grow to 15–20% each. AI agents appear in every domain.

## 🔗 Official links
- Study guide: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-401
- Exam page: https://learn.microsoft.com/en-us/credentials/certifications/exams/az-401
- Certification page: https://learn.microsoft.com/en-us/credentials/certifications/agentic-devops-engineer-expert/
- Launch announcement: [New Microsoft Certified: Agentic DevOps Engineer Expert](https://techcommunity.microsoft.com/blog/skills-hub-blog/new-microsoft-certified-agentic-devops-engineer-expert/4528356)
- Self-paced plan "Optimize DevOps with AI agents on Azure": https://aka.ms/mslearn-agentic-devops
- Practice assessment: **not available yet** (usually within ~8 weeks after the exam reaches general availability)

## 📖 Documentation
- DevOps resource center: https://learn.microsoft.com/en-us/devops/
- Azure DevOps docs: https://learn.microsoft.com/en-us/azure/devops/
- Azure Pipelines YAML schema: https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/
- GitHub Actions docs: https://docs.github.com/actions
- GitHub Copilot docs: https://docs.github.com/copilot
- AZ-400 labs (still useful for the pipeline/security basics): https://github.com/MicrosoftLearning/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions

## 📚 How to learn (8-week plan)

| Week | Focus | Do |
|---|---|---|
| 1 | Processes & metrics | Azure Boards, GitHub Projects, Boards ↔ GitHub integration, DORA metrics (lead time, cycle time, time to recovery), webhooks |
| 2 | Source control | Branching strategies incl. worktrees, branch protection (also for Copilot coding agent PRs), Git hooks, migrating Azure Repos → GitHub, recovering lost commits |
| 3 | AI in DevOps | GitHub Copilot (chat, agent mode, coding agent), MCP servers for Azure DevOps and GitHub, writing agent instructions/requirements |
| 4 | Build (CI) | Azure Pipelines YAML + GitHub Actions, templates, runners/agents, packages and versioning, tests and quality gates, Copilot-generated tests |
| 5 | Release (CD) | Environments and approvals, deployment strategies, slots, IaC (Bicep), hotfix paths, **GitHub Agentic Workflows** |
| 6 | Security & compliance | Managed identities, OIDC/secretless auth, GitHub Apps vs PATs vs GITHUB_TOKEN, Key Vault, GitHub Advanced Security, Defender for Cloud DevOps Security |
| 7 | Instrumentation | Azure Monitor, Log Analytics, App Insights, alerts, Azure SRE Agent, Copilot Observability Agent, Copilot agent logs, KQL |
| 8 | Review | Re-read the study guide line by line, do the capstone in `labs.md`, book the exam |

## 💡 Tips
- The exam is new and in beta, so community material is limited. Use the **study guide + official docs + hands-on practice** as your main sources.
- Learn the classic DevOps foundation first; the agentic topics build on top of it.
- Know **both** Azure Pipelines and GitHub Actions YAML well enough to read them line by line.
- Re-check the study guide every few weeks, because beta exams can change.
