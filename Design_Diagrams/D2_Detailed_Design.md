# D2 Detailed Design

CS 5001 Senior Design I, Assignment 7

**Project:** Tiny Cloud

**Team members:** Pratham Prabhu, Phani Bharadwaj Jarugumilli

**Advisor:** Pratyush Srivastava

## 1. Header, conventions, and overview

**Goal statement:** Tiny Cloud lets a person who built an app with a coding agent put it online at a private link in under 90 seconds, so that only the people they invite can open it, without anyone writing login code or making an account.

**Conventions (also on each figure):** Figure 1: a white box is a step we build, a gray box is an error the owner sees, a solid arrow is the next step, a dashed arrow is a failed check that stops the deploy. Figure 2: a box is a state saved in `apps.status`, an arrow is a change labelled with its trigger. IDs C1 to C8, DB1, I1 to I15 and D1 to D6 are from D0. FR, NFR, EC and R IDs are new here.

**Overview.** An owner, or the owner's coding agent, deploys an app with one command and gets a private link. Invited viewers open it and enter an emailed 6-digit code. One Router decides every viewer request, each app runs in its own container, and idle apps sleep. D1 detailed the Router (C4), Control API (C5) and Postgres (DB1). D2 finishes C1, C2, C3, C6, C7, C8 and the glue parts (owner login, email, configuration, logging).

**Known gaps and open questions:**

1. D0 and D1 never defined owner login, deploy tokens, secrets storage (US-01 promises it) or deleting an app. D2 adds them.
2. D0 interface I7 passed a local file path. D2 changes it.
3. The "app rules" in UC-01 were never written down. D2 defines them (Node.js 22 only at launch).
4. The 90-second deploy goal and the 120-second build cap in I8 differ (NFR-01). The timing and 20-app targets are not measured yet.

D2 adds to the D1 data model: `deploy_tokens.expires_at`, `login_codes.created_at`, and a new table `app_secrets` (`app_id` FK with cascade delete, `name`, `value_enc`, `nonce`, `created_at`; primary key `app_id`, `name`). `apps.status` takes the values `deploying`, `running`, `stopped`, `starting`, `failed`.

## 2. Finished components, the D2 diagrams

![D2 Figure 1: deploy flow with error paths](D2_Figure1_Deploy_Error_Paths.png)

**Figure 1.** Deploy flow with error paths.

![D2 Figure 2: app lifecycle state machine](D2_Figure2_App_Lifecycle.png)

**Figure 2.** App lifecycle state machine.

### C1 tiny CLI

- **Data:** no persistent data on the server. The owner's computer keeps `~/.tiny/config.json` (server URL, deploy token, mode 600).
- **Behavior:** check the name (3 to 30 characters: lowercase letters, digits, dashes) and the folder, pack it as `.tar.gz` without `node_modules` (stop over 50 MB), send it, print the link or the error.
- **Interface:** `tiny login`, `deploy <folder> --name <app>`, `list`, `invite <app> <email>`, `revoke <app> <email>`, `env set <app> NAME=value`, `delete <app>`. Exit codes: 0 success, 1 server error, 2 bad command, 3 server unreachable. Only `https://` server URLs (or `localhost`).

### C2 MCP server

- **Data:** none. Reads the same `~/.tiny/config.json`.
- **Behavior:** each tool call checks its arguments, makes one Control API call (I5), and returns JSON or a plain error.
- **Interface:** `deploy_app(folder, name)`, `list_apps()`, `invite_person(app, email)`, `revoke_person(app, email)`, `set_env(app, name, value)`, `delete_app(app)`. Errors: `invalid_argument`, `folder_not_found`, `not_logged_in`, `server_unreachable`, plus Control API codes.

### C3 Dashboard

- **Data:** none on the server. The browser holds the owner's session cookie.
- **Behavior:** three screens: login (email and code, same check as viewers), apps list (name, link, status, invite count), app detail (invited emails, invite form, revoke button, delete button with a confirm step).
- **Interface (I6):** `GET /v1/apps`, `POST` and `DELETE /v1/apps/{app}/invites...`, `DELETE /v1/apps/{app}`. A 401 sends the owner to login; other errors show on the page.

