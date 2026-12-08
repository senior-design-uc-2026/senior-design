# Task List, Milestones, Timeline, and Effort Matrix

CS 5001 Senior Design I, Assignment 8, covering official Assignments 5
and 6

Project: Tiny Cloud

Team members: Pratham Prabhu, Phani Bharadwaj Jarugumilli

Advisor: Pratyush Srivastava

## 1. Scope and conventions

Scope: Pratham owns what owners and viewers touch: C1 tiny CLI, C2 MCP
server, C3 Dashboard and C4 Router. Phani owns what runs the platform:
C5 Control API, C6 Builder, C7 Sleeper, C8 App containers and DB1
Postgres. This split from D0 replaces the role list in our team
contract.

Calendar: Fall tasks run Nov 2 to Dec 4, 2026. The spring term runs Jan
11 to Apr 29, 2027, and we finish by Apr 23, before finals. No work is
planned over Thanksgiving, finals and winter break from Dec 5 to Jan 10,
MLK Day on Jan 18, or spring break from Mar 15 to 21.

AI use: Claude helped lay out the tables. We set the final estimates,
owners and risks ourselves.

Conventions:

- Table dates leave out the year. November and December are 2026,
  January to April are 2027.

- Hours are planned hours: the owner's three-point estimate, (O +
  4M + P) / 6, plus the task buffer.

- * marks a critical path task. B1 to B5 are protected buffer blocks,
  kept for real slips only.

- Bold hours in Table 2 mark the member of primary responsibility.

- L and I in the risk register are likelihood and impact: Low, Medium or
  High.

## 2. Task List

The same list is in Tasklist.md in the repository root.

T1. Obtain the Linux server, Cloudflare DNS and wildcard HTTPS through
Caddy in front of the C4 Router. Owner: Phani.

T2. Investigate request forwarding and login code email on I11 with a
small C4 Router prototype. Owner: Pratham.

T3. Investigate Docker build and wake times for the C6 Builder and C7
Sleeper using one sample Node app. Owner: Phani.

T4. Develop the DB1 Postgres schema and migrations for the six D1 tables
and a secrets table for US-01. Owner: Phani.

T5. Develop Algorithm A, the C4 Router access check, with revoke on
NOTIFY and forwarding on I13. Owner: Pratham.

T6. Develop the C5 Control API endpoints for apps, invites and deploy
tokens. Owner: Phani.

T7. Develop Algorithm B, the login code check, and the login pages in
the C4 Router. Owner: Pratham.

T8. Develop the C6 Builder deploy and redeploy into an isolated C8 App
container with its own SQLite file, kept across redeploys. Owner: Phani.

T9. Develop the C1 tiny CLI commands login, deploy, invite, revoke and
list. Owner: Pratham.

T10. Develop the C7 Sleeper idle stop after 10 minutes and wake on I14.
Owner: Phani.

T11. Develop the C2 MCP server tools for deploy, invite, revoke and
list. Owner: Pratham.

T12. Refine the C6 Builder with a package cache, archive and start
script checks, and owner secrets passed to apps as environment
variables. Owner: Phani.

T13. Develop the C3 Dashboard owner login and screens for apps, viewers
and invites. Owner: Pratham.

T14. Test load and timing for 20 apps across C4 to C8: deploy, wake,
revoke and AC-02.1 login time. Owner: Phani.

T15. Validate C4 Router and C8 App container security against faked
headers, stolen sessions, late revokes and app-to-app access from
AC-05.1. Owner: Pratham.

T16. Document the final report, user guide and demo script for C1 to C8.
Owner: Pratham.

## 3. Milestones List

A rows are course deliverables. M rows are our major milestones and P
rows are progress checks. Status is as of Dec 7, 2026.

