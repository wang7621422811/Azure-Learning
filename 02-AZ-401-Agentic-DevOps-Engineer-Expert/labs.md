# AZ-401 Labs Checklist

Practise on both platforms: a free Azure DevOps organization (https://dev.azure.com) and a GitHub repo with GitHub Copilot enabled.

Pipeline and security basics: https://github.com/MicrosoftLearning/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions

## Processes & communications
- [ ] Azure Boards project with Epics → Features → Stories; connect it to a GitHub repo (AB#123 links)
- [ ] Dashboard showing lead time, cycle time and deployment frequency
- [ ] Webhook / service hook that notifies Teams or Slack on a failed build
- [ ] Connect the Azure DevOps MCP server and the GitHub MCP server to Copilot; ask it to summarise open work items

## Source control
- [ ] Branch policy (Azure Repos) and branch protection / rulesets (GitHub) with required reviews and checks
- [ ] Protect against unreviewed Copilot coding agent PRs (required review + CODEOWNERS)
- [ ] Use `git worktree` to work on two branches at once
- [ ] Migrate an Azure Repos repo (with history) to GitHub
- [ ] Recover a "lost" commit with `git reflog`

## Build (CI)
- [ ] Azure Pipelines multi-stage YAML: build + tests + code coverage + YAML templates + variable groups
- [ ] GitHub Actions workflow with matrix build and reusable workflow
- [ ] Use Copilot to generate missing unit tests and raise coverage to a quality gate threshold
- [ ] Publish a package to Azure Artifacts and to GitHub Packages with SemVer

## Release (CD) & agentic workflows
- [ ] Deploy dev → prod with environment approvals and checks
- [ ] Blue-green with App Service deployment slots; canary or ring rollout
- [ ] Feature flag with Azure App Configuration
- [ ] Bicep infrastructure deployed from a pipeline
- [ ] Create a GitHub Agentic Workflow (e.g. auto-triage issues or a daily repo-health report)
- [ ] Assign an issue to the Copilot coding agent and review its PR

## Security & compliance
- [ ] OIDC / workload identity federation from GitHub Actions to Azure (no secrets)
- [ ] Azure DevOps service connection using workload identity federation
- [ ] Key Vault secrets consumed by a pipeline
- [ ] Enable GitHub Advanced Security: code scanning, secret scanning, Dependabot
- [ ] Connect the repo to Defender for Cloud DevOps Security

## Instrumentation
- [ ] Application Insights on the deployed app + distributed tracing
- [ ] Log Analytics: write a KQL query, then ask Copilot to write the same query in natural language
- [ ] Alert → action group; use it as a release gate
- [ ] Try the Azure SRE Agent on an injected failure (e.g. stop the app) and review its diagnosis

## 🏁 Capstone
- [ ] One app, end to end: Boards → branch protection → CI with Copilot-generated tests → secretless CD with approvals → GHAS scanning → monitoring with the SRE Agent. Document it in `notes.md`.