### C6 Builder

- **Data:** build logs as files in `/var/tiny/builds/`, kept 14 days. Images are tagged `tiny/<app>:<deploy_id>`.
- **Behavior, Algorithm C (build an app image):**
  1. Reject the archive if a path is absolute or has `..`, it holds a symlink, or it expands past 200 MB or 10,000 files (`unsafe_archive`).
  2. Extract. No `start` script in `package.json`: `missing_start_script`.
  3. Write a Dockerfile from our fixed template (`node:22-slim`, install, run as `node`, `npm start`). Owner Dockerfiles are ignored.
  4. `docker build` (I8); stop at 120 seconds with `build_failed`. Tag the image and return its ID.

  Builds run one at a time.
- **Interface (I7, revised):** `POST /builds` with `archive`, `app`, `deploy_id`. Returns `200 {image_id, log}`, or `400` with `missing_start_script`, `unsafe_archive`, `build_failed`; `503 builder_busy`; `502 builder_unavailable`.

### C7 Sleeper

- **Data:** state is `apps.status` in Postgres. The last-used time is kept in the Sleeper's memory only, to avoid a database write on every page view. After a restart it rebuilds state from Docker and Postgres and gives every app a fresh 10-minute timer.
- **Behavior, Algorithm D (ensure an app is ready):**
  1. Take this app's lock. If `running`, refresh last-used and return ready.
  2. If `stopped` or `failed` (and no start was tried in the last 30 s), set `starting` and run `docker start` (I15).
  3. Ask the app `GET /` every 100 ms. Any HTTP response means ready: set `running`.
  4. No response after 2 s: set `failed`, return not ready. Requests that arrive meanwhile wait on the same start.

  Every 60 seconds, apps idle more than 10 minutes are stopped (re-checked under the lock). If free memory drops below 10 percent, the least recently used app is stopped first.
- **Interface (I14, revised):** `POST /apps/{app}/ensure` returns `{ready, address}` or `{ready: false, reason}`, or `404 unknown_app`.

### C8 App containers

- **App rules:** Node.js 22 app; `package.json` has a `start` script; listens on `PORT` (3000); saves data only under `DATA_DIR` (`/data`); gets secrets as environment variables; reads the viewer's email from `X-Tiny-Email` and runs no login of its own.
- **Data:** the app's folder `/var/tiny/data/<app_id>`, mounted as `/data`. It survives redeploys and is deleted with the app.
- **Behavior:** each container gets 256 MB memory, 0.5 CPU, a non-root user, a read-only root file system, and its own Docker network `tc-<app_id>` with no published ports. Postgres listens on localhost only.
- **Interface (I13):** HTTP on port 3000 with the `X-Tiny-Email` header.

### Glue: owner login, email, configuration, logging

- **Owner login (Control API):** the owner must be on `OWNER_EMAILS`. `POST /v1/login/start {email}` sends a code (same as Algorithm B) and always replies "check your email". `POST /v1/login/verify {email, code}` returns a deploy token (shown once, stored hashed, valid 90 days, at most 5 active per owner). Errors: `400 bad_email`, `400 bad_code`, `401 code_not_valid`.
- **New Control API endpoints:** `PUT /v1/apps/{app}/env/{name}` with `{value}` (up to 4 KB; value encrypted with AES-256-GCM using `SECRET_KEY`; takes effect at next start; errors `400 bad_name`, `401 bad_token`, `404 app_not_found`), and `DELETE /v1/apps/{app}` (stops the container, removes image, network, data folder, secrets and invites; errors `401`, `404`, `409 deploy_in_progress`).
- **Email:** `send(to, code, appName)` calls Resend (I11). Codes sent today are counted from `login_codes`; no codes are sent at 100. A failed send is retried once.
- **Nightly cleanup (Control API):** deletes expired sessions, codes and tokens, and viewer emails 30 days after their last invite was removed (Ethics Statement).
- **Configuration:** one file `/etc/tiny/tiny.env` (mode 600, not in the repository): `DATABASE_URL`, `RESEND_API_KEY`, `BASE_DOMAIN`, `OWNER_EMAILS`, `SECRET_KEY`, `IDLE_MINUTES` (10), `MAX_ARCHIVE_MB` (50), `BUILD_TIMEOUT_S` (120), `DAILY_EMAIL_CAP` (100). Checked at startup; a service exits and names any bad setting or unreachable Postgres or Docker.
- **Logging:** JSON lines in `/var/tiny/logs/`, rotated daily, deleted after 14 days. Authorization headers, cookies, codes, tokens and secrets are removed before writing. A failed log write never blocks a request.