| **ID**   | **Date** | **Milestone and what it demonstrates**                                                                                                            | **Verified by**                            | **Status**                     |
|----------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|--------------------------------|
| A1       | Sep 2    | Professional biographies: the skills and co-op work each of us brings.                                                                            | Instructor, graded on Canvas               | Complete                       |
| A2       | Sep 9    | Team formation and project description: the Tiny Cloud goal statement and team.                                                                   | Instructor, graded on Canvas               | Complete                       |
| A3       | Sep 18   | Advisor selection, constraints essay and team contract: Pratyush agreed to advise, budget of \$20 to \$30 a month.                                | Advisor and instructor                     | Done late                      |
| A4       | Sep 28   | User stories and use cases: US-01 to US-05 with acceptance criteria.                                                                              | Instructor, graded on Canvas               | Done late                      |
| A5       | Oct 2    | D0 high-level design: C1 to C8, DB1 and interfaces I1 to I15.                                                                                     | Instructor, graded on Canvas               | Done late                      |
| A6       | Oct 8    | D1 detailed design: data model, Algorithms A and B, API contract.                                                                                 | Instructor, graded on Canvas               | Done late                      |
| A7       | Oct 14   | D2 detailed design and peer review notes: closes the design phase.                                                                                | Instructor and peer team                   | Done late                      |
| A8       | Oct 28   | This plan: every module has a task, owner and date.                                                                                               | Instructor, graded on Canvas               | In progress                    |
| A9       | Oct 30   | Requirements and technical specification: every requirement traces to D0 to D2.                                                                   | Instructor, graded on Canvas               | In progress                    |
| A10      | Nov 4    | Test and validation plan: every Must requirement has a test.                                                                                      | Instructor, graded on Canvas               | In progress                    |
| A11      | Nov 11   | Ethics and responsible-use statement.                                                                                                             | Instructor, graded on Canvas               | Complete                       |
| A12, A13 | Nov 18   | Presentation with advisor feedback, recorded video and peer reviews.                                                                              | Advisor, faculty panel and instructor      | A12 in progress, A13 done late |
| A15      | Nov 25   | Project advisor assessments.                                                                                                                      | Advisor                                    | In progress                    |
| A14      | Dec 2    | Week 14 design report and notebooks, which reproduce these tables.                                                                                | Advisor and instructor                     | In progress                    |
| A16      | Dec 4    | ABET teamwork survey.                                                                                                                             | Instructor                                 | In progress                    |
| M1       | Dec 4    | Ready to build: the server answers over HTTPS, DB1 migrations run twice without error, and the T2 and T3 spike numbers are recorded.              | Advisor, reviews spike notes               | Late                           |
| P1       | Jan 22   | Access check works: the Router forwards an invited email, returns 403 for an uninvited one, and the Control API tests pass.                       | Team, test run shown to advisor            | Planned                        |
| M2       | Feb 12   | Walking skeleton: deploy a sample app, invite an email, log in with a code and open the app.                                                      | Advisor, live demo                         | Planned                        |
| P2       | Mar 5    | Owner tools and sleep: the CLI and MCP server deploy an app, and an idle app sleeps and wakes.                                                    | Advisor, live demo                         | Planned                        |
| M3       | Mar 26   | Feature complete: every Must requirement has working code.                                                                                        | Advisor, demo against the requirement list | Planned                        |
| M4       | Apr 9    | Tested and measured: with 20 apps, deploy under 90 s, wake under 2 s, revoke under 1 s, login under 60 s, and AC-05.1 and the T15 checklist pass. | Advisor, reviews the test report           | Planned                        |
| M5       | Apr 23   | Final demo and report: the demo runs end to end twice and the CS 5002 report is submitted.                                                        | Advisor, instructor and faculty panel      | Planned                        |

## 4. Table 1, Timeline

Task is the short name of the statement with the same ID in section 2.
Finish dates include the task buffer.

