# Technical Specification Document

CS 5001 Senior Design I, Assignment 9

Project: Tiny Cloud

Team members: Pratham Prabhu, Phani Bharadwaj Jarugumilli

Advisor: Pratyush Srivastava

## 1. Version and change log

This specification traces to Requirements Document version 1.1, Dec 11, 2026.

| **Version** | **Date**     | **Change**                                                            | **Author**                                  |
|-------------|--------------|-----------------------------------------------------------------------|---------------------------------------------|
| 1.0         | Dec 8, 2026  | First version, consolidated from D0 to D2 with no new design.         | Pratham Prabhu, Phani Bharadwaj Jarugumilli |
| 1.1         | Dec 11, 2026 | Traces to Requirements Document 1.1. Added the advisor review record. | Pratham Prabhu, Phani Bharadwaj Jarugumilli |

## 2. Architecture summary

Tiny Cloud runs on one rented Linux server. Caddy takes every HTTPS request. Owner requests go to the C5 Control API, and viewer requests go to the C4 Router. Owners reach the Control API through the C1 tiny CLI, the C2 MCP server or the C3 Dashboard. The Control API records apps, invites and secrets in DB1 Postgres and asks the C6 Builder to turn an uploaded folder into an image. The Router checks every viewer request against Postgres, sends login codes through Resend, asks the C7 Sleeper to wake the app if needed, and forwards allowed requests to the app's own C8 container with X-Tiny-Email set. All services run on the one server. Postgres listens on localhost only, and each app container sits on its own Docker network with no published ports. The pattern is client-server and layered, with deploy as a pipeline.

Two flows carry the data. In the deploy flow, an app folder goes from the CLI or MCP server to the Control API, then the Builder and Docker, and a private link comes back. In the viewer flow, a request reaches the Router, which checks the invite, emails a code, sets a session cookie, wakes the app and forwards the request. The diagrams are in Design_Diagrams/D0_High_Level_Design.md, Figures 1 and 2, and the D2 deploy and lifecycle figures are in Design_Diagrams/D2_Detailed_Design.md.

## 3. Interfaces and data formats

| **ID** | **From and to**                   | **Input and output**                                                  | **Format and protocol**           | **Error behavior**                                                                                           |
|--------|-----------------------------------|-----------------------------------------------------------------------|-----------------------------------|--------------------------------------------------------------------------------------------------------------|
| I1     | Owner to CLI                      | Command, folder, emails; printed link and status                      | Text, terminal                    | Plain error. Exit 1 server error, 2 bad command, 3 server unreachable                                        |
| I2     | Agent to MCP server               | Tool name and arguments; tool result                                  | JSON, MCP over stdio              | invalid_argument, folder_not_found, not_logged_in, server_unreachable, plus Control API codes                |
| I3     | Owner to Dashboard                | Clicks and form fields; web pages                                     | HTML, HTTPS                       | Error message on the page                                                                                    |
| I4, I5 | CLI and MCP server to Control API | Deploy token, app name, archive or email; app, link, status           | JSON or multipart, HTTPS          | 400, 401, 404, 409 with an error code, shown to the owner or agent                                           |
| I6     | Dashboard to Control API          | Session cookie, invite or revoke; updated list                        | JSON, HTTPS                       | 401 goes to login; 404 shown on the page, and invite_not_found on revoke counts as done; 5xx shows try again |
| I7     | Control API to Builder            | Archive, app, deploy ID; image ID and log                             | Multipart and JSON, local HTTP    | 400 build errors, 503 builder_busy, 502 builder_unavailable; deploy marked failed                            |
| I8     | Builder to Docker                 | Build context; image ID, build log                                    | Docker Engine API, Unix socket    | Stop at 120 s with build_failed                                                                              |
| I9     | Control API to Postgres           | Owners, apps, invites, secrets                                        | SQL, Postgres protocol            | 500 or 503 db_unavailable; transactions save nothing partial                                                 |
| I10    | Viewer to Router                  | Request, cookie, email or code; app page, login page or access denied | HTML, HTTPS                       | Login page, code not valid, or 403 access denied                                                             |
| I11    | Router to Resend                  | Email, code, app name; message ID                                     | JSON, HTTPS                       | Retry once, then could not send code, try again                                                              |
| I12    | Router to Postgres                | Email, code hash, session hash; yes or no                             | SQL, Postgres protocol            | Fail closed with try again later                                                                             |
| I13    | Router to app container           | Request plus X-Tiny-Email; app response                               | HTTP on the app's private network | App is starting for up to 2 s, then app unavailable                                                          |
| I14    | Router to Sleeper                 | App name; ready and address                                           | JSON, local HTTP                  | Not ready after 2 s; 404 unknown_app                                                                         |
| I15    | Sleeper to Docker                 | Start or stop, container ID; state                                    | Docker Engine API, Unix socket    | Log it, mark the app failed, retry at most once per 30 s                                                     |

