# Requirements Document

CS 5001 Senior Design I, Assignment 9

Project: Tiny Cloud

Team members: Pratham Prabhu, Phani Bharadwaj Jarugumilli

Advisor: Pratyush Srivastava

## 1. Version and change log

| **Version** | **Date**     | **Change**                                                                                                                                                                              | **Author**                                  |
|-------------|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------|
| 1.0         | Dec 8, 2026  | First version from User_Stories.md and D0 to D2. REQ and NFR numbers match D2's FR and NFR numbers. Added NFR-06 and NFR-07. Narrowed REQ-04 to the four tools in our Week 8 task list. | Pratham Prabhu, Phani Bharadwaj Jarugumilli |
| 1.0         | Dec 8, 2026  | Changed priorities from D2 so Must is the demo path only. To Should: REQ-02, 03, 04, 08, 13, 16 and NFR-05. To Could: REQ-12, 17 and NFR-03.                                            | Pratham Prabhu, Phani Bharadwaj Jarugumilli |
| 1.1         | Dec 11, 2026 | Open question OQ-02 updated after the Dec 8 advisor review: try a spare local device as the V1 server first.                                                                            | Pratham Prabhu, Phani Bharadwaj Jarugumilli |

## 2. Purpose and scope

Tiny Cloud lets a person who built an app with a coding agent put it online at a private link in under 90 seconds, so that only the people they invite can open it, without anyone writing login code or making an account.

In scope for this release, built in CS 5002: deploying Node.js apps from a CLI or a coding agent, inviting and removing viewers, emailed-code login, sleeping idle apps, per-app isolation, owner secrets and a small dashboard, all on one server. Section 7 lists what is out of scope.

## 3. Stakeholders and user goals

| **Stakeholder**                                                 | **Type**  | **User goal**                                                                                                       | **Story**    |
|-----------------------------------------------------------------|-----------|---------------------------------------------------------------------------------------------------------------------|--------------|
| App owner, such as a club officer or a student who built an app | Primary   | Get the app to the right people without setting up hosting, login or a database, and cut people off when they leave | US-01, US-04 |
| Viewer, an invited person with no account anywhere              | Primary   | Open the app within a minute without making a password                                                              | US-03        |
| The owner's coding agent, such as Claude Code, Cursor or Codex  | Secondary | Call tools to deploy and share, and get errors it can act on                                                        | US-02        |
| Owner of another app on the same server                         | Hidden    | Keep their app's saved data from being read or broken by another app                                                | US-05        |
| A person whose email someone else types into the login page     | Hidden    | Not receive codes they never asked for                                                                              | AC-02.4      |

## 4. Glossary

| **Term**        | **Meaning**                                                                                                 |
|-----------------|-------------------------------------------------------------------------------------------------------------|
| Owner           | A person on the owner list who deploys apps and decides who may open them.                                  |
| Viewer          | A person an owner invited by email. A viewer has no account and logs in with a code.                        |
| Coding agent    | A tool such as Claude Code, Cursor or Codex that writes code and acts for the owner through our MCP server. |
| App             | One owner's Node.js program, running in its own container at its own link.                                  |
| Invite          | A record that one email may open one app.                                                                   |
| Login code      | A 6-digit code emailed to a person, valid for 10 minutes and for 5 tries.                                   |
| Session         | A 30-day login kept in a cookie after a correct code.                                                       |
| Deploy token    | The 90-day key the CLI and MCP server send to the Control API for an owner.                                 |
| Secret          | A value an owner sets for an app, stored encrypted and given to the app as an environment variable.         |
| Router          | The part that checks every viewer request and passes allowed ones to the app.                               |
| Control API     | The part that takes owner requests and records apps, invites and secrets.                                   |
| Builder         | The part that turns an uploaded app folder into a container image.                                          |
| Sleeper         | The part that stops idle apps and starts them on the next request.                                          |
| Sleep and wake  | Stopping an app after 10 idle minutes, and starting it again on its next request.                           |
| Revoke          | Removing an invite so the person loses access.                                                              |
| Identity header | X-Tiny-Email, set by the Router to tell the app who is viewing.                                             |
| App rules       | What an app must do to run: Node.js 22, a start script, listen on PORT, save data only in /data.            |
| MCP             | Model Context Protocol, the way a coding agent calls our tools.                                             |
| Owner list      | The OWNER_EMAILS setting that names who may log in as an owner.                                             |
| Dashboard       | The small web page where an owner sees apps and manages invites.                                            |
| Postgres        | The database that holds platform data: owners, apps, invites, sessions, codes, tokens and secrets.          |
| Docker          | The container engine that builds and runs each app.                                                         |
| Resend          | The email service that delivers login codes.                                                                |
| Expo            | The spring demo where we show the finished system.                                                          |
| Pilot           | Our test before the Expo in which three students outside our team act as owners and five act as viewers.    |

