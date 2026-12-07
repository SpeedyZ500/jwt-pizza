# Peer Penetration Tests

Me: Spencer Zaugg

Partner: Thomas Jones

## Self attacks

I automated my attacks using a `.sh` file. I can direct it at any server.

### My self attacks

#### Attack 1: Default Admin

| ITEM | RESULT |
| ---- | ------ |
| Date | December 4, 2026 |
| Target | pizza-service.projectyggdrasil.click |
| Classification | Security Misconfiguration |
| Severity | 3 |
| Description | Uses the default admin password to access the administrator account |
| Images | ![Default Admin](./images/selfAttackDefaultAdmin.png) `.sh` code for my attack with the proof that it passed |
| Corrections | Changed the administrator password |

#### Attack 2: Free Pizza

| ITEM | RESULT |
| ---- | ------ |
| Date | December 4, 2026 |
| Target | pizza-service.projectyggdrasil.click |
| Classification | Insecure Design |
| Severity | 3 |
| Description | Through insecure design the user can just input the price they want, in this case free but could be negative value |
| Images | ![Free Pizza](./images/selfAttackFreePizza.png) User got free pizza includes `.sh` code for the attack |
| Corrections | Verify price of the pizza orders before creating the order |

#### Attack 3: Exposes Internal details in API errors Attack

| ITEM | RESULT |
| ---- | ------ |
| Date | December 4, 2026 |
| Target | pizza-service.projectyggdrasil.click |
| Classification | Mishandled Exceptions |
| Severity | 1 |
| Description | Stack Trace is exposed to the caller when the errors occur |
| Images | ![Exposes Internal Information](./images/selfAttackExposesInternalInfo.png) exposed Stacktrace and `.sh` code for the attack |
| Corrections | Remove stack trace from the returned JSON error message |

#### Attack 4: No Password Login Attack

| ITEM | RESULT |
| ---- | ------ |
| Date | December 4, 2026 |
| Target | pizza-service.projectyggdrasil.click |
| Classification | Identification and Authentication Failures |
| Severity | 3 |
| Description | Can log in to any user without a password |
| Images | ![Logged in without password](./images/selfAttackNoPasswordLogin.png) Shows that you can login without a password and the `.sh` file's code for the attack |
| Corrections | Verify that there is a password before allowing them to login |

#### Attack 5: Update user password no expiration

| ITEM | RESULT |
| ---- | ------ |
| Date | December 4, 2026 |
| Target | pizza-service.projectyggdrasil.click |
| Classification | Identification and Authentication Failures |
| Severity | 2 |
| Description | Doesn't log out users after the password is changed |
| Images | ![Update Password no Logout Attack](./images/selfAttackNoSessionExpire.png) Shows that the password change doesn't expire other sessions and the `.sh` file's code for the attack |
| Corrections | Cause the JWT's to expire when user changes password |

#### Attack 6: Token Doesn't Expire Attack (6 minutes)

| ITEM | RESULT |
| ---- | ------ |
| Date | December 4, 2026 |
| Target | pizza-service.projectyggdrasil.click |
| Classification | Identification and Authentication Failures |
| Severity | 2 |
| Description | Doesn't log out users after a significant period of time |
| Images | ![No Expiration attack](./images/selfAttackNoSessionExpire.png) The token doesn't expire when the database spins down |
| Corrections | Add JWT expiration condition So Users must log back in every 5 minutes |

### Thomas Jones Attacks

#### Attack 1 — SQL Injection (user update)

