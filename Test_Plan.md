# Test and Validation Plan

CS 5001 Senior Design I, Assignment 10

Project: Tiny Cloud

Team members: Pratham Prabhu, Phani Bharadwaj Jarugumilli

Advisor: Pratyush Srivastava

Test lead: Pratham Prabhu. Each component owner from D0 wrote the cases for their own component.

Requirement IDs are the REQ and NFR IDs in Requirements_Document.md version 1.1, our Week 9 document. Test case IDs follow TC-xxn, where xx is the REQ number and n is the case, and TC-Nxn for NFR-0x. These are the IDs in the Test Case column of the Week 9 traceability matrix.

## 1. What is being tested

In scope this cycle, CS 5002 in spring 2027. Each requirement's priority is in its part 4 group heading.

| **Component**                  | **Requirements in scope**                              |
|--------------------------------|--------------------------------------------------------|
| C1 tiny CLI and C5 Control API | REQ-01, REQ-03, REQ-05, REQ-11, REQ-15, REQ-16, REQ-17 |
| C2 MCP server                  | REQ-04                                                 |
| C3 Dashboard                   | REQ-12                                                 |
| C4 Router and login email      | REQ-06 to REQ-11, NFR-05                               |
| C6 Builder                     | REQ-01, REQ-02                                         |
| C7 Sleeper                     | REQ-13, NFR-07                                         |
| C8 App containers              | REQ-03, REQ-14, NFR-07                                 |
| DB1 Postgres and logging       | REQ-05 to REQ-07, NFR-04, NFR-05                       |
| Whole system                   | NFR-01, NFR-02, NFR-03, NFR-06                         |

Out of scope:

- Won't this release: apps that are not Node.js 22 and owner Dockerfiles, which D2 R3 and Algorithm C rule out; more than one server, which D0 rules out; and passwords or sign-in providers, which D0 decision D1 rules out; and scanning owner code, which our Week 3 essay rules out. There is nothing to test for these.

- Could items REQ-12, REQ-17 and NFR-03 are tested last, and the Dashboard is the first thing cut if the schedule slips, as in D2 R8.

- Known limitation: a hostile app breaking out of its container. Docker is not a strong wall, as the Ethics Statement says, so we test isolation against mistakes only.

- Third-party parts we do not retest: Docker Engine, Postgres, Caddy, Resend and Node.js. We test only our use of them, for example that a failed Resend send is retried once.

## 2. Verification and validation strategy

Verification checks the product against the spec. The team verifies every REQ and NFR with the cases in part 4, run first on development and then on staging. Unit and integration tests run in CI on every push.

Validation checks that it is the right product. Our advisor and pilot users validate the five user stories on staging before M5. Pilot users are students outside our team: three act as pilot owners and five as pilot viewers. For US-01 and US-02, each pilot owner deploys and shares an app using only the README. For US-03, each pilot viewer logs in and uses it. For US-04, the pilot owners revoke a viewer. For US-05, our advisor reviews the isolation results.

| **Layer**   | **Approximate count** | **Coverage focus**                                                                                                                              |
|-------------|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Unit        | 80                    | Name and email checks, Algorithm A and B steps, archive checks, log redaction, config checks                                                    |
| Integration | 31                    | Control API with DB1, Router with DB1 and Sleeper, Builder with Docker. Part 4 cases that first run on dev                                      |
| System      | 28                    | Part 4 cases that first run on staging, including all NFR timing cases. Each part 4 case is counted once, and all 59 are rerun on staging at M4 |
| Acceptance  | 8                     | Pilot sessions with 3 pilot owners and 5 pilot viewers, plus advisor review                                                                     |

## 3. Measurable success criteria

