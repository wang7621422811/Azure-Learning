# 02 — AZ-400: Designing and Implementing Microsoft DevOps Solutions

> ⚠️ **Retirement notice:** Microsoft's study guide says this certification, its exam and its renewal assessments **retire on 2027-02-01**. The named successor is **Microsoft Certified: Agentic DevOps Engineer Expert**.
>
> - To hold the AZ-400 credential, you must pass **AZ-104 + AZ-400 before 2027-02-01**. After retirement, you can't renew it.
> - Otherwise, use this folder to learn the DevOps skills, then switch the exam target to the successor once its study guide is published. Most skills carry over.

## 🎯 Goal

Earn **Microsoft Certified: DevOps Engineer Expert** (or its successor): design and implement CI/CD, source control, security/compliance and monitoring for software delivery with **Azure DevOps** and **GitHub**.

| Item | Detail |
|---|---|
| Exam | AZ-400 |
| Level | Expert |
| Prerequisite | Azure Administrator Associate (AZ-104) *or* Azure Developer Associate. Confirm on the exam page. |
| Skills outline as of | 2026-07-27 |
| Time needed | ~6–8 weeks part-time after AZ-104 |

## Skills measured

| Domain | Weight |
|---|---|
| Design and implement processes and communications | 10–15% |
| Design and implement a source control strategy | 10–15% |
| **Design and implement build and release pipelines** | **50–55%** |
| Develop a security and compliance plan | 10–15% |
| Implement an instrumentation strategy | 5–10% |

Pipelines make up half the exam, so spend most of your study time there.

## 🔗 Official links
- Study guide: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-400
- Exam page and learning paths: https://learn.microsoft.com/en-us/credentials/certifications/exams/az-400
- Free practice assessment: https://aka.ms/AZ400-PA
- Official lab instructions (GitHub): https://github.com/MicrosoftLearning/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions
- Azure DevOps docs: https://learn.microsoft.com/en-us/azure/devops/
- GitHub Actions docs: https://docs.github.com/en/actions
- Azure Pipelines YAML schema: https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/

## 📚 How to learn (7-week plan)

| Week | Focus | Do |
|---|---|---|
| 1 | Processes & communications | Azure Boards (work items, Agile/Scrum/CMMI), GitHub Projects, dashboards, wikis, traceability |
| 2 | Source control | Git branching (trunk-based, GitFlow), PR policies, branch protection, monorepo vs multirepo, Git LFS, repo cleanup |
| 3 | Build pipelines | Azure Pipelines YAML (stages/jobs/steps, templates, variables, agents), GitHub Actions workflows (reusable workflows, runners) |
| 4 | Release pipelines | Environments, approvals and gates, deployment strategies (blue/green, canary, rings, feature flags), IaC with Bicep/Terraform |
| 5 | Packages & testing | Azure Artifacts / GitHub Packages, semantic versioning, test strategy, code coverage |
| 6 | Security & instrumentation | Secrets (Key Vault, OIDC / workload identity federation), GitHub Advanced Security / Defender for DevOps, dependency scanning; App Insights, KQL |
| 7 | Review | Practice assessment 80%+, book exam **before 2027-02-01** |

## 💡 Tips
- Know **both** Azure Pipelines YAML and GitHub Actions YAML well enough to read them line by line.
- Build one real project end to end: a repo with branch policy, then CI, then a release to dev → prod with approval, then monitoring. That one project covers most of the exam.
- Learn deployment strategies by *scenario*: which strategy minimizes downtime, and which limits blast radius.