Control API endpoints. The CLI and MCP server send Authorization: Bearer with the deploy token, and the Dashboard sends the owner's session cookie. Times are UTC in ISO 8601, and errors use the shape error code plus message.

| **Endpoint**                          | **Input**                                                                        | **Success**                                                       | **Errors**                                                                                                                                                                                       |
|---------------------------------------|----------------------------------------------------------------------------------|-------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| POST /v1/login/start                  | email                                                                            | 200 check your email, the same for every email                    | 400 bad_email                                                                                                                                                                                    |
| POST /v1/login/verify                 | email, 6-digit code                                                              | 200 deploy token, shown once, valid 90 days                       | 400 bad_code, 401 code_not_valid                                                                                                                                                                 |
| POST /v1/apps                         | name of 3 to 30 lowercase letters, digits or dashes; .tar.gz archive up to 50 MB | 201 app, owner, url, status, deployed_at                          | 400 bad_name, archive_too_large, missing_start_script, unsafe_archive, build_failed, start_failed; 401 bad_token; 409 deploy_in_progress; 502 Builder or Sleeper unreachable; 503 db_unavailable |
| GET /v1/apps                          | none                                                                             | 200 list of app, url, status, invite count                        | 401 bad_token                                                                                                                                                                                    |
| POST /v1/apps/{app}/invites           | email up to 254 characters                                                       | 201 app, lowercase email, invited_at                              | 400 bad_email, 401 bad_token, 404 app_not_found, 409 already_invited                                                                                                                             |
| DELETE /v1/apps/{app}/invites/{email} | app, email                                                                       | 200 app, email, revoked_at                                        | 401 bad_token, 404 app_not_found or invite_not_found                                                                                                                                             |
| PUT /v1/apps/{app}/env/{name}         | value up to 4 KB                                                                 | 200, used at the next start                                       | 400 bad_name, 401 bad_token, 404 app_not_found                                                                                                                                                   |
| DELETE /v1/apps/{app}                 | app                                                                              | 200; container, image, network, data, secrets and invites removed | 401 bad_token, 404 app_not_found, 409 deploy_in_progress                                                                                                                                         |

Viewer-facing pages are HTML forms on each app's host, covered by I10: the login page, the code request, the code check, and a health check that returns only ok. These are the only public pages, as in the Ethics Statement. Internal endpoints: Builder POST /builds and Sleeper POST /apps/{app}/ensure, as in I7 and I14. MCP tools: deploy_app, list_apps, invite_person, revoke_person, set_env and delete_app. CLI commands: login, deploy, list, invite, revoke, env set and delete.

Database schema, DB1 Postgres. PK is primary key, FK foreign key, UQ unique.

| **Table**     | **Columns**                                                                                                            |
|---------------|------------------------------------------------------------------------------------------------------------------------|
| owners        | id PK, email UQ, handle UQ, created_at                                                                                 |
| apps          | id PK, owner_id FK, name, hostname UQ, status of deploying, running, stopped, starting or failed, image_id, created_at |
| invites       | app_id FK with cascade delete and email together PK, created_at                                                        |
| sessions      | token_hash PK, email, created_at, expires_at                                                                           |
| login_codes   | id PK, email, code_hash, tries, created_at, expires_at, used_at                                                        |
| deploy_tokens | id PK, owner_id FK, token_hash UQ, created_at, expires_at, revoked_at                                                  |
| app_secrets   | app_id FK with cascade delete and name together PK, value_enc, nonce, created_at                                       |

Each app keeps its own SQLite file in its /data folder, which is not part of this schema. Example deploy response: {"app": "poll", "owner": "pratham", "url": "https://poll-pratham.tinycloud.dev", "status": "running", "deployed_at": "2026-11-24T19:45:00Z"}. Example error: {"error": "missing_start_script", "message": "package.json has no start script. Add one and deploy again."}.