| **Metric**                      | **Target threshold**                                                                                               | **How it is measured**                               | **Req ID**             |
|---------------------------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|------------------------|
| Deploy time                     | Under 90 s, 10 of 10 runs                                                                                          | Script timestamps from command start to link, TC-N11 | NFR-01, REQ-01         |
| Code email time                 | Under 10 s, 10 of 10                                                                                               | Send time to inbox time, TC-N12                      | NFR-01, REQ-06         |
| Time to app visible             | Under 60 s, 5 of 5                                                                                                 | Link opened to page shown, TC-N12                    | NFR-01                 |
| Wake time                       | Under 2 s, 20 of 20                                                                                                | Request to first byte, TC-N21                        | NFR-02, REQ-13         |
| Revoke time                     | Under 1 s, 20 of 20                                                                                                | Revoke reply to stream close, TC-N22                 | NFR-02, REQ-11         |
| Load                            | 0 responses with 5xx, memory under 90 percent                                                                      | autocannon, 50 connections, 5 minutes, TC-N31        | NFR-03                 |
| Access errors                   | 0 requests reach an app without a valid invite                                                                     | App logs during TC-091 to TC-093, TC-103, TC-N43     | REQ-09, REQ-10, NFR-04 |
| Isolation                       | 0 successful cross-app reads or connections                                                                        | TC-141 to TC-143                                     | REQ-14                 |
| Data kept on redeploy and sleep | 100 percent of saved votes                                                                                         | Vote count before and after, TC-031, TC-032          | REQ-03                 |
| Plain-text secrets              | 0 matches                                                                                                          | Table reads and log grep, TC-N41, TC-162             | NFR-04, REQ-16         |
| Email cap                       | 0 codes sent past 100 a day                                                                                        | TC-N51                                               | NFR-05                 |
| Owner usability                 | 3 of 3 pilot owners deploy and share an app, and fix a failed deploy, each within 10 minutes using only the README | Timed pilot sessions, TC-N61, TC-N62                 | NFR-06                 |
| Restart recovery                | Both apps serving within 2 minutes, 0 saved votes lost                                                             | Reboot test, TC-N71                                  | NFR-07                 |

## 4. Test cases

Status is Not Run for every case, because the system is built in spring 2027 and this plan is written before implementation. Each group has at least one edge or failure case, taken from the D2 edge case table. Test identities are defined in part 5.


### REQ-01: One command deploys an app and returns a private link. Must, owner Phani.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-011 | Deploy the poll sample with the CLI. REQ-01, AC-01.1. | 1. Log in as Owner with tiny login.<br>2. Run tiny deploy samples/poll --name poll and start a timer.<br>3. Stop the timer when the link prints.<br>4. Run tiny list. | Exit code 0. A link for poll on the staging domain, in the AC-01.1 form, prints within 90 s. tiny list shows poll as running. | Not Run |
| TC-012 | Name length boundary. REQ-01, EC-03, EC-17. | 1. Send samples/poll to POST /v1/apps with curl as ab, abc, a 30 character name and a 31 character name.<br>2. Run docker images after each.<br>3. Run tiny deploy samples/poll --name ab. | ab and the 31 character name get 400 bad_name and no image is built. abc and the 30 character name deploy and run. The CLI exits 2 before upload. | Not Run |
| TC-013 | Archive size boundary. REQ-01, EC-01, EC-17. | 1. Run tiny deploy samples/huge --name huge. The folder holds 51 MB of random bytes, which do not compress.<br>2. Send a 50 MB plus 1 byte archive to POST /v1/apps with curl and a valid token. | The CLI stops before upload with exit 2. The API returns 400 archive_too_large. No image is built. | Not Run |

### REQ-02: A broken deploy fails clearly and leaves nothing running. Should, owner Phani.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-021 | Deploy with no start script. REQ-02, AC-01.2. | 1. Run tiny deploy samples/nostart --name nostart.<br>2. Run tiny list and docker ps. | Exit code 1 with missing_start_script. No app named nostart in tiny list and no container running. | Not Run |
| TC-022 | Unsafe archive. REQ-02, EC-21, EC-23. | 1. Send samples/unsafe-dotdot.tar.gz, which holds a ../ path, to POST /v1/apps.<br>2. Send samples/unsafe-link.tar.gz, which holds a symlink.<br>3. Send an empty archive, then one that expands to 10,001 files. | Each returns 400 unsafe_archive. Nothing is extracted to disk and no image is built. | Not Run |

### REQ-03: Redeploying keeps saved data. Should, owner Phani.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-031 | Redeploy keeps votes. REQ-03, AC-01.3. | 1. Deploy poll and cast 3 votes as Viewer A.<br>2. Change the poll page title and run tiny deploy again.<br>3. Open poll as Viewer A.<br>4. Let poll sleep for idle, then open it again. | The new title shows within 90 s and the vote count is 3, and still 3 after poll wakes. | Not Run |
| TC-032 | Two deploys of one app at once. REQ-03, EC-18. | 1. Start two tiny deploy commands for poll in two terminals within 1 s.<br>2. Open poll as Viewer A. | One deploy succeeds and the other gets 409 deploy_in_progress. The vote count is unchanged. | Not Run |

