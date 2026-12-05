# 01 — AZ-305: Designing Microsoft Azure Infrastructure Solutions

## 🎯 Goal

Earn **Microsoft Certified: Azure Solutions Architect Expert**: be able to *design* secure, resilient, cost-effective Azure solutions and justify each design choice.

| Item | Detail |
|---|---|
| Exam | AZ-305 |
| Level | Expert, renew yearly (free online assessment) |
| Prerequisite | **Azure Administrator Associate (AZ-104)** |
| Skills outline as of | 2026-04-17 |
| Time needed | ~8 weeks part-time after AZ-104 |

## Skills measured

| Domain | Weight |
|---|---|
| Design identity, governance, and monitoring solutions | 25–30% |
| Design data storage solutions | 20–25% |
| Design business continuity solutions | 15–20% |
| Design infrastructure solutions | 30–35% |

## 🔗 Official links
- Study guide: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305
- Exam page and learning paths: https://learn.microsoft.com/en-us/credentials/certifications/exams/az-305
- Learning path: [Architect infrastructure operations in Azure](https://learn.microsoft.com/en-us/training/paths/architect-infrastructure-operations/)
- Free practice assessment: https://aka.ms/AZ305-PA
- Official lab instructions (GitHub): https://github.com/MicrosoftLearning/AZ-305-DesigningMicrosoftAzureInfrastructureSolutions

## 📖 Must-read architecture references
- Azure Well-Architected Framework (5 pillars: reliability, security, cost, operations, performance): https://learn.microsoft.com/en-us/azure/well-architected/
- Azure Architecture Center (reference architectures): https://learn.microsoft.com/en-us/azure/architecture/
- Cloud Adoption Framework (landing zones, governance): https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/
- Azure service decision trees (compute, data store, load balancing): https://learn.microsoft.com/en-us/azure/architecture/guide/

## 📚 How to learn (8-week plan)

| Week | Focus | Do |
|---|---|---|
| 1 | Mindset shift: operate → design | Read Well-Architected Framework overview; learn the decision trees |
| 2 | Identity & governance design | Entra ID, B2B/B2C (External ID), Conditional Access, PIM, management group hierarchy, Policy vs RBAC vs Blueprints → landing zones |
| 3 | Monitoring design | Azure Monitor, Log Analytics workspace design, Application Insights, alerting strategy |
| 4 | Data storage design | SQL Database vs Managed Instance vs SQL on VM, Cosmos DB (consistency levels, partition keys), storage tiers, data integration (Data Factory) |
| 5 | Business continuity | RTO/RPO, Azure Backup, Site Recovery, geo-replication, availability zones vs regions, SLA math |
| 6 | Infrastructure — compute & apps | VMs vs App Service vs AKS vs Container Apps vs Functions; messaging (Service Bus, Event Grid, Event Hubs); API Management |
| 7 | Infrastructure — networking & migration | Hub-spoke, Virtual WAN, Front Door vs App Gateway vs Traffic Manager, Private Link, ExpressRoute; Azure Migrate |
| 8 | Review | Practice assessment 80%+; redo case studies; book exam |

## 💡 Tips
- AZ-305 asks **"which service should you recommend?"** For each service, learn *when* to choose it, its limits, its SKU tiers and its cost trade-offs.
- Expect **case studies**: a long scenario followed by several questions. Practise reading requirements carefully, especially "minimize cost" and "minimize administrative effort".
- Make a comparison table for every service family in `notes.md`; that table is your best revision tool.
