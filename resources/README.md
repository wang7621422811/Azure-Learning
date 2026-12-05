# Shared Resources

## Microsoft official
| Resource | Link |
|---|---|
| All Microsoft credentials | https://learn.microsoft.com/en-us/credentials/ |
| Exam retirement list (check often) | https://learn.microsoft.com/en-us/credentials/retired-certification-exams |
| Exam sandbox (try the exam UI) | https://aka.ms/examdemo |
| Renew a certification | https://learn.microsoft.com/en-us/credentials/certifications/renew-your-microsoft-certification |

## Azure practice environment
| Resource | Link |
|---|---|
| Azure free account | https://azure.microsoft.com/free/ |
| Azure pricing calculator | https://azure.microsoft.com/pricing/calculator/ |
| Azure CLI docs | https://learn.microsoft.com/en-us/cli/azure/ |
| Bicep docs | https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/ |
| Azure updates (what's new) | https://azure.microsoft.com/updates/ |

## Cost safety (do this first!)
1. Create a **budget with email alerts** in Cost Management (e.g. $20/month).
2. Put every lab in its own resource group, named `rg-<exam>-<lab>`.
3. Delete the resource group when you finish: `az group delete -n <rg> --yes --no-wait`.

## Exam-day tips
- Read the **last sentence** of each question first; it tells you what is being asked.
- Watch for keywords: *minimize cost*, *minimize administrative effort*, *least privilege*, *highest availability*.
- Case studies can't be revisited after you leave them, so manage your time.
- Flag uncertain questions and come back; there is no penalty for guessing.
