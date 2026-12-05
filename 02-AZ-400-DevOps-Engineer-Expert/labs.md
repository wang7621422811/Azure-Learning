# AZ-400 Labs Checklist

Instructions: https://github.com/MicrosoftLearning/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions

Tip: create a free Azure DevOps organization (https://dev.azure.com) and use a GitHub repo, so you can practise both platforms.

## Processes & source control
- [ ] Azure Boards project with Epics → Features → Stories; link commits to work items
- [ ] Branch policy: required reviewers, build validation, linked work item
- [ ] GitHub branch protection rules + CODEOWNERS

## Build (CI)
- [ ] Azure Pipelines YAML: multi-stage build + unit tests + code coverage
- [ ] Reusable YAML templates and variable groups (linked to Key Vault)
- [ ] GitHub Actions workflow with a matrix build and reusable workflow
- [ ] Self-hosted agent / runner

## Release (CD)
- [ ] Deploy to dev → prod environments with manual approval gate
- [ ] Blue/green deployment with App Service deployment slots
- [ ] Feature flag with Azure App Configuration
- [ ] Infrastructure as Code: Bicep deployment from a pipeline
- [ ] Deploy a container to AKS or Container Apps from a pipeline

## Packages
- [ ] Publish and consume a package from Azure Artifacts feed with upstream sources

## Security & compliance
- [ ] OIDC (workload identity federation) from GitHub Actions to Azure, no secrets
- [ ] Enable dependency scanning and secret scanning (GitHub Advanced Security)

## Instrumentation
- [ ] Application Insights on the deployed app; KQL query for failed requests
- [ ] Alert that fails a release gate