## 4. Technology stack

| **Layer**            | **Choice**                                      | **Justification**                                                                          |
|----------------------|-------------------------------------------------|--------------------------------------------------------------------------------------------|
| Language and runtime | TypeScript on Node.js 22                        | Both of us have built Node servers, and the MCP SDK is TypeScript. REQ-04, CON-02          |
| HTTP server          | Fastify 5                                       | Fast with built-in request checks for the Control API and Router. REQ-01, NFR-01           |
| Proxy                | @fastify/http-proxy, MIT                        | Handles streaming and WebSockets, which the 1-second revoke uses. REQ-10, REQ-11           |
| HTTPS                | Caddy 2 with a wildcard certificate             | Gets and renews certificates and redirects HTTP. NFR-04                                    |
| Platform data        | PostgreSQL 16 with the pg driver                | Transactions, unique rules and NOTIFY for revoke. REQ-05, REQ-11, NFR-02                   |
| App data             | One SQLite file per app in its own /data folder | Kept across redeploys and out of reach of other apps, as in D0 decision D4. REQ-03, REQ-14 |
| Containers           | Docker Engine through dockerode                 | A container per app with limits, at low cost. REQ-14, CON-01, CON-02                       |
| Email                | Resend SDK, free tier                           | One HTTPS call, no mail server of our own. REQ-06, CON-03                                  |
| CLI                  | commander                                       | Simple command parsing for the tiny CLI. REQ-01                                            |
| Agent tools          | MCP TypeScript SDK                              | Works with Claude Code, Cursor and Codex. REQ-04                                           |
| Dashboard            | React 18 with Vite 5, served by the Control API | No extra server process. REQ-12                                                            |
| Tests                | Vitest 2 and autocannon 8                       | Unit, integration and load tests; autocannon is MIT, unlike AGPL k6. NFR-01 to NFR-03      |
| Secret scanning      | gitleaks 8 in GitHub Actions                    | Catches keys before they reach the repo. NFR-04                                            |

## 5. Known constraints

| **ID** | **Constraint**                                                                                               | **What it rules out or forces**                                                                                                                                                                                                                                |
|--------|--------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| CON-01 | Security: apps run untrusted code and Docker is not a strong wall.                                           | Forces a container per app with a memory limit and its own data, apps reachable only through the Router, the Router dropping client identity headers, builds with no secrets, and encrypted secrets. Rules out claiming the platform is safe for hostile code. |
| CON-02 | Economic: one rented server, $20 to $30 a month including the domain, paid by us.                          | Forces idle apps to stop after 10 minutes and wake in under 2 s so 20 apps fit on one machine. Rules out managed databases and more servers.                                                                                                                   |
| CON-03 | Economic: Resend's free tier allows 100 emails a day and 3,000 a month and needs a verified domain.          | Forces long 30-day sessions so codes are rare, one login for every app, and revoke within 1 s to cover a long session in the wrong hands.                                                                                                                      |
| CON-04 | Ethical: we keep only a viewer's email, session and invites, and scanning owner code is out of scope for V1. | Rules out viewer profiles, names and tracking. Forces our report to say plainly what Tiny Cloud does and does not protect viewers against.                                                                                                                     |

## 6. Traceability matrix

Status is Designed, which will later change upon entering the build phase in Spring. Test case IDs are used in our Week 10 test plan, Test_Plan.md.