### REQ-04: A coding agent deploys, lists, invites and revokes through tools. Should, owner Pratham.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-041 | Agent deploys and invites. REQ-04, UC-01. | 1. In Claude Code with the Tiny Cloud MCP server, ask it to deploy samples/poll as poll and invite Viewer A.<br>2. Ask it to list apps and check every tool result. | deploy_app returns JSON with the link and status running. invite_person returns the lowercase email. list_apps shows poll with 1 invite. | Not Run |
| TC-042 | Bad tool arguments. REQ-04, EC-05, EC-07. | 1. Call deploy_app with an empty name, then a 31 character name.<br>2. Call deploy_app with a folder that does not exist.<br>3. Check the Control API log. | invalid_argument for both names and folder_not_found for the folder. The Control API log shows no request. | Not Run |

### REQ-05: An owner invites a person by email. Must, owner Phani.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-051 | Invite one person. REQ-05. | 1. Run tiny invite poll with Viewer A's email in mixed case.<br>2. Query the invites table. | 201 with the email in lowercase. One invites row for poll and that email. | Not Run |
| TC-052 | Same email twice. REQ-05, EC-33. | 1. Invite Viewer A to poll.<br>2. Invite Viewer A to poll again. | The second call returns 409 already_invited. Still one row. | Not Run |
| TC-053 | Bad email input. REQ-05, EC-03, EC-33. | 1. Run tiny invite poll sam@ .<br>2. Send a 255 character email to POST /v1/apps/poll/invites with curl. | The CLI exits 2 and sends nothing. The API returns 400 bad_email. No row is added. | Not Run |

### REQ-06: A viewer logs in with an emailed 6-digit code. Must, owner Pratham.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-061 | First login. REQ-06, AC-02.1. | 1. Invite Viewer A to poll.<br>2. Open the poll link in a fresh browser profile and enter Viewer A's email.<br>3. Enter the code from the inbox.<br>4. Inspect the tiny_session cookie in DevTools. | poll opens. The cookie is HttpOnly, Secure and SameSite=Lax and expires in 30 days. | Not Run |
| TC-062 | Existing session. REQ-06, UC-02 flow A1. | 1. Stay logged in from TC-061.<br>2. Invite Viewer A to signup and open its link. | signup opens with no login page. | Not Run |
| TC-063 | Repeat request and email outage. REQ-06, EC-38, EC-40. | 1. Request a code for Viewer A twice within 60 s.<br>2. Set RESEND_API_KEY to an invalid key on dev and request a code. | Only one email arrives. With the bad key the page shows could not send code, try again after one retry. | Not Run |

### REQ-07: Wrong or expired codes are refused. Must, owner Pratham.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-071 | Wrong code. REQ-07, AC-02.2. | 1. Request a code for Viewer A.<br>2. Enter a different 6 digit code.<br>3. Enter the correct code. | The wrong code shows an error and no session. The correct code then logs Viewer A in. | Not Run |
| TC-072 | Five wrong tries. REQ-07, AC-02.2, EC-39. | 1. Request a code.<br>2. Enter 5 wrong codes.<br>3. Enter the correct code. | The correct code is refused after the 5th wrong try. No session is created. | Not Run |
| TC-073 | Expired and reused codes. REQ-07, AC-02.3. | 1. Request a code, then set its expires_at to 1 s ago with psql on dev.<br>2. Enter it.<br>3. Log in with a new code, then enter that same code in a second browser. | The expired code is refused with no session. The used code is refused. | Not Run |

### REQ-08: An uninvited email gets no email and the same page. Should, owner Pratham.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-081 | Uninvited email. REQ-08, AC-02.4. | 1. On the login page enter the Stranger email.<br>2. Check the login_codes table and the Resend log. | The check your email page shows. No login_codes row and no email is sent. | Not Run |
| TC-082 | Odd input. REQ-08, EC-13. | 1. Enter a 254 character email.<br>2. Enter not-an-email.<br>3. Enter Viewer A's email in capitals. | The same page each time and no 500 error. Only the capitalized invited email gets a code. | Not Run |

