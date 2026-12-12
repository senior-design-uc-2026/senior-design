# Design Notebook: Phani Bharadwaj Jarugumilli

CS 5001 Senior Design I, Fall 2026

Project: Tiny Cloud

Team members: Phani Bharadwaj Jarugumilli, Pratham Prabhu

Advisor: Pratyush Srivastava

Entries marked "Reconstructed" were written after the fact from commit history, Canvas submissions and our documents. Dates in brackets are when the work was done, which for several assignments was after the due date.

| Week | Worked on | Decisions | Hours | Blockers |
| --- | --- | --- | --- | --- |
| 1 | Course setup, formed the team with Pratham, created the class repository and README [Sep 10]. Reconstructed. | Use one shared GitHub repository for all documents. | 2 | None. |
| 2 | Assignment 2: team and project description. Reconstructed. | Submit as a two-person team. | 2 | No project idea locked yet. |
| 3 | Assignment 3: advisor, constraints essay and team contract [contract Nov 5]. Reconstructed. | Pratyush Srivastava as industry advisor. Set team rules in the contract. | 3 | Finding an advisor and settling the project idea. |
| 4 | Assignment 4: user stories, use case and acceptance criteria [Nov 11]. | Five stories, US-01 to US-05, including a hidden stakeholder: the owner of another app on the same server. | 3 | Running behind the course schedule. |
| 5 | Assignment 5: D0 high-level design, block diagram and data-flow diagram [Nov 25 to 26]. | Client-server, layered design on one server. The Router is the only way into any app. Rejected microservices. | 5 | Catching up on several overdue assignments at once. |
| 6 | Assignment 6: D1 data model and API contract, reviewed Pratham's draft [Nov 25]. Reconstructed. | Postgres for platform data, one SQLite file per app in its own /data folder. | 2 | None. |
| 7 | Assignment 7: D2 detailed design, edge cases EC-01 to EC-44, traceability table and peer review with team HepatoFusion [Dec 7 to 8]. | Per-app 1 GB storage limit enforced, a change that came from peer review (PR-1). Owner login and secrets added to the design. | 5 | Merging D0, D1 and D2 into one packet without breaking formatting. |
| 8 | Assignment 8: reviewed Pratham's task plan and corrected milestone statuses [Dec 7]. Reconstructed. | Owner split from D0: Pratham owns what people touch, I own what runs the platform. | 2 | None. |
| 9 | Assignment 9: reviewed the Requirements Document and Technical Specification, met Pratyush on Dec 8, made the version 1.1 edits and committed both files [Dec 11]. | OQ-02 changed after the advisor review: test on a spare local device first, then a rented server. | 4 | Advisor review had to happen before the record could be written. |
| 10 | Assignment 10: reviewed the test plan, fixed version and wording issues, committed Test_Plan.md [Dec 11]. | Test case IDs kept exactly as in the Week 9 matrix, so no renumbering was needed. | 3 | None. |
| 11 | Assignment 11: ethics and responsible-use statement, gitleaks CI and NOTICE file [Nov 12]. | Store only a viewer's email, session and invites. Hash every code and token. | 4 | None. |
| 12 | Assignment 12: presentation draft and advisor feedback. Reconstructed. | Keep the slides non-technical, as Pratyush advised. | 3 | None. |
| 13 | Assignment 13: final presentation. Reconstructed. | Present the phased plan and the Expo demo path. | 4 | None. |
| 14 | Assignment 14: final design report, this notebook and the team assessment [Dec 11]. | README as the report, with the traceability matrix in section 3. | 4 | Collecting hours and bios from both members. |

**Total hours: 46**

**Summary.** I set up the repository and wrote most of the early design documents: the project description, user stories, D0, D2, the peer review notes and the ethics statement, and I made 29 of the team's 38 commits. Pratham drafted D1, the project plan, the requirements and technical specification, and the test plan, and I reviewed and corrected those before submission. We fell behind the course schedule and caught up in November and December, which is why several entries are dated after their due dates.