**D0 interfaces revised:** I4 and I5 are one Control API contract (D1 part 5 plus the endpoints above). I7 now uploads the archive instead of passing a local path. I14 is `ensure`, which also refreshes last-used.

## 3. Edge cases and error handling

| ID | Component | Category | Edge case | Design decision (behavior, handler, recoverable) |
| --- | --- | --- | --- | --- |
| EC-01 | C1 CLI | Boundary | Archive over 50 MB | Surface error before upload. `cli.checkArchive`. Recoverable. |
| EC-02 | C1 CLI | Timing | Ctrl-C during upload | Abort; the API drops an upload idle for 30 s and cleans up. `cli.onSignal`. Recoverable. |
| EC-03 | C1 CLI | Bad input | Bad app name or email | Check before sending, exit 2. `cli.validateArgs`. Recoverable. |
| EC-04 | C1 CLI | External | Server down, or token expired | Retry twice, 1 s apart, then exit 3. On 401 print "run tiny login". `cli.http`. Recoverable. |
| EC-05 | C2 MCP | Boundary | Empty or over-30-character name | Tool error `invalid_argument`. `mcp.validate`. Recoverable. |
| EC-06 | C2 MCP | Timing | Same app deployed twice at once | Second call gets `deploy_in_progress`. `deploy.lock`. Recoverable. |
| EC-07 | C2 MCP | Bad input | Folder does not exist | `folder_not_found`, nothing sent. `mcp.validate`. Recoverable. |
| EC-08 | C2 MCP | External | Control API down | Retry twice, then `server_unreachable` saying to stop and tell the owner. `mcp.http`. Recoverable. |
| EC-09 | C3 Dashboard | Boundary | No apps, or no invites | Degrade: show an empty-state message. `AppsList`. Recoverable. |
| EC-10 | C3 Dashboard | Timing | Revoking someone already revoked | Treat `invite_not_found` as success, refresh. `InviteRow`. Recoverable. |
| EC-11 | C3 Dashboard | Bad input | Invalid email in invite form | Block submit, show message. `InviteForm`. Recoverable. |
| EC-12 | C3 Dashboard | External | Control API returns 401 or 5xx | 401: go to login. 5xx: show "try again" and the last list with its time. `api.client`. Recoverable. |
| EC-13 | C4 Router | Boundary | Capital letters in email; unknown host | Lowercase the email; unknown host is "access denied". `router.checkAccess`. Recoverable. |
| EC-14 | C4 Router | Timing | Revoke while the viewer's page is open | Postgres NOTIFY closes their connections within 1 s (D1). `router.onRevoke`. Recoverable. |
| EC-15 | C4 Router | Bad input | Fake `X-Tiny-Email` header or bad cookie | Header removed; bad cookie goes to login. `router.checkAccess`. Recoverable. |
| EC-16 | C4 Router | External | Postgres down, or Sleeper slow | Fail closed ("try again later"); reconnect with backoff. Sleeper over 2 s: "app unavailable". `router.db`. Recoverable. |
| EC-17 | C5 Control API | Boundary | Name of 2 or 31 characters; archive 1 byte too big | `400 bad_name` or `archive_too_large` before building. Schema check. Recoverable. |
| EC-18 | C5 Control API | Timing | Two deploys of one app at once | One transaction sets `deploying` only if not already; loser gets 409. `deploy.lock`. Recoverable. |
| EC-19 | C5 Control API | Bad input | Missing, expired or revoked token; bad body | `401 bad_token`; `400` naming the field. `auth.checkToken`. Recoverable. |
| EC-20 | C5 Control API | External | Builder or Sleeper unreachable | Stop, clean up (Figure 1), return 502. No automatic retry. `deploy.pipeline`. Recoverable. |
| EC-21 | C6 Builder | Boundary | Empty archive, or over 200 MB or 10,000 files | `400 unsafe_archive` before extracting. `build.validate`. Recoverable. |
| EC-22 | C6 Builder | Timing | Build over 120 s, or a second build arrives | Kill the build, `build_failed`. Second build waits 30 s, then `builder_busy`. `build.run`. Recoverable. |
| EC-23 | C6 Builder | Bad input | `..` path, symlink, or no start script | `unsafe_archive` or `missing_start_script`; nothing built. `build.validate`. Recoverable. |
| EC-24 | C6 Builder | External | Docker down, or npm registry down | Docker: 502, no retry. Registry: retry once, then `build_failed` with log tail. `build.run`. Recoverable. |
| EC-25 | C7 Sleeper | Boundary | Memory low with many apps awake | Degrade: stop the least recently used app. `sleeper.reap`. Recoverable. |
| EC-26 | C7 Sleeper | Timing | Two requests while stopped; request during idle stop | One start, both wait; idle stop re-checks under the lock. `sleeper.ensure`. Recoverable. |
| EC-27 | C7 Sleeper | Bad input | Unknown, deleted or still-deploying app | `404 unknown_app` or `ready: false`. `sleeper.ensure`. Recoverable. |
| EC-28 | C7 Sleeper | External | Docker start fails or no response in 2 s | Set `failed`; retry at most once per 30 s; on restart, rebuild state. `sleeper.reconcile`. Recoverable. |
| EC-29 | C8 App containers | Boundary | App over 256 MB; data folder grows large | Memory: Docker stops it, next request restarts it. Disk: each app is limited to 1 GB; size is checked daily and an app over the limit is stopped and shows "storage limit" until the owner clears data (peer review PR-1). `sleeper.disk`. Recoverable. |
| EC-30 | C8 App containers | Timing | App takes over 2 s to wake | "App is starting" for 2 s, then "app unavailable". First start after deploy may take 30 s. `router.ensure`. Recoverable. |
| EC-31 | C8 App containers | Bad input | App ignores `PORT`, crashes, or sends a bad response | `start_failed` with last 20 log lines; bad response becomes 502. `deploy.pipeline`. Recoverable. |
| EC-32 | C8 App containers | External | App's outside API down; app tries to reach another app or Postgres | Own problem for the outside API. Other attempts are refused by the per-app network (AC-05.1). Docker network. Not applicable. |
| EC-33 | DB1 Postgres | Boundary | 254-character email; same email invited twice | Type limits; key (`app_id`, `email`) gives 409. Schema. Recoverable. |
| EC-34 | DB1 Postgres | Timing | Invite and revoke for one person at once | Single transactions; NOTIFY after commit; Router also checks the table. `invite.revoke`. Recoverable. |
| EC-35 | DB1 Postgres | Bad input | Invite for a just-deleted app | Foreign key blocks it, `404`; deleting an app cascades. Schema. Recoverable. |
| EC-36 | DB1 Postgres | External | Disk full or too many connections | API returns `503 db_unavailable`, nothing half-saved; Router fails closed. Nightly backup kept 7 days. `db.pool`. Recoverable. |
| EC-37 | Login and email | Boundary | 100 codes sent today; token past 90 days | At 100 send nothing, show "try again tomorrow"; expired token gets `401`. `mail.capCheck`. Recoverable. |
| EC-38 | Login and email | Timing | Code requested twice within 60 s | No second email; code valid 10 min. `mail.throttle`. Recoverable. |
| EC-39 | Login and email | Bad input | Wrong code 5 times; email not on owner list | Code cancelled; no email sent and the same reply shown. `auth.verify`. Recoverable. |
| EC-40 | Login and email | External | Resend down or bounces | Retry once, then "could not send code, try again"; page looks the same for any email. `mail.send`. Recoverable. |
| EC-41 | Config and logging | Boundary | Bad setting value; logs grow forever | Service refuses to start and names the setting; daily rotation, delete after 14 days. `config.load`, `log.rotate`. Recoverable. |
| EC-42 | Config and logging | Timing | Burst of requests fills the log buffer | Drop log lines, never block a request. `log.write`. Recoverable. |
| EC-43 | Config and logging | Bad input | Missing setting; a secret ends up in a log line | Exit naming the setting; logger removes secrets before writing. `config.load`, `log.redact`. Recoverable. |
| EC-44 | Config and logging | External | Postgres or Docker down at start; log disk full | Exit rather than start half-working; if the log disk is full, stop logging and keep apps running. `config.preflight`. Recoverable. |