| **Req ID** | **Description**                                                  | **Design Component (D0/D1/D2)**                         | **Status** | **Test Case**         |
|------------|------------------------------------------------------------------|---------------------------------------------------------|------------|-----------------------|
| REQ-01     | One command deploys an app and returns a private link            | C1, C2, C5, C6, C8; POST /v1/apps; Algorithm C          | Designed   | TC-011 to 013         |
| REQ-02     | A deploy with no start script fails and leaves nothing running   | C6 Algorithm C step 2; D2 Figure 1 cleanup              | Designed   | TC-021 to 022         |
| REQ-03     | Saved data survives redeploy and sleep                           | C8 per-app data folder                                  | Designed   | TC-031 to 032         |
| REQ-04     | A coding agent deploys, lists, invites and revokes through tools | C2 MCP server; I2, I5                                   | Designed   | TC-041 to 042         |
| REQ-05     | An owner invites a person by email                               | C1, C5; invites table; POST /v1/apps/{app}/invites      | Designed   | TC-051 to 053         |
| REQ-06     | A viewer logs in with an emailed 6-digit code                    | C4 Algorithm B; login_codes, sessions; I11              | Designed   | TC-061 to 063         |
| REQ-07     | Wrong, expired or used codes are refused                         | C4 Algorithm B steps 4 and 5                            | Designed   | TC-071 to 073         |
| REQ-08     | An uninvited email gets no code and the same page                | C4 Algorithm B step 1                                   | Designed   | TC-081 to 082         |
| REQ-09     | A viewer who is not invited gets access denied                   | C4 Algorithm A step 4                                   | Designed   | TC-091 to 093         |
| REQ-10     | The app is told who is viewing and the header cannot be faked    | C4 Algorithm A steps 1 and 6; I13                       | Designed   | TC-101 to 103         |
| REQ-11     | A removed person is cut off within 1 s                           | C1, C4, C5; Postgres NOTIFY; DELETE invite endpoint     | Designed   | TC-111 to 113         |
| REQ-12     | An owner manages apps and invites in a browser                   | C3 Dashboard; I6                                        | Designed   | TC-121 to 122         |
| REQ-13     | Idle apps sleep and wake on the next request                     | C7 Algorithm D; I14, I15                                | Designed   | TC-131 to 132         |
| REQ-14     | One app cannot reach another app's files or network              | C8 per-app network and folder                           | Designed   | TC-141 to 143         |
| REQ-15     | An owner logs in and gets a deploy token                         | C1, C5; POST /v1/login/start and verify; deploy_tokens  | Designed   | TC-151 to 153         |
| REQ-16     | An owner sets encrypted secrets for an app                       | C1, C5; app_secrets; PUT env endpoint                   | Designed   | TC-161 to 162         |
| REQ-17     | An owner deletes an app and its data                             | C1, C5; DELETE /v1/apps/{app}                           | Designed   | TC-171 to 172         |
| NFR-01     | Deploy, code email and first view times                          | D2 Figure 1; Algorithm C; I11                           | Designed   | TC-N11 to N13         |
| NFR-02     | Wake and revoke times                                            | C7 Algorithm D; Postgres NOTIFY                         | Designed   | TC-N21 to N23         |
| NFR-03     | About 20 apps on one budget server                               | Container limits; idle stop                             | Designed   | TC-N31 to N32         |
| NFR-04     | No plain-text secrets, HTTPS only, fail closed                   | Hash columns; Caddy; log redaction; Router fails closed | Designed   | TC-N41 to N43         |
| NFR-05     | Daily email cap and data retention                               | Email cap check; nightly cleanup; log rotation          | Designed   | TC-N51 to N52         |
| NFR-06     | First-time owner deploys within 10 minutes                       | C1, C2; README                                          | Designed   | TC-N61 to N62         |
| NFR-07     | Recovery within 2 minutes after a restart                        | C7 restart rebuild; per-app data folder; nightly backup | Designed   | TC-N71                |
| CON-01     | Untrusted code and a weak container wall                         | C4, C6, C8; app_secrets                                 | Designed   | TC-141 to 143, TC-102 |
| CON-02     | One server at $20 to $30 a month                               | C7 Sleeper; one server                                  | Designed   | TC-N21, TC-N31        |
| CON-03     | Resend free tier limits                                          | Email cap check; sessions; NOTIFY                       | Designed   | TC-N51, TC-111        |
| CON-04     | Keep minimal viewer data, no code scanning                       | DB1 schema; nightly cleanup; Ethics Statement           | Designed   | TC-N52                |

## 7. Advisor review

We spoke with Pratyush Srivastava on December 8, 2026 to align this document with the Requirements Document, and asked for his feedback and overall guidance. He agreed with the core flow we mapped out and with the core spread of the layers, and he found the technology stack a good starting point. He advised us to stay flexible as the interfaces evolve to match future needs, and to watch for technologies that prove incompatible once we begin implementing, since that may require changes. For the constraints, he suggested we first explore a free option for V1, running on a spare local device that acts as a server, and then look into efficient, economical solutions. He advised us to take one layer and one phase at a time, keeping them isolated, so that scope does not explode, and he was open to meeting again when implementation begins. The review produced one change: open question OQ-02 in the Requirements Document now says to try a spare local device as the V1 server first, then a rented server inside the $20 to $30 budget. This is logged as Requirements Document version 1.1.
