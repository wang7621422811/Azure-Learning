# 03 — AI-500: Designing and Implementing Multi-Agent AI Solutions

## 🎯 Goal

Earn the **Multi-Agent AI Solutions Expert** certification: architect, build, evaluate, secure and deploy solutions where multiple AI agents work together on Azure (Microsoft Foundry + Microsoft Agent Framework).

| Item | Detail |
|---|---|
| Exam | AI-500 |
| Level | Expert (new in 2026; beta July 2026, general availability planned for September 2026) |
| Prerequisite | None listed in the study guide. Confirm on the exam page. |
| Study guide updated | 2026-11-30 |
| Time needed | ~8 weeks part-time (faster after AZ-305 / AZ-401) |

## Skills measured

| Domain | Weight |
|---|---|
| Architect multi-agent solutions | 15–20% |
| **Develop multi-agent solutions in Azure** | **30–35%** |
| Evaluate, optimize, and monitor multi-agent solutions | 20–25% |
| Secure, govern, and deploy multi-agent solutions | 20–25% |

## 🔗 Official links
- Study guide: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-500
- Exam page and learning paths: https://learn.microsoft.com/en-us/credentials/certifications/exams/ai-500
- Microsoft Foundry documentation: https://learn.microsoft.com/en-us/azure/foundry/
- Reference architecture: [Build a multiple-agent workflow automation solution by using Microsoft Agent Framework](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/idea/multiple-agent-workflow-automation)
- Microsoft Agent Framework (source and samples): https://github.com/microsoft/agent-framework
- Azure developer documentation: https://learn.microsoft.com/en-us/azure/developer/

> Microsoft's study guide doesn't name a specific learning path yet. Check the exam page's "Two ways to prepare" section for newly published paths and add them here.

## Background you need first
- **Python or C#** at a comfortable level (the exam is developer-focused)
- LLM basics: prompts, tokens, embeddings, RAG, function/tool calling
- Azure basics from AZ-104; security/identity from AZ-305; CI/CD and agentic DevOps from AZ-401

## 📚 How to learn (8-week plan)

| Week | Focus | Do |
|---|---|---|
| 1 | Foundations | Microsoft Foundry projects, model deployment, single agent with tools; LLM/RAG refresher |
| 2 | Architect multi-agent solutions | Orchestration patterns: sequential, concurrent, handoff, group chat, magentic/planner; when *not* to use multiple agents |
| 3 | Develop (1) | Microsoft Agent Framework: agents, tools, threads/memory, workflows |
| 4 | Develop (2) | Agent-to-agent (A2A) communication, Model Context Protocol (MCP) tools, knowledge/RAG with Azure AI Search |
| 5 | Evaluate & optimize | Foundry evaluations (quality, groundedness, safety), tracing, cost/latency optimization, model choice |
| 6 | Monitor | OpenTelemetry tracing, Application Insights, production monitoring of agents |
| 7 | Secure, govern, deploy | Managed identity, content safety / guardrails, prompt-injection defence, responsible AI, deploying agents with CI/CD |
| 8 | Review | Build the capstone (see `labs.md`), practice questions, book exam |

## 💡 Tips
- This exam is new, so community material is limited. Rely on the **study guide skills list + official docs + samples**.
- Build things. A working multi-agent project you can explain teaches more than reading.
- Agent frameworks move fast. Re-check the study guide every few weeks for changes.