### REQ-09: A logged-in viewer who is not invited gets access denied. Must, owner Pratham.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-091 | Not invited to app X. REQ-09, AC-02.5. | 1. Log in as Viewer A, who is invited to poll only.<br>2. Open the signup link.<br>3. Check the signup container log. | 403 access denied. The signup log shows no request from Viewer A. | Not Run |
| TC-092 | Unknown host. REQ-09, EC-13. | 1. Open a hostname under the staging domain that matches no app. | 403 access denied. | Not Run |
| TC-093 | Missing or bad cookie. REQ-09, EC-15. | 1. Open poll with no cookie.<br>2. Open poll with the tiny_session value changed by one character. | Both redirect to the login page. poll receives no request. | Not Run |

### REQ-10: The app is told who is viewing and the header cannot be faked. Must, owner Pratham.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-101 | Identity header. REQ-10. | 1. Log in as Viewer A and open /whoami on poll. | The page shows Viewer A's email in lowercase. | Not Run |
| TC-102 | Forged header with a session. REQ-10, EC-15. | 1. With Viewer A's cookie, curl /whoami with X-Tiny-Email set to admin at another address. | The page still shows Viewer A's email. | Not Run |
| TC-103 | Forged header without a session. REQ-10, EC-15. | 1. curl /whoami with only a forged X-Tiny-Email header. | Redirect to login. poll's log shows no request. | Not Run |

### REQ-11: Removing a person cuts them off within 1 second. Must, owner Pratham.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-111 | Revoke while the page is open. REQ-11, AC-04.1, EC-14. | 1. Open the poll live view as Viewer A, which keeps a stream open.<br>2. Run tiny revoke poll with Viewer A's email and note the time of the reply.<br>3. Note when the stream closes and reload the page. | The stream closes within 1 s of the reply. The reload shows access denied. | Not Run |
| TC-112 | Revoke from the agent. REQ-11, REQ-04. | 1. Re-invite Viewer A and open poll.<br>2. Call revoke_person through the MCP server. | Same result as TC-111. | Not Run |
| TC-113 | Invite and revoke race. REQ-11, EC-34. | 1. Run invite and revoke for Viewer A at the same moment, 20 times, with a script.<br>2. After each run, check the invites table and request poll as Viewer A.<br>3. Revoke an email that is not invited. | In all 20 runs Viewer A gets 200 when the invite row exists and 403 when it does not. The last step returns 404 invite_not_found. | Not Run |

### REQ-12: An owner sees apps and manages invites in a browser. Could, owner Pratham.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-121 | Dashboard list and invites. REQ-12. | 1. Log in to the Dashboard as Owner.<br>2. Compare the apps list with tiny list.<br>3. Invite and revoke Viewer B on poll's page. | Names, links, status and invite counts match tiny list. The invite and revoke show on the page and in tiny list. | Not Run |
| TC-122 | Bad input and errors. REQ-12, EC-09 to EC-12. | 1. Enter sam@ in the invite form.<br>2. Revoke Viewer B twice from two open tabs.<br>3. Log in as Owner 2, who has no apps.<br>4. Stop Postgres and press the Dashboard's refresh button. | The form blocks the email. The second revoke shows as done and the list refreshes. The empty list shows a message. The reload shows try again with the last list and its time. | Not Run |

### REQ-13: Idle apps sleep and wake on the next request. Should, owner Phani.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-131 | Idle stop on staging. REQ-13. | 1. On staging, open poll once, then send no requests for 12 minutes.<br>2. Run docker ps and query apps.status. | poll's container is not running and status is stopped. | Not Run |
| TC-132 | Two requests while stopped, and an app that never answers. REQ-13, EC-26, EC-28. | 1. Stop poll, then send 2 requests at the same moment.<br>2. Count docker start lines in the Sleeper log.<br>3. Deploy samples/silent, which answers on its first start only, let it sleep and open it twice within 30 s. | One start and both requests get the page. silent shows app unavailable after 2 s, status is failed, and there is no second start within 30 s. | Not Run |

### REQ-14: One app cannot reach another app's files or network. Must, owner Phani.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-141 | Files. REQ-14, AC-05.1. | 1. Run docker exec into poll and list /var/tiny/data and /data.<br>2. Try to open signup's folder under /var/tiny/data. | Only poll's own /data is visible. signup's data is unchanged. | Not Run |
| TC-142 | Network. REQ-14, EC-32. | 1. From inside poll, curl signup's container address on port 3000.<br>2. From inside poll, connect to port 5432 on the host's Docker bridge address. | Both fail with a timeout or refused connection. | Not Run |
| TC-143 | Container limits. REQ-14, EC-29. | 1. From inside poll, look for /var/run/docker.sock and write a file to /.<br>2. Run docker inspect on poll.<br>3. Deploy samples/hog, open /hog, which allocates 300 MB, then open signup. | No socket, and the write fails as read-only. Limits show 256 MB memory and 0.5 CPU. hog is stopped by Docker and signup still loads. | Not Run |

