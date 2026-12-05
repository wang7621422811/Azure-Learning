# AZ-305 Labs & Design Exercises

AZ-305 is a design exam, so practise both **building** and **designing on paper** (draw.io / whiteboard).

## Build
- [ ] Deploy a small landing zone: management groups + policies + hub-spoke network (Bicep)
- [ ] Web app + Azure SQL with private endpoint and Key Vault references
- [ ] Cosmos DB with multi-region writes; test consistency levels
- [ ] Configure Azure Site Recovery for a VM to a second region; run a test failover
- [ ] Front Door in front of two regional App Services (active/active)
- [ ] Application Insights + Log Analytics + workbook dashboard
- [ ] Event-driven pipeline: Event Grid → Function → Service Bus → Function

## Design on paper (write the answer in `notes.md`)
- [ ] Design identity for a company with partners (B2B) and customers (External ID)
- [ ] Choose a database for: relational OLTP, global low-latency NoSQL, analytics
- [ ] Design a solution with RTO 1 h / RPO 15 min at the lowest cost
- [ ] Choose a compute platform for: lift-and-shift, microservices, event-driven batch
- [ ] Design hybrid connectivity for 3 branch offices + on-prem data centre
- [ ] Plan a migration of 200 on-prem VMs with Azure Migrate
- [ ] Calculate a composite SLA for a 3-tier app