| **ID**   | **Task**                         | **Owner** | **Start** | **Finish** | **Depends on** | **Buffer** | **Risks** |
|----------|----------------------------------|-----------|-----------|------------|----------------|------------|-----------|
| A8       | Milestone: Plan                  |           |           | Oct 28     |                |            |           |
| A9       | Milestone: Requirements and spec |           |           | Oct 30     |                |            |           |
| A10      | Milestone: Test plan             |           |           | Nov 4      |                |            |           |
| A11      | Milestone: Ethics statement      |           |           | Nov 11     |                |            |           |
| T1       | Server, DNS and HTTPS            | Phani     | Nov 2     | Nov 13     | none           | 15%        | R7        |
| T2       | Router prototype spike           | Pratham   | Nov 2     | Nov 13     | none           | 15%        | R6        |
| A12, A13 | Milestone: Presentation          |           |           | Nov 18     |                |            |           |
| T3       | Docker timing spike              | Phani     | Nov 16    | Nov 25     | T1             | 20%        | R2, R3    |
| A15      | Milestone: Advisor assessments   |           |           | Nov 25     |                |            |           |
| T4*     | DB1 schema                       | Phani     | Nov 30    | Dec 2      | T1             | 15%        |           |
| A14      | Milestone: Week 14 report        |           |           | Dec 2      |                |            |           |
| B1       | Protected buffer                 | Both      | Dec 3     | Dec 4      | T1 to T4       | 2 days     | R5, R8    |
| A16      | Milestone: Teamwork survey       |           |           | Dec 4      |                |            |           |
| M1       | Milestone: Ready to build        |           |           | Dec 4      | B1             |            |           |
| T5       | Router access check              | Pratham   | Jan 11    | Jan 22     | T2, T4         | 20%        | R1, R4    |
| T6*     | Control API                      | Phani     | Jan 11    | Jan 22     | T4             | 15%        |           |
| P1       | Milestone: Access check works    |           |           | Jan 22     | T5, T6         |            |           |
| T7       | Login code check                 | Pratham   | Jan 25    | Feb 4      | T5             | 15%        | R6        |
| T8*     | Builder deploy                   | Phani     | Jan 25    | Feb 5      | T3, T6         | 20%        | R2        |
| B2       | Protected buffer                 | Both      | Feb 8     | Feb 12     | T5 to T8       | 5 days     | R5, R8    |
| M2       | Milestone: Walking skeleton      |           |           | Feb 12     | B2             |            |           |
| T9       | tiny CLI                         | Pratham   | Feb 15    | Feb 23     | T6, M2         | 15%        |           |
| T10*    | Sleeper                          | Phani     | Feb 15    | Feb 26     | T8, M2         | 20%        | R3        |
| T11      | MCP server                       | Pratham   | Feb 24    | Mar 3      | T9             | 15%        |           |
| P2       | Milestone: Owner tools and sleep |           |           | Mar 5      | T10, T11       |            |           |
| T13      | Dashboard                        | Pratham   | Mar 1     | Mar 11     | T6, T7         | 15%        |           |
| T12*    | Builder refinement and secrets   | Phani     | Mar 1     | Mar 12     | T10            | 15%        | R2        |
| B3       | Protected buffer                 | Both      | Mar 22    | Mar 26     | T9 to T13      | 5 days     | R5, R8    |
| M3       | Milestone: Feature complete      |           |           | Mar 26     | B3             |            |           |
| T15      | Security validation              | Pratham   | Mar 29    | Apr 6      | T13, M3        | 20%        | R1, R4    |
| T14*    | Load and timing tests            | Phani     | Mar 29    | Apr 7      | T12, M3        | 15%        | R1, R3    |
| B4       | Protected buffer                 | Both      | Apr 8     | Apr 9      | T14, T15       | 2 days     | R5, R8    |
| M4       | Milestone: Tested and measured   |           |           | Apr 9      | B4             |            |           |
| T16*    | Final report and demo            | Pratham   | Apr 12    | Apr 16     | T14, T15       | 15%        | R8        |
| B5       | Protected buffer                 | Both      | Apr 19    | Apr 23     | T16            | 5 days     | R5, R8    |
| M5       | Milestone: Final demo and report |           |           | Apr 23     | B5             |            |           |

Critical path: T4, T6, T8, T10, T12, T14 and T16, through B1 to B5. A
slip on any of these moves M5. The other chains end at least one day
before the next protected block.

![Figure 1. Gantt view of Table 1](Figure1_Timeline.png)

Figure 1. Gantt view of Table 1.

## 5. Table 2, Effort Matrix

| **ID** | **Task**                       | **Pratham hours** | **Phani hours** | **Total** |
|--------|--------------------------------|-------------------|-----------------|-----------|
| T1     | Server, DNS and HTTPS          | 1                 | **9**           | 10        |
| T2     | Router prototype spike         | **9**             | 2               | 11        |
| T3     | Docker timing spike            | 1                 | **12**          | 13        |
| T4     | DB1 schema                     | 1                 | **8**           | 9         |
| T5     | Router access check            | **28**            | 4               | 32        |
| T6     | Control API                    | 3                 | **23**          | 26        |
| T7     | Login code check               | **16**            | 2               | 18        |
| T8     | Builder deploy                 | 2                 | **18**          | 20        |
| T9     | tiny CLI                       | **12**            | 2               | 14        |
| T10    | Sleeper                        | 2                 | **21**          | 23        |
| T11    | MCP server                     | **10**            | 2               | 12        |
| T12    | Builder refinement and secrets | 2                 | **15**          | 17        |
| T13    | Dashboard                      | **22**            | 3               | 25        |
| T14    | Load and timing tests          | 4                 | **11**          | 15        |
| T15    | Security validation            | **11**            | 4               | 15        |
| T16    | Final report and demo          | **12**            | 8               | 20        |
|        | Total                          | 136               | 144             | 280       |