## 5. Functional requirements

| **ID** | **Requirement**                                                                                                                                           | **Priority** | **Source story** | **Verification** |
|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|--------------|------------------|------------------|
| REQ-01 | The system shall deploy an app folder sent by one CLI command or tool call and return a private link of the form https://app-owner.domain, as in AC-01.1. | Must         | US-01            | Test             |
| REQ-02 | The system shall stop a deploy whose package.json has no start script with the error missing_start_script and leave no app running under that name.       | Should       | US-01            | Test             |
| REQ-03 | The system shall keep all data an app saved in /data when the owner redeploys it and when it sleeps.                                                      | Should       | US-01            | Test             |
| REQ-04 | The system shall let a coding agent deploy, list, invite and revoke through MCP tools that call the same Control API as the CLI.                          | Should       | US-02            | Test             |
| REQ-05 | The system shall let an owner invite a person by email, store the email in lowercase, and refuse a second invite of the same email with 409.              | Must         | US-01            | Test             |
| REQ-06 | The system shall log an invited viewer in when they enter the 6-digit code emailed to them and keep them logged in for 30 days.                           | Must         | US-03            | Test             |
| REQ-07 | The system shall refuse a code that is wrong, more than 10 minutes old, already used, or entered after 5 wrong tries.                                     | Must         | US-03            | Test             |
| REQ-08 | The system shall show the same check your email page for every email and send no code to an email that is not invited.                                    | Should       | US-03            | Test             |
| REQ-09 | The system shall answer a logged-in viewer who is not invited to an app with 403 access denied and pass no request to that app.                           | Must         | US-03            | Test             |
| REQ-10 | The system shall send the viewer's lowercase email to the app in the X-Tiny-Email header on every request and remove any copy sent by the client.         | Must         | US-03            | Test             |
| REQ-11 | The system shall cut off a removed viewer within 1 s by closing their open connections, so their next request gets access denied.                         | Must         | US-04            | Test             |
| REQ-12 | The system shall give an owner a browser dashboard with login, an apps list and an app page for inviting and revoking people.                             | Could        | US-01, D2 R8     | Demonstration    |
| REQ-13 | The system shall stop an app after 10 minutes with no requests and start it again on the next request.                                                    | Should       | US-03, CON-02    | Test             |
| REQ-14 | The system shall stop an app from reading another app's files and from connecting to another app or to Postgres.                                          | Must         | US-05            | Test             |
| REQ-15 | The system shall let an owner on the owner list log in with an emailed code and receive a deploy token valid for 90 days.                                 | Must         | US-01            | Test             |
| REQ-16 | The system shall let an owner set secret values of up to 4 KB for an app, store them encrypted, and pass them to the app as environment variables.        | Should       | US-01            | Test             |
| REQ-17 | The system shall let an owner delete an app and remove its container, image, network, data folder, secrets and invites.                                   | Could        | US-01            | Test             |

## 6. Non-functional requirements