### REQ-15: An owner logs in and gets a deploy token. Must, owner Phani.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-151 | Owner login. REQ-15. | 1. Run tiny login with an email on OWNER_EMAILS and enter the code.<br>2. Check ~/.tiny/config.json and the deploy_tokens table.<br>3. Seed 4 more active tokens for Owner in deploy_tokens, run tiny login once more and count active tokens. | The config file is mode 600 and holds the token. The table holds only a hash with expiry 90 days out. No more than 5 tokens are active. | Not Run |
| TC-152 | Email not on the owner list. REQ-15, EC-39. | 1. Run tiny login with an email not on OWNER_EMAILS. | The same check your email reply. No email and no code row. | Not Run |
| TC-153 | Expired token. REQ-15, EC-04, EC-37. | 1. Set the token's expires_at to yesterday with psql.<br>2. Run tiny list. | 401 and the CLI prints run tiny login. | Not Run |

### REQ-16: An owner sets secret values for an app. Should, owner Phani.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-161 | Secret reaches the app. REQ-16. | 1. Send PUT /v1/apps/poll/env/API_KEY with value abc123 and the owner token, using curl.<br>2. Let poll sleep and wake, then open /whoami.<br>3. Query app_secrets. | /whoami shows API_KEY is abc123. value_enc does not contain abc123. | Not Run |
| TC-162 | No token and no leaks. REQ-16, EC-19, EC-43. | 1. Call PUT /v1/apps/poll/env/API_KEY with no token.<br>2. Call it for an app that does not exist.<br>3. grep -r abc123 /var/tiny/logs. | 401 bad_token, then 404 app_not_found. grep finds nothing. | Not Run |

### REQ-17: An owner deletes an app and its data. Could, owner Phani.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-171 | Delete removes everything. REQ-17. | 1. Send DELETE /v1/apps/poll with the owner token, using curl.<br>2. Check docker ps, docker images, docker network ls, /var/tiny/data and the app_secrets and invites tables. | No container, image, network, data folder, secrets or invites are left for poll. | Not Run |
| TC-172 | Delete during deploy and invite after delete. REQ-17, EC-35. | 1. Start a deploy of signup and send DELETE /v1/apps/signup with curl once apps.status is deploying.<br>2. Delete signup, then invite Viewer A to it. | The delete gets 409 deploy_in_progress. The invite after delete gets 404. | Not Run |

### NFR-01: Link in under 90 s, code email in 10 s, app visible in 60 s. Must, owner Phani.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-N11 | Deploy time. NFR-01. | 1. On staging, deploy samples/poll 10 times with a script that records start and link times. | All 10 runs return the link in under 90 s. | Not Run |
| TC-N12 | Code email time and visible time. NFR-01, AC-02.1. | 1. Request 10 codes, 2 for each of Viewer A to E, at least 60 s apart, and record send and inbox times.<br>2. In a fresh browser profile, open poll once as each of Viewer A to E and record link opened to app visible. | Every email arrives in under 10 s. Every app is visible in under 60 s. | Not Run |
| TC-N13 | Slow build. NFR-01, EC-22. | 1. Deploy samples/slowbuild, whose install step waits 130 s. | The build stops between 120 and 125 s with build_failed. No container runs. | Not Run |

### NFR-02: Wake in under 2 s and revoke in under 1 s. Must, owner Phani.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-N21 | Wake time. NFR-02. | 1. 20 times, stop poll and time a request to its first byte. | All 20 wakes take under 2 s. | Not Run |
| TC-N22 | Revoke time. NFR-02, REQ-11. | 1. Repeat TC-111 20 times with a script that records reply and stream close times. | All 20 streams close within 1 s. | Not Run |
| TC-N23 | Wake with low memory. NFR-02, EC-25. | 1. Wake apps until free memory is under 10 percent.<br>2. Request one more stopped app. | The least recently used app is stopped and the new app wakes in under 2 s. | Not Run |