## 4. Requirements traceability table

Must is needed for the Expo demo; Should can be cut.

| ID | Requirement | Priority | Design element | How |
| --- | --- | --- | --- | --- |
| FR-01 | One command deploys an app and returns a private link | Must | `POST /v1/apps`; Figure 1; Algorithm C; AC-01.1; EC-17, 21 to 24 | Pipeline checks, builds, starts, returns the link. |
| FR-02 | A deploy with no start script fails clearly and leaves nothing running | Must | Algorithm C step 2; Figure 1 cleanup; AC-01.2; EC-23 | Validation stops before building; a new app's row is removed. |
| FR-03 | Redeploying keeps saved data | Must | Per-app `/data` folder; AC-01.3; EC-18 | Data is tied to the app ID, not the image. |
| FR-04 | An agent can deploy and invite through tools | Must | MCP tools; I2, I5; UC-01; EC-05 to 08 | Same endpoints as the CLI. |
| FR-05 | An owner invites a person by email | Must | `POST /v1/apps/{app}/invites`; `invites`; EC-33, 35 | One row per (app, email). |
| FR-06 | A viewer logs in with an emailed 6-digit code | Must | Algorithm B; `login_codes`, `sessions`; I11; AC-02.1; EC-37 to 40 | Code check, then a 30-day session. |
| FR-07 | Wrong or expired codes are refused | Must | Algorithm B steps 4, 5; AC-02.2, 02.3; EC-39 | 5 tries; 10-minute expiry. |
| FR-08 | An uninvited email gets no email and the same page | Must | Algorithm B step 1; AC-02.4; EC-39, 40 | Reply never depends on the invite. |
| FR-09 | A logged-in viewer not invited gets "access denied" | Must | Algorithm A step 4; AC-02.5; EC-13 | Checks `invites` on every request. |
| FR-10 | The app is told who is viewing; the header cannot be faked | Must | Algorithm A steps 1, 6; EC-15 | Router strips and sets `X-Tiny-Email`. |
| FR-11 | Removing a person cuts them off within 1 second | Must | `DELETE .../invites/{email}`; NOTIFY; AC-04.1; EC-14, 34 | Invite row deleted; open connections closed. |
| FR-12 | An owner sees apps and manages invites in a browser | Should | Dashboard; `GET /v1/apps`; EC-09 to 12 | Small front end over the same endpoints. |
| FR-13 | Idle apps sleep and wake on the next request | Must | Algorithm D; I14; Figure 2; EC-25 to 28, 30 | Sleeper stops and starts containers. |
| FR-14 | One app cannot reach another app's files or network | Must | Per-app network and folder; AC-05.1; EC-32 | Docker keeps them apart. |
| FR-15 | An owner logs in and gets a deploy token | Must | `POST /v1/login/start`, `/verify`; `deploy_tokens`; EC-37 to 40 | Emailed-code check ending in a hashed token. |
| FR-16 | An owner sets secret values for an app | Must | `PUT /v1/apps/{app}/env/{name}`; `app_secrets`; EC-19 | Encrypted, passed as environment variables (US-01). |
| FR-17 | An owner deletes an app and its data | Should | `DELETE /v1/apps/{app}`; cascades; EC-35 | Removes container, image, network, folder, rows. |
| NFR-01 | Link in under 90 s, code email in 10 s, app visible in 60 s | Must | Figure 1; Algorithm C; I11; EC-22, 40 | **Gap, explained:** the 120 s build limit is a failure cut-off, not the goal. Build time depends on dependencies, and email time on Resend. Measured in task T5. |
| NFR-02 | Wake in under 2 s; revoke in under 1 s | Must | Algorithm D; Figure 2; NOTIFY; EC-14, 28 | **Gap, explained:** wake depends on the app's own start time because stopped apps cold start. Measured in T5. |
| NFR-03 | About 20 apps on one $20 to $30 server | Should | Container limits; idle stop; EC-25, 29 | **Gap, explained:** plausible, not measured. T5 and T6. |
| NFR-04 | No plain-text passwords, codes, tokens; HTTPS only; fail closed | Must | Hash columns; Caddy (D1); `log.redact`; EC-16, 43 | Only hashes stored; Router refuses when Postgres is down. |
| NFR-05 | Stay within 100 codes a day; keep data only as long as the Ethics Statement says | Must | `mail.capCheck`; nightly cleanup; `log.rotate`; EC-37, 41 | Hard stop at 100; cleanup and log rotation enforce the limits. |