Balance: Pratham has 136 hours, 49%, and Phani has 144 hours, 51%. The 8
hour gap comes from fall setup, and we accept it. That is about 8 to 9
hours a week each in spring. At each milestone we compare logged hours
with this table. If one of us is more than 10% ahead, the other takes
the next support work on that person's open tasks, starting with test
scripts for T14 or T15.

## 6. Work breakdown structure

| **Phase**          | **Tasks**                                                                                                       |
|--------------------|-----------------------------------------------------------------------------------------------------------------|
| 1 Fall setup       | 1.1 T1 Server, DNS and HTTPS; 1.2 T2 Router prototype spike; 1.3 T3 Docker timing spike; 1.4 T4 DB1 schema      |
| 2 Walking skeleton | 2.1 T5 Router access check; 2.2 T6 Control API; 2.3 T7 Login code check; 2.4 T8 Builder deploy                  |
| 3 Features         | 3.1 T9 tiny CLI; 3.2 T10 Sleeper; 3.3 T11 MCP server; 3.4 T12 Builder refinement and secrets; 3.5 T13 Dashboard |
| 4 Verification     | 4.1 T14 Load and timing tests; 4.2 T15 Security validation                                                      |
| 5 Delivery         | 5.1 T16 Final report and demo                                                                                   |

## 7. Risk register

| **ID** | **Risk**                                                                              | **Category** | **L** | **I** | **Strategy** | **Mitigation**                                                                                                       | **Owner** | **Trigger**                                 |
|--------|---------------------------------------------------------------------------------------|--------------|-------|-------|--------------|----------------------------------------------------------------------------------------------------------------------|-----------|---------------------------------------------|
| R1     | Revoke takes more than 1 s, failing AC-04.1.                                          | Technical    | M     | H     | Reduce       | Write the revoke timing test before the feature in T5. T14 and T15 check it again.                                   | Pratham   | The revoke test fails once.                 |
| R2     | Deploy takes more than 90 s because npm install is slow.                              | Technical    | M     | M     | Reduce       | Measure in the T3 spike. Add a package cache in T12.                                                                 | Phani     | A spike deploy takes over 60 s.             |
| R3     | A cold wake takes more than 2 s.                                                      | Technical    | M     | M     | Reduce       | Measure in T3. T10 has 20% buffer. Keep recently used apps awake longer if needed.                                   | Phani     | Median wake is over 1.5 s.                  |
| R4     | An uninvited viewer reaches an app through a faked header or a Router bug.            | Technical    | L     | H     | Avoid        | The Router strips X-Tiny-Email and fails closed, as in D0 decision D3. T15 tests both.                               | Pratham   | Any test returns 200 where 403 is expected. |
| R5     | One of us loses one to two weeks to job interviews, a co-op change, illness or exams. | Team         | M     | H     | Reduce       | No tasks in finals or breaks. Each module has a written interface so the other can take it over. Weekly status note. | Phani     | A task is a week late.                      |
| R6     | Resend's free tier of 100 emails a day runs out during testing or the demo.           | External     | M     | M     | Reduce       | The 60 s code limit from D1, one login for every app, and a test inbox for tests.                                    | Pratham   | More than 50 codes sent in one day.         |
| R7     | The server costs more than \$30 a month or a certificate fails.                       | External     | L     | M     | Accept       | Set the server up in fall in T1 so problems show early. Watch the bill and Caddy logs.                               | Phani     | A bill over \$30 or a failed certificate.   |
| R8     | Spring build runs late and M3 slips.                                                  | Team         | M     | H     | Reduce       | Protected blocks B1 to B5. Cut Should requirements first, never isolation, access or the demo.                       | Pratham   | P2 is missed by more than 3 days.           |

The high-impact risks R1, R4, R5 and R8 appear in the Risks column of
Table 1.