### NFR-03: About 20 apps on one server. Could, owner Phani.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-N31 | 20 apps under load. NFR-03. | 1. Deploy 20 copies of poll and keep 5 awake.<br>2. Run autocannon with 50 connections for 5 minutes across the 5 awake apps, using a tiny_session cookie for Viewer A, who is invited to all 5. | No 5xx responses and server memory stays under 90 percent. | Not Run |
| TC-N32 | Storage limit. NFR-03, EC-29. | 1. Deploy samples/bigdata, which writes past 1 GB.<br>2. Run the daily size check. | bigdata is stopped and shows storage limit. The other apps keep running. | Not Run |

### NFR-04: No plain-text secrets, HTTPS only, fail closed. Must, owner Pratham.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-N41 | Nothing stored in plain text. NFR-04, EC-43. | 1. After a full test run, read the login_codes, sessions, deploy_tokens and app_secrets tables.<br>2. grep the logs for every code, token, cookie and secret used in the run. | Only hashes and encrypted values in the tables. grep finds nothing. | Not Run |
| TC-N42 | HTTPS only. NFR-04. | 1. curl -I http:// on the poll host.<br>2. Check the certificate with openssl s_client. | HTTP redirects to HTTPS. The certificate is valid for the wildcard domain. | Not Run |
| TC-N43 | Fail closed. NFR-04, EC-16, EC-36. | 1. Stop Postgres.<br>2. Open poll as Viewer A and call GET /v1/apps. | The Router shows try again later and poll gets no request. The API returns 503 db_unavailable. | Not Run |

### NFR-05: Stay within 100 codes a day and the retention limits. Should, owner Phani.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-N51 | Daily email cap. NFR-05, EC-37. | 1. On dev, seed 100 login_codes rows dated today.<br>2. Request a code for Viewer A. | No email is sent and the page shows try again tomorrow. | Not Run |
| TC-N52 | Nightly cleanup. NFR-05. | 1. Seed expired sessions, codes and tokens, one viewer email removed 31 days ago and one removed 29 days ago.<br>2. Place a log file dated 15 days ago.<br>3. Run the cleanup job and log rotation. | All expired rows, the 31 day email and the old log file are gone. The 29 day email is kept. | Not Run |

### NFR-06: A first-time owner deploys and shares within 10 minutes. Should, owner Pratham.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-N61 | Pilot owner session. NFR-06. | 1. Give a pilot owner the README and samples/poll, with no other help.<br>2. Start a timer.<br>3. The owner installs the CLI, logs in, deploys poll and invites a viewer.<br>4. Stop the timer when the viewer opens poll. | Each of the 3 pilot owners finishes within 10 minutes. | Not Run |
| TC-N62 | Owner recovers from a mistake. NFR-06, REQ-02. | 1. Give a pilot owner samples/nostart and the README, with no other help.<br>2. The owner deploys it, reads the error and fixes the app.<br>3. Stop the timer when the fixed app deploys. | Each of the 3 pilot owners fixes and deploys the app within 10 minutes using only the error message and the README. | Not Run |

### NFR-07: Recovery after a server restart. Should, owner Phani.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-N71 | Restart recovery. NFR-07. | 1. Cast 3 votes in poll and let signup sleep.<br>2. Reboot the staging server and start a timer when it is reachable over SSH.<br>3. Request poll and signup every 10 s until both load. | Both apps load within 2 minutes, apps.status matches docker ps, and poll still shows 3 votes. | Not Run |

## 5. Test environment

| **Environment** | **Hardware and software**                                                                                                                                        | **Data and configuration**                                                                                                                                                       |
|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Development     | Each member's laptop with macOS or Ubuntu, planned Docker Engine 27, Node.js 22 LTS, Postgres 16 in Docker, Vitest 2                                             | Seed script with the test identities and sample apps. tiny.env.dev uses IDLE_MINUTES=1 for functional sleep tests only                                                           |
| Staging         | One rented Linux server inside the $20 to $30 budget, planned as Ubuntu 24.04 LTS with 2 vCPU and 4 GB RAM. Caddy 2, Docker Engine 27, Node.js 22, Postgres 16 | Production settings: IDLE_MINUTES=10, MAX_ARCHIVE_MB=50, BUILD_TIMEOUT_S=120, DAILY_EMAIL_CAP=100. Wildcard DNS and certificate on the staging domain. All timing cases run here |
| Pilot           | The staging server after M4, with the pilot users                                                                                                                | Real invites for the 3 pilot owners and 5 pilot viewers. No test data mixed in                                                                                                   |