**Reverse check:** C1: FR-01, 03, 05, 11, 15, 16, 17. C2: FR-04. C3: FR-12 only, so it is the weakest-backed part and the first to cut (R8). C4: FR-06 to 11. C5: FR-01, 05, 15, 16, 17. C6: FR-01, 02. C7: FR-13. C8: FR-03, 14. DB1: FR-05 to 07, NFR-04. Email: FR-06, NFR-05. Logging: NFR-04, 05. Configuration has no requirement of its own; it holds the values behind NFR-05. Every requirement has a design element.

## 5. Design rationale

R9 was changed by the peer review (see `Peer_Review_Notes.md`). D0 decisions D1 to D6 are not repeated.

**R1.** We chose Postgres NOTIFY to close a viewer's connections over polling the invite table, because polling makes revoke late. We accepted that the Router keeps a listening connection open, because that is what makes the 1-second revoke possible.

**R2.** We chose one Docker network per app over one shared network with firewall rules, because one wrong rule would expose every app. We accepted about 20 networks, because isolation then holds by default.

**R3.** We chose a fixed Node.js Dockerfile template over owner-supplied Dockerfiles, because an owner's Dockerfile can run any command during the build and makes build time unpredictable. We accepted that only Node.js apps work at launch, because more stacks would not fit in one semester.

