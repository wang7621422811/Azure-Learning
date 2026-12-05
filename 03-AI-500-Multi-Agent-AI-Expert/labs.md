# AI-500 Labs Checklist

Samples: https://github.com/microsoft/agent-framework

> AI model calls cost money. Use small models, set budgets/alerts, and delete deployments when you finish.

## Foundations
- [ ] Create a Microsoft Foundry project and deploy a chat model
- [ ] Single agent with a function tool (e.g. weather or calculator)
- [ ] Agent with RAG over your own documents (Azure AI Search)

## Multi-agent patterns (Microsoft Agent Framework)
- [ ] Sequential: researcher → writer → reviewer
- [ ] Concurrent: 3 agents analyse the same input in parallel, then merge the results
- [ ] Handoff: triage agent routes to specialist agents
- [ ] Group chat with a manager/planner agent
- [ ] Agent that calls tools through an MCP server
- [ ] Human-in-the-loop approval step in a workflow

## Evaluate, optimize, monitor
- [ ] Run Foundry evaluations (groundedness, relevance, safety) on a test dataset
- [ ] Add OpenTelemetry tracing and view traces in Application Insights
- [ ] Compare cost and latency of two models for the same workflow

## Secure, govern, deploy
- [ ] Use managed identity instead of API keys
- [ ] Enable content safety filters; test a prompt-injection attempt
- [ ] Deploy the multi-agent app with a CI/CD pipeline (reuse AZ-400 skills)

## 🏁 Capstone
- [ ] Build a multi-agent solution of your own design (e.g. "customer support crew" or "Azure cost-review assistant"): architecture diagram, code in this repo, evaluation results, deployment pipeline
