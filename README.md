# Azure Learning — Road to Azure Expert Certifications

My study repository for three Microsoft Expert-level certifications:

| Target | Exam | Certification | Status (checked 2026-12-05) |
|---|---|---|---|
| 🏗️ | **AZ-305** | Azure Solutions Architect Expert | Active |
| ⚙️ | **AZ-401** | Agentic DevOps Engineer Expert | Beta (general availability announced for Dec 2026). Replaces AZ-400, which retires 2027-02-01. |
| 🤖 | **AI-500** | Multi-Agent AI Solutions Expert | Active (new in 2026) |

> Microsoft changes exams often. Always re-check the official study guide before booking.

## Repository structure

```
Azure-Learning/
├── README.md                                  ← you are here: roadmap + progress
├── 00-Prerequisites/                          ← AZ-900 (optional) + AZ-104 (required)
├── 01-AZ-305-Solutions-Architect-Expert/
├── 02-AZ-401-Agentic-DevOps-Engineer-Expert/
├── 03-AI-500-Multi-Agent-AI-Expert/
└── resources/                                 ← shared links, tools, exam tips
```

Every exam folder has the same layout:

| File | What's inside |
|---|---|
| `README.md` | Goal, exam facts, skills measured, official links, how to learn (week-by-week plan) |
| `labs.md` | Hands-on labs checklist |
| `notes.md` | My own notes, written while studying |

## Recommended order

```
AZ-900 (optional) ──► AZ-104 ──┬──► AZ-305  Solutions Architect Expert
                               ├──► AZ-401  Agentic DevOps Engineer Expert
                               └──► AI-500  Multi-Agent AI Solutions Expert
```

1. **AZ-104 first.** It is the required associate certification for AZ-305 and one of the two qualifying exams Microsoft's launch blog lists for AZ-401, and it teaches the Azure basics every other exam assumes.
2. **AZ-401 instead of AZ-400.** AZ-400 retires on 2027-02-01, so this repo targets its successor, AZ-401 (*Agentic DevOps Engineer Expert*). AZ-401 is in beta, so re-check its study guide before booking.
3. **AZ-305** builds directly on AZ-104 (design instead of operate).
4. **AI-500** last. It reuses architecture (AZ-305) and pipeline/security and agentic DevOps (AZ-401) knowledge, applied to AI agents.

## Progress tracker

| Exam | Started | Learning done | Labs done | Practice ≥ 80% | Booked | Passed |
|---|---|---|---|---|---|---|
| AZ-900 (optional) | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| AZ-104 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| AZ-305 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| AZ-401 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| AI-500 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

## General study method (applies to every exam)

1. **Read the study guide** and copy the skills list into `notes.md`. That list *is* the syllabus.
2. **Do the Microsoft Learn path** for the exam (free).
3. **Build it yourself** in an Azure free/pay-as-you-go subscription and work through `labs.md`. Delete resources after each lab.
4. **Take the free official practice assessment** until you consistently score 80%+.
5. **Try the exam sandbox** so the exam UI holds no surprises.
6. **Book the exam** and renew every year with the free online renewal assessment.