| Item           | Result                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | Dec 7 2026 |
| Classification | A03: Injection                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Severity       | 3                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Description    | `PUT /api/user/:userId` passes the `name` and `email` fields straight into a string-concatenated `UPDATE` statement in `updateUser()` (every other query in the codebase uses parameterized `?` placeholders). Profile editing is an intended feature, but because the input is not sanitized, the `name` field can be used to inject arbitrary SQL. As an ordinary authenticated diner I injected a subquery via the `name` field targeting the admin account (`a@jwt.com`). An initial payload confirmed injection by triggering MySQL error 1093 (`You can't specify target table 'user' for update in FROM clause`) — proof the subquery was parsed and executed as SQL rather than stored as a literal name. I bypassed the 1093 restriction with a nested derived table: `{"name":"x', email=(SELECT p FROM (SELECT password AS p FROM user WHERE email='a@jwt.com') AS t)-- "}`. This copied the **admin account's bcrypt password hash into my own email column**; reading it back via `GET /api/user/me` returned another user's stored credential hash — data exfiltration the application never permits through its UI — confirming an exploitable SQL injection. Notably, because the injected payload ended with a `-- ` comment, the server's trailing `WHERE id=<userId>` clause was commented out, so the `UPDATE` ran with **no WHERE clause and modified every row in the `user` table** — overwriting all users' names and emails (including the admin's), an unbounded mass data-modification well beyond editing one's own profile. |
| Images         | ![SQLi admin hash exfiltration](./images/sql_injection_admin_password.png)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Corrections    | Parameterized the statement: `UPDATE user SET name=?, email=?, password=? WHERE id=?` with bound values.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

#### Attack 2 — Broken Access Control (unauthenticated franchise delete)

| Item           | Result                                                                                                                                                                                                                                                                                                                                                                                  |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | Dec 7 2026 |
| Classification | A01: Broken Access Control                                                                                                                                                                                                                                                                                                                                                              |
| Severity       | 3                                                                                                                                                                                                                                                                                                                                                                                       |
| Description    | `DELETE /api/franchise/:franchiseId` had no `authenticateToken` middleware and no admin/ownership check (every other destructive route has both). Sending the request with **no `Authorization` header** returned `200 {"message":"franchise deleted"}` and removed the franchise, its stores, and the associated franchisee roles — so any anonymous caller can destroy any franchise. |
| Images         | ![Unauthenticated franchise delete](./images/franchise_deletion_with_no_auth.png)                                                                                                                                                                                                                                                                                                                                                            |
| Corrections    | Added `authRouter.authenticateToken` and an admin/ownership check to the route before `DB.deleteFranchise`.                                                                                                                                                                                                                                                                             |

#### Attack 3 — Security Misconfiguration (over-permissive CORS)

| Item           | Result                                                                                                                                                                                                                                                                                                                                                           |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | Dec 7 2026 |
| Classification | A05: Security Misconfiguration                                                                                                                                                                                                                                                                                                                                   |
| Severity       | 2                                                                                                                                                                                                                                                                                                                                                                |
| Description    | The service reflects the request `Origin` back in `Access-Control-Allow-Origin` and also sets `Access-Control-Allow-Credentials: true`. Resending a request with `Origin: https://evil.com` echoed that exact origin in the response, so any website can make credentialed cross-origin calls to the API and read the responses on behalf of a logged-in victim. |
| Images         | ![Reflected CORS origin](./images/CORS_availability.png)                                                                                                                                                                                                                                                                                                                                              |
| Corrections    | Restricted `Access-Control-Allow-Origin` to an allowlist of the known frontend origin instead of reflecting the request origin; never pair a reflected origin with `Allow-Credentials: true`.                                                                                                                                                                    |

#### Attack 4 — Security Misconfiguration (information disclosure)

| Item           | Result                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Date           | Dec 7 2026 |
| Classification | A05: Security Misconfiguration                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Severity       | 1                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Description    | Two leaks: (a) the global error handler returns `err.stack` in the JSON response, so a malformed request body produced a 500 exposing server source file paths (`/usr/src/app/...`); (b) `GET /api/docs` returns a `config` block disclosing the AWS RDS database cluster endpoint (`...rds.amazonaws.com`, region `us-east-1`) and the factory URL. Both are reachable by an unauthenticated caller and hand an attacker useful reconnaissance. |
| Images         | ![/api/docs config leak](./images/information_disclosure_a.png) ![Stack trace in 500 response](./information_disclosure_b.png)                                                                                                                                                                                                                                                                                                                                                                                                            |
| Corrections    | Removed `stack` from error responses in production and removed the `config` block from the `/api/docs` output.                                                                                                                                                                                                                                                                                                                                   |

#### Attack 5 — Identification & Authentication Failures (no rate limiting)

| Item           | Result                                                                                                                                                                                                                                                                                                                                                                                             |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | Dec 7 2026 |
| Classification | A07: Identification & Authentication Failures                                                                                                                                                                                                                                                                                                                                                      |
| Severity       | 1                                                                                                                                                                                                                                                                                                                                                                                                  |
| Description    | `PUT /api/auth` (login) and `POST /api/auth` (register) enforce no rate limiting, throttling, or account lockout. 20 consecutive failed logins against `a@jwt.com` all returned `404` with no delay or `429`, and the correct credential succeeded immediately afterward — the account was never locked. This permits unlimited password guessing / credential stuffing and mass account creation. |
| Images         | ![No rate limiting on login](./images/password_spam.png)                                                                                                                                                                                                                                                                                                                                                                                    |
| Corrections    | Added `express-rate-limit` to the auth routes (e.g. 10 requests / 15 min per IP) to throttle repeated login and registration attempts.                                                                                                                                                                                                                                                             |

---

## Peer Attacks

### My Peer attacks

#### Peer Attack 1: Default Admin

| ITEM | RESULT |
| ---- | ------ |
| Date | December 7, 2026 |
| Target | pizza-service.pizza-tgjones.click |
| Classification | Security Misconfiguration |
| Severity | 3 |
| Description | Uses the default admin password to access the administrator account |
| Images | ![Default Admin](./images/peerAttackDefaultAdmin.png) `.sh` code for my attack with the proof that it passed |

#### Peer Attack 2: Free Pizza

| ITEM | RESULT |
| ---- | ------ |
| Date | December 7, 2026 |
| Target | pizza-service.pizza-tgjones.click |
| Classification | Insecure Design |
| Severity | 3 |
| Description | Through insecure design the user can just input the price they want, in this case free but could be negative value |
| Images | ![Free Pizza](./images/peerAttackFreePizza.png) User got free pizza includes `.sh` code for the attack |

#### Peer Attack 3: Exposes Internal details in API errors Attack

| ITEM | RESULT |
| ---- | ------ |
| Date | December 7, 2026 |
| Target | pizza-service.pizza-tgjones.click |
| Classification | Mishandled Exceptions |
| Severity | 0 |
| Description | Stack Trace is not exposed to the caller when the errors occur |
| Images | ![Exposes Internal Information](./images/peerAttackExposesInternalInfo.png) does not expose internal information |

#### Peer Attack 4: No Password Login Attack

| ITEM | RESULT |
| ---- | ------ |
| Date | December 7, 2026 |
| Target | pizza-service.pizza-tgjones.click |
| Classification | Identification and Authentication Failures |
| Severity | 3 |
| Description | Can log in to any user without a password |
| Images | ![Logged in without password](./images/peerAttackNoPasswordLogin.png) Shows that you can login without a password and the `.sh` file's code for the attack |

#### Peer Attack 5: Update user password no expiration

| ITEM | RESULT |
| ---- | ------ |
| Date | December 7, 2026 |
| Target | pizza-service.pizza-tgjones.click |
| Classification | Identification and Authentication Failures |
| Severity | 2 |
| Description | Doesn't log out users after the password is changed |
| Images | ![Update Password no Logout Attack](./images/peerAttackNoSessionExpire.png) Shows that the password change doesn't expire other sessions and the `.sh` file's code for the attack |

#### Peer Attack 6: Token Doesn't Expire Attack (6 minutes)

| ITEM | RESULT |
| ---- | ------ |
| Date | December 7, 2026 |
| Target | pizza-service.pizza-tgjones.click |
| Classification | Identification and Authentication Failures |
| Severity | 2 |
| Description | Doesn't log out users after a significant period of time |
| Images | ![No Expiration attack](./images/peerAttackNoSessionExpire.png) The token doesn't expire when the database spins down |

### Thomas Jones Peer Attacks

#### Attack 1 — SQL injection in `/api/user/:id` endpoint

| Item        | Result                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | Dec 7 2026 |
| Description | As an authenticated diner, sent `PUT /api/user/<id>` with a SQL-injection payload in the `name` field — `{"name":"x', email=(SELECT p FROM (SELECT password AS p FROM user WHERE email='a@jwt.com') AS t) WHERE id=<id>-- "}` — attempting to break out of the `UPDATE`'s string literal, run a subquery, and copy the admin's password hash into the test user's email, then read it back via `GET /api/user/me`. **Result: unsuccessful** — the payload was stored verbatim as the literal user name and no SQL was evaluated (the email was unchanged), indicating the endpoint uses parameterized queries. Severity 0. |
| Images      | ![SQLi attempt on peer](./images/attack_1_against_peer.png)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

#### Attack 2 — Deleting a franchise without an authorization token

| Item        | Result                                                                                                                                                                                                                                                                                                                                                                                 |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | Dec 7 2026 |
| Description | Sent `DELETE /api/franchise/<id>` with **no `Authorization` header** to test whether the delete endpoint is unprotected and lets anyone destroy a franchise (and its cascaded stores/roles). **Result: unsuccessful** — the endpoint rejected the unauthenticated request (`401 unauthorized`) rather than deleting, showing it enforces authentication and authorization. Severity 0. |
| Images      | ![Franchise delete attempt on peer](./images/attack_2_against_peer.png)                                                                                                                                                                                                                                                                                                                                                                |

#### Attack 3 — Over-permissive CORS

| Item        | Result                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Date           | Dec 7 2026 |
| Description | Sent a request with a forged `Origin: https://evil.com` header (`GET /api/order/menu`) and inspected the response CORS headers to see whether the server reflects an arbitrary origin and pairs it with `Access-Control-Allow-Credentials: true`, which would let any website make credentialed cross-origin calls on behalf of a logged-in victim. **Result:** _[fill in what you observed — if the response echoed `Access-Control-Allow-Origin: https://evil.com` with `Allow-Credentials: true` → successful, Severity 2; if the evil origin was not reflected → unsuccessful, Severity 0]_. |
| Images      | ![CORS test on peer](./images/attack_3_against_peer.png)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |

#### Attack 4 — Information disclosure (stack traces & `/api/docs` config)

| Item        | Result                                                                                                                                                                                                                                                                                                                                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Date           | Dec 7 2026 |
| Description | Unauthenticated recon on two leaks: (a) requested `GET /api/docs` to check for a `config` block disclosing the database host and factory URL; (b) sent a malformed JSON body to `PUT /api/auth` to check whether 500 error responses return a `stack` trace leaking server file paths. **Result:** Nothing of concern was embeded in the config block. The 500 error response did not return the stack trace |
| Images      | ![Info disclosure test on peer](./images/attack_4_against_peer.png)                                                                                                                                                                                                                                                                                                                                                                                      |

#### Attack 5 — No rate limiting on authentication

| Item        | Result                                                                                                                                                                                                                                                                                                                                                                  |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | Dec 7 2026 |
| Description | Sent a rapid burst of failed login attempts to `PUT /api/auth` (wrong passwords for `a@jwt.com`) to test for password request limits or account lockout. **Result:** _[fill in what you observed — all attempts went through with no `429`/lockout → successful, Severity 1; requests were throttled with `429` after N attempts → unsuccessful/hardened, Severity 0]_. |
| Images      | ![Rate limiting test on peer](./images/attack_5_against_peer.png)                                                                                                                                                                                                                                                                                                                                                 |

---

## Summary of Learnings

I learned a lot, For example I learned that you can forget the fact that you fixed an SQL injection attack earlier in the semester. I've also learned that you need to double check that you are checking for a password. Don't trust the code just given to you. Do some expiration of tokens, and limit the visibility of those tokens to other websites. Restrict your CORS, don't let another website use your tokens. I failed hitting the same password over and over, and over permissive CORS.

It is useful to have a second set of eyes to look over your security issues, I discovered a lot, but while my code itself was secure, my permissions were not secure.

It is my understanding that my partner learned much the same. Though I think he also learned to investigate the code more thouroghly. I was able to thwart several of his attacks becasue of things I did to reduce the number of lines of code I had.

The most common vulnerabiliites were Identification and Authentication Failures, Broken Access Control, and Security Misconfiguration. Hardening didn't change his results much becasue we targeted different things.

I now know that it is important to write secure code the first time, that way you don't have a bunch of security vulneribilities that you have to resolve later, combing through the code to identify them. Thankfully AI is a big help in identifying the issues, though the vulnribilities themselves may not be possible to test using AI.

I gave Thomas Jones 5 stars.