- Test identities: Owner and Owner 2, emails on OWNER_EMAILS, where Owner 2 has no apps; Viewer A to Viewer E, five team-controlled inboxes; and Stranger, a team inbox invited to nothing. Login cases rotate across these inboxes so no email gets more than 5 code requests an hour, as the Ethics Statement allows.

- Sample apps in the repo: poll saves votes in /data, keeps a live stream open and has /whoami, which shows X-Tiny-Email and API_KEY. Also signup, nostart, silent, slowbuild, hog, bigdata and huge, and the archives unsafe-dotdot, unsafe-link, empty, 10,001 files, and 50 MB plus 1 byte. Until the CLI is done in T9, cases send the same request to the Control API with curl.

- Browsers: current stable Chrome, Firefox and Safari on macOS, and Safari on iOS for one pilot viewer. The exact versions are written in each test log.

- Network: tests run from campus Wi-Fi and a home connection, and the test log records which one.

- Tools: autocannon 8, curl, psql, Chrome DevTools, openssl and gitleaks 8.

## 6. Pass and fail criteria

- A case passes when every expected result is seen and every measured value meets its part 3 threshold.

- A case fails when any result differs or any threshold is missed in the stated trials. A single failed trial fails the case.

- A case is Blocked when the environment is at fault, such as a Resend outage or a server down. It is rerun after the fix and never counts as a pass.

- Defect severity: S1 is unauthorized access, data loss or a leaked secret. S2 is a broken Must feature. S3 is a broken Should feature or a Must with a workaround. S4 is cosmetic.

- The plan passes when all Must cases pass in one full run on staging, at least 15 of the 17 Should cases pass, Could cases are run and reported but do not decide the result, every part 3 metric tied to a Must requirement is met, no S1 or S2 defect is open, the pilot usability targets are met, and our advisor signs off.

- The plan fails if any S1 defect is open, any isolation or access case fails, or any Must metric is missed.

## 7. Schedule

Core flows and data integrity come first: access, revoke, isolation and saved data are tested before the owner tools and the Dashboard.

| **Milestone** | **Test activity**                                                                                                                                    | **Owner**                              | **Evidence**                                         |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------|------------------------------------------------------|
| M1, Dec 4     | Planned: CI runs gitleaks and Vitest on every push. The server answers over HTTPS and migrations run twice. Spike baselines for deploy and wake time | Both                                   | CI run, spike notes in Planning                      |
| P1, Jan 22    | Unit and integration with seeded sessions and curl: TC-051, 052, 092                                                                                 | Pratham, Phani                         | CI test report                                       |
| M2, Feb 12    | System on staging with curl in place of the CLI: TC-031, 061, 071, 091, 093, 101 to 103, 111, 141                                                    | Both                                   | Test log and screen recording                        |
| P2, Mar 5     | Integration: TC-011, 041, 042, 053, 151 to 153. System on staging: TC-131, 132                                                                       | Pratham, Phani                         | CI test report and staging test log                  |
| M3, Mar 26    | Every remaining integration case written and run once on dev, including TC-021, TC-161, TC-162 and the REQ-12 and REQ-17 cases                       | Both                                   | CI report, defect list                               |
| M4, Apr 9     | System on staging: full part 4 run, all NFR timing and load cases, security cases TC-141 to 143 and TC-N41 to N43, restart case TC-N71               | Phani for timing, Pratham for security | Test report with timing tables and autocannon output |
| M5, Apr 23    | Acceptance: pilot sessions TC-N61 and N62 and advisor review. Final full regression run                                                              | Pratham                                | Pilot notes, timing sheet, advisor sign-off          |

## 8. Definition of done

A feature is done when:

- Its unit tests and its part 4 cases are written and pass, and CI is green.

- The other member reviewed and approved the pull request.

- The README or API contract describes it.

- It has no open S1 or S2 defect.

- Its row in the traceability matrix shows its test results.

The project is done when:

- Every Must case passes in one full staging run and every part 3 metric tied to a Must requirement is met.

- No S1 or S2 defect is open, and every S3 defect is written down with its workaround.

- The pilot sessions meet the usability targets.

- The test report with evidence is committed to the repository.

- Our advisor signs off on the results.
