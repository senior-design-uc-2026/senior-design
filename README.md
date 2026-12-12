# Tiny Cloud: CS 5001 Final Design Report

Class-facing repository for CS 5001 / CS 5002 Senior Design, University of Cincinnati.

## Table of Contents

1. [Team Names and Project Abstract](#1-team-names-and-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

## 1. Team Names and Project Abstract

- Phani Bharadwaj Jarugumilli, Computer Science, jarugupj@mail.uc.edu
- Pratham Prabhu, Computer Science, prabhupv@mail.uc.edu
- Advisor: Pratyush Srivastava, AI Engineer, Proofpoint

**Abstract.** Tiny Cloud is a self-hosted platform that turns an app built with a coding agent into a private link. Owners deploy with one command or agent tool call. Invited viewers sign in with an emailed 6-digit code, so nobody makes an account. Each app runs in its own container, idle apps sleep, and removing a person cuts access within 1 second. We build it in Spring 2027.

## 2. Project Description

Tiny Cloud lets a person who built an app with a coding agent put it online at a private link in under 90 seconds, so that only the people they invite can open it, without anyone writing login code or making an account. Full description: [Project-Description.md](Project-Description.md). Team roles and rules: [team-contract.md](team-contract.md).

## 3. User Stories and Design Diagrams

**User stories** ([User_Stories.md](User_Stories.md)):

- US-01 Owner: deploy with one command and get a private link.
- US-02 Coding agent: deploy and invite through tool calls.
- US-03 Viewer: log in with an emailed code, no password.
- US-04 Owner: remove a person and lock them out right away.
- US-05 Owner of another app: other apps cannot read or reach my app's data.

**Design diagrams:**

- D0: [D0_High_Level_Design.md](Design_Diagrams/D0_High_Level_Design.md), with the [block diagram](Design_Diagrams/Figure1_D0_Block_Diagram.png) and [data-flow diagram](Design_Diagrams/Figure2_Data_Flow.png)
- D1: [D1_Design.pdf](Design_Diagrams/D1_Design.pdf), with the data model ([Figure1_D1_Data_Model.drawio](Design_Diagrams/Figure1_D1_Data_Model.drawio))
- D2: [D2_Detailed_Design.md](Design_Diagrams/D2_Detailed_Design.md), with [Figure 1, deploy error paths](Design_Diagrams/D2_Figure1_Deploy_Error_Paths.png) and [Figure 2, app lifecycle](Design_Diagrams/D2_Figure2_App_Lifecycle.png)
- D2 peer review: [Peer_Review_Notes.md](Design_Diagrams/Peer_Review_Notes.md)

**Conventions.** In the D0 diagrams, a solid blue box is a component we build, a dashed grey box is an outside system, a yellow cylinder is a data store, a dark oval is a person, a solid arrow is a call from caller to receiver labelled with an interface ID, and a dotted arrow is a database read or write. IDs C1 to C8, DB1, X1, X2 and I1 to I15 come from D0. REQ, NFR and CON IDs come from the Requirements Document, and TC IDs from the Test Plan.

**Components:**

| ID | Component | Purpose | Owner |
| --- | --- | --- | --- |
| C1 | tiny CLI | Turns the owner's typed commands into Control API requests. | Pratham |
| C2 | MCP server | Turns a coding agent's tool calls into Control API requests. | Pratham |
| C3 | Dashboard | Shows the owner their apps and invites in a browser. | Pratham |
| C4 | Router | Decides whether each viewer request may reach an app. | Pratham |
| C5 | Control API | Checks owner requests and records apps and invites. | Phani |
| C6 | Builder | Turns an uploaded app folder into a runnable container image. | Phani |
| C7 | Sleeper | Starts and stops app containers based on use. | Phani |
| C8 | App containers | Run one owner app each, walled off from the others. | Phani |
| DB1 | Postgres | Stores owners, apps, invites, sessions, login codes, tokens and secrets. | Phani |
| X1 | Docker (outside) | Builds and runs containers on the server. | not ours |
| X2 | Resend (outside) | Delivers the login-code email. | not ours |

**Specifications:** [Requirements_Document.md](Requirements_Document.md) (version 1.1), [Technical_Specification.md](Technical_Specification.md) (version 1.1) and [Test_Plan.md](Test_Plan.md).

**Traceability matrix.** Every REQ, NFR and CON ID maps to a design element and at least one test case. There are no orphans.

| Req ID | Description | Design Component (D0/D1/D2) | Status | Test Case |
| --- | --- | --- | --- | --- |
| REQ-01 | One command deploys an app and returns a private link | C1, C2, C5, C6, C8; POST /v1/apps; Algorithm C | Designed | TC-011 to 013 |
| REQ-02 | A deploy with no start script fails and leaves nothing running | C6 Algorithm C step 2; D2 Figure 1 cleanup | Designed | TC-021 to 022 |
| REQ-03 | Saved data survives redeploy and sleep | C8 per-app data folder | Designed | TC-031 to 032 |
| REQ-04 | A coding agent deploys, lists, invites and revokes through tools | C2 MCP server; I2, I5 | Designed | TC-041 to 042 |
| REQ-05 | An owner invites a person by email | C1, C5; invites table; POST /v1/apps/{app}/invites | Designed | TC-051 to 053 |
| REQ-06 | A viewer logs in with an emailed 6-digit code | C4 Algorithm B; login_codes, sessions; I11 | Designed | TC-061 to 063 |
| REQ-07 | Wrong, expired or used codes are refused | C4 Algorithm B steps 4 and 5 | Designed | TC-071 to 073 |
| REQ-08 | An uninvited email gets no code and the same page | C4 Algorithm B step 1 | Designed | TC-081 to 082 |
| REQ-09 | A viewer who is not invited gets access denied | C4 Algorithm A step 4 | Designed | TC-091 to 093 |
| REQ-10 | The app is told who is viewing and the header cannot be faked | C4 Algorithm A steps 1 and 6; I13 | Designed | TC-101 to 103 |
| REQ-11 | A removed person is cut off within 1 s | C1, C4, C5; Postgres NOTIFY; DELETE invite endpoint | Designed | TC-111 to 113 |
| REQ-12 | An owner manages apps and invites in a browser | C3 Dashboard; I6 | Designed | TC-121 to 122 |
| REQ-13 | Idle apps sleep and wake on the next request | C7 Algorithm D; I14, I15 | Designed | TC-131 to 132 |
| REQ-14 | One app cannot reach another app's files or network | C8 per-app network and folder | Designed | TC-141 to 143 |
| REQ-15 | An owner logs in and gets a deploy token | C1, C5; POST /v1/login/start and verify; deploy_tokens | Designed | TC-151 to 153 |
| REQ-16 | An owner sets encrypted secrets for an app | C1, C5; app_secrets; PUT env endpoint | Designed | TC-161 to 162 |
| REQ-17 | An owner deletes an app and its data | C1, C5; DELETE /v1/apps/{app} | Designed | TC-171 to 172 |
| NFR-01 | Deploy, code email and first view times | D2 Figure 1; Algorithm C; I11 | Designed | TC-N11 to N13 |
| NFR-02 | Wake and revoke times | C7 Algorithm D; Postgres NOTIFY | Designed | TC-N21 to N23 |
| NFR-03 | About 20 apps on one budget server | Container limits; idle stop | Designed | TC-N31 to N32 |
| NFR-04 | No plain-text secrets, HTTPS only, fail closed | Hash columns; Caddy; log redaction; Router fails closed | Designed | TC-N41 to N43 |
| NFR-05 | Daily email cap and data retention | Email cap check; nightly cleanup; log rotation | Designed | TC-N51 to N52 |
| NFR-06 | First-time owner deploys within 10 minutes | C1, C2; README | Designed | TC-N61 to N62 |
| NFR-07 | Recovery within 2 minutes after a restart | C7 restart rebuild; per-app data folder; nightly backup | Designed | TC-N71 |
| CON-01 | Untrusted code and a weak container wall | C4, C6, C8; app_secrets | Designed | TC-141 to 143, TC-102 |
| CON-02 | One server at $20 to $30 a month | C7 Sleeper; one server | Designed | TC-N21, TC-N31 |
| CON-03 | Resend free tier limits | Email cap check; sessions; NOTIFY | Designed | TC-N51, TC-111 |
| CON-04 | Keep minimal viewer data, no code scanning | DB1 schema; nightly cleanup; Ethics Statement | Designed | TC-N52 |

## 4. Project Tasks and Timeline

The task list, milestones (M1 Dec 4, 2026 to M5 Apr 23, 2027), timeline, effort matrix and risk register are in [Project_Plan.md](Planning/Project_Plan.md) and [Tasklist.md](Tasklist.md). The timeline chart is [Figure1_Timeline.png](Planning/Figure1_Timeline.png).

## 5. ABET Concerns Essay

Our Week 3 constraints essay named four constraints that shape the design. Security: apps run untrusted code and Docker is not a strong wall, so every app gets its own container, network and data folder, and the Router is the only way in. Economic: one server on a $20 to $30 a month budget and Resend's free tier of 100 emails a day, so idle apps sleep and sessions last 30 days. Ethical: we keep only a viewer's email, session and invites, and we do not scan owner code. Privacy and data handling are covered in [Ethics_Statement.md](Ethics_Statement.md).

**AI use.** We used Claude to help draft, format and review our documents, slides and diagrams from our own notes and decisions. The requirements, priorities, design decisions, test cases and estimates are our team's own work, and we reviewed every document before submitting it.

## 6. PPT Slideshow

Final presentation: [TinyCloud_Presentation_Final.pdf](TinyCloud_Presentation_Final.pdf).

## 7. Self-Assessment Essays

**Phani Bharadwaj Jarugumilli.** I learned to turn an idea into documents another person could build from: measurable requirements, defined edge cases and a traceability matrix. The decision I am proudest of is making the Router the only way into any app, with emailed-code login and no accounts. I would start the design work earlier, since we fell behind and lost time for feedback. The least certain part of our design is app isolation, which we will test first at M2.

**Pratham Prabhu.** I learned how to turn our design into a plan, requirements and test cases that someone else could follow, with every test tracing back to a requirement. The decision I am proudest of is cutting our Must list down to the demo path only, so our MVP stays realistic. I would start the planning earlier, since we fell behind and finished several documents late.

## 8. Professional Biographies

**Phani Bharadwaj Jarugumilli** is a senior in Computer Science at the University of Cincinnati, graduating in May 2027. He spent a year as a software engineering co-op at Kernel (YC S25), a startup that builds browser infrastructure for AI agents, where he owned backend and infrastructure work end to end, including deployments, CI checks and production incident triage. He is looking for full-time software engineering roles at devtools and SaaS startups.

**Pratham Prabhu** is a senior in Computer Science at the University of Cincinnati, graduating in spring 2027. He is an AI software developer intern at CMD MedTech, where he built Astro, an internal quality management platform for regulated medical device work, and he previously worked as a full-stack engineer at Beginn Healthcare, building patient and clinician dashboards in React and TypeScript with Node.js APIs. He is interested in full-stack development and applied AI.

## 9. Budget

No expenses to date. No items have been donated. Testing will start on a spare Linux laptop owned by a team member, at no cost.

## 10. Appendix

**References**

- Docker Engine documentation: https://docs.docker.com/engine/
- Model Context Protocol: https://modelcontextprotocol.io/
- Resend documentation: https://resend.com/docs
- PostgreSQL 16 documentation: https://www.postgresql.org/docs/16/
- Caddy documentation: https://caddyserver.com/docs/
- Third-party attributions: [NOTICE](NOTICE)

**Repository links**

- Repository: https://github.com/senior-design-uc-2026/senior-design
- Final tagged version: https://github.com/senior-design-uc-2026/senior-design/tree/cs5001-final

**Meeting notes**

- Dec 8, 2026, advisor review with Pratyush Srivastava: reviewed the Requirements Document and Technical Specification. He agreed with the core flow and layers, advised staying flexible on interfaces, building one layer and phase at a time, and trying a spare local device as the V1 server first. Outcome: OQ-02 updated, logged as Requirements Document version 1.1.

**Effort (45 hours per member)**

| Member | Notebook | Total hours |
| --- | --- | --- |
| Phani Bharadwaj Jarugumilli | [jarugumilli_notebook.md](notebooks/jarugumilli_notebook.md) | 46 |
| Pratham Prabhu | [prabhu_notebook.md](notebooks/prabhu_notebook.md) | 46 |

Each notebook has one entry per week, Weeks 1 to 14, with hours, decisions and blockers. Commit history: https://github.com/senior-design-uc-2026/senior-design/commits