**R4.** We chose an emailed code for owner login over passwords or a browser sign-in, because it reuses Algorithm B and keeps D0 decision D1 (no stored passwords). We accepted that each owner login uses one of the 100 daily emails, because owners log in rarely and tokens last 90 days.

**R5.** We chose one build at a time over parallel builds, because the server is small and two installs at once can starve running apps. We accepted that a second deploy may wait up to 30 seconds, because there are only two owners.

**R6.** We chose `docker stop` over `docker pause` for sleeping apps, because a paused container keeps its memory, which defeats D0 decision D5. We accepted that a wake is a cold start counted in the 2-second goal, because the memory saving is the point of sleeping.

**R7.** We chose encrypted secrets in Postgres over plain files per app, because they are deleted with the app by a cascade. We accepted that losing `SECRET_KEY` means owners set their secrets again, because the key stays out of the database and the repository.

**R8.** We chose a three-screen Dashboard over a full management site, because only FR-12 (a Should) asks for it and the CLI and MCP server already cover every owner action. We accepted that it is plain, because it is the first thing we cut if the schedule slips.

**R9.** We chose a hard 1 GB storage limit per app over warning only, because one app filling the disk would stop every other app. This change came from peer review (PR-1, HepatoFusion). We accepted that an app over the limit is stopped until its owner clears data, because that is safer than a full server.