| **ID** | **Requirement**                                                                                                                                                                 | **Priority** | **Source story** | **Verification** |
|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------|------------------|------------------|
| NFR-01 | Performance: the system shall return a deploy link in under 90 s, deliver a code email in under 10 s, and show the app within 60 s of a viewer opening the link.                | Must         | US-01, US-03     | Test             |
| NFR-02 | Performance: the system shall wake a sleeping app in under 2 s and cut off a revoked viewer in under 1 s.                                                                       | Must         | US-03, US-04     | Test             |
| NFR-03 | Capacity: the system shall run about 20 apps on one server that costs $20 to $30 a month.                                                                                     | Could        | US-01            | Test             |
| NFR-04 | Security: the system shall store no plain-text passwords, codes, tokens or secrets, serve HTTPS only, and refuse requests when Postgres is down.                                | Must         | US-03, US-05     | Test, Inspection |
| NFR-05 | Privacy: the system shall send at most 100 codes a day and delete data on the schedule in the Ethics Statement.                                                                 | Should       | US-03            | Test             |
| NFR-06 | Usability: the system shall let a first-time owner deploy and share an app within 10 minutes using only the README, for 3 of 3 pilot owners.                                    | Should       | US-01, US-02     | Demonstration    |
| NFR-07 | Reliability: after a server restart the system shall rebuild every app's state from Docker and Postgres and serve requests again within 2 minutes, with no saved app data lost. | Should       | US-01            | Test             |

## 7. MoSCoW summary

Must, 12 of 24: REQ-01, REQ-05, REQ-06, REQ-07, REQ-09, REQ-10, REQ-11, REQ-14, REQ-15, NFR-01, NFR-02, NFR-04. This is the Expo demo path: deploy, invite, log in, access control, revoke, isolation and the timing and security targets.

Should, 9 of 24: REQ-02, REQ-03, REQ-04, REQ-08, REQ-13, REQ-16, NFR-05, NFR-06, NFR-07.

Could, 3 of 24: REQ-12, REQ-17, NFR-03.

Won't this release:

- Apps that are not Node.js 22, and owner Dockerfiles. D2 R3 uses one fixed Dockerfile template.

- More than one server, or managed hosting, ruled out by D0 part 6 and D1 section 6.

- Passwords or Google and GitHub sign-in, ruled out by D0 decision D1.

- Scanning owner code for leaks or harmful behavior, out of scope in our Week 3 essay.

## 8. Inherited constraints

From our Week 3 constraints essay.

| **ID** | **Constraint**                                                                                               |
|--------|--------------------------------------------------------------------------------------------------------------|
| CON-01 | Security: apps run untrusted code and Docker is not a strong wall.                                           |
| CON-02 | Economic: one rented server, $20 to $30 a month including the domain, paid by us.                          |
| CON-03 | Economic: Resend's free tier allows 100 emails a day and 3,000 a month and needs a verified domain.          |
| CON-04 | Ethical: we keep only a viewer's email, session and invites, and scanning owner code is out of scope for V1. |

## 9. Assumptions and open questions

Assumptions:

- Owners deploy Node.js 22 apps that follow the app rules.

- Every viewer can receive email at the address they were invited with.

- Resend's free tier and its limits stay the same through spring 2027.

- Use stays small: about 20 apps, a few owners and a handful of viewers per app.

| **ID** | **Open question**                                                                                                   | **Owner** | **Answer by** |
|--------|---------------------------------------------------------------------------------------------------------------------|-----------|---------------|
| OQ-01  | Is a 30-day session the right length? Our Week 3 essay left this for our advisor.                                   | Pratham   | Jan 15, 2027  |
| OQ-02  | Which server do we use for V1? First try a spare local device, then a rented server inside the $20 to $30 budget. | Phani     | Jan 8, 2027   |
| OQ-03  | Which eight students outside our team join the pilot, three as owners and five as viewers?                          | Pratham   | Mar 26, 2027  |
