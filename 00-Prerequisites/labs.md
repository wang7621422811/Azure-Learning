# AZ-104 Labs Checklist

Instructions: https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator

> Delete the resource group after each lab to avoid charges.

## Identity & governance
- [ ] Create users and groups in Microsoft Entra ID
- [ ] Assign built-in and custom RBAC roles at different scopes
- [ ] Create management groups; apply Azure Policy (allowed locations, required tags)
- [ ] Apply resource locks; move resources between resource groups

## Storage
- [ ] Storage account with lifecycle management rule
- [ ] Azure Files share mounted on a VM
- [ ] Generate a SAS token and a stored access policy
- [ ] Copy data with AzCopy

## Compute
- [ ] Deploy a VM from a Bicep/ARM template
- [ ] VM Scale Set with autoscale rule
- [ ] Web App with deployment slots and slot swap
- [ ] Container Instance and Container App

## Networking
- [ ] Hub-and-spoke VNets with peering
- [ ] NSG and ASG rules; test with Network Watcher (IP flow verify)
- [ ] Public load balancer with backend VMs
- [ ] Private DNS zone linked to a VNet

## Monitoring & backup
- [ ] Log Analytics workspace + diagnostic settings + KQL query
- [ ] Metric alert + action group (email)
- [ ] Back up a VM with Recovery Services vault and restore a file
