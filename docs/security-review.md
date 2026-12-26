# TechGauge Security Review (AUD-15, Step 57)

## 1. Purpose, scope and method

This document records the security review of TechGauge (backlog ticket AUD-15, Step 57). It is a code review by reading, done at a stated commit. It is not a penetration test, and it does not replace running tests or builds. A review by reading can miss runtime behavior; items that need a runtime check are listed per part.

Method:
- The Reviewer audits each part read-only and reports findings with severity, evidence and a recommendation.
- The coordinator (the main session) triages the findings and spot-checks the evidence in the code.
- The developer decides: fix, ticket, or accept in writing.

Severity scale: Critical (exploitable now, serious damage), High (exploitable with some effort or a serious weakness), Medium (a real weakness with limited impact or preconditions), Low (hardening, a small deviation), Info (an observation, a test gap or a documentation matter).

Decision A1: Critical and High findings are fixed inside AUD-15. Medium and Low findings become follow-up tickets, or the developer accepts them in writing.

Ticket IDs: see `docs/backlog.md` (AUD-15 follow-ups). Follow-up tickets are named in the tables below.

## 2. Status of the parts

| Part | Subject | Status |
|---|---|---|
| a | Authentication and session | Reviewed 2026-12-26 at `71e9e8b`; no Critical or High |
| b | Authorization per endpoint | Reviewed 2026-12-26 at `71e9e8b`; no Critical or High |
| c | Confidentiality | Reviewed 2026-12-26 at `71e9e8b`; no Critical or High |
| d | Validation, errors and logging | Reviewed 2026-12-26 at `71e9e8b`; no Critical or High |
| e | Audit log and AUD-09 | Reviewed 2026-12-26 at `71e9e8b`; no Critical or High |
| f | HTTP and edge (headers, CSP, nginx, TLS) | Reviewed 2026-12-26 at `71e9e8b`; no Critical or High |
| g | Dependencies and known vulnerabilities | Reviewed 2026-12-26 at `71e9e8b`; no Critical or High |
| h | Images, Compose and secrets | Reviewed 2026-12-26 at `71e9e8b`; no Critical or High |
| i | CI (SHA pins, Dependabot) | Done in phase 1, `71e9e8b`: all actions pinned by SHA, Dependabot for `github-actions` only |
| j | Operations documents | Not yet reviewed (phase 4) |

Result so far: no Critical or High finding in parts a-h. Production use is not recommended yet; see section 12.

## 3. Part a: authentication and session

Findings (evidence is the Reviewer's reading unless marked "coordinator-verified"):

| ID | Title | Severity | Evidence | Status |
|---|---|---|---|---|
| A-1 | Lockout can deny a known account indefinitely, including the sole administrator (5 wrong passwords per 15 minutes re-lock it; no unlock procedure in `operations.md`). Recommendation: a break-glass unlock SQL in `operations.md`; part of the F1 decision | Medium | `UserCredentialService.java:82-89`; `UserAccountRepository.recordFailedLogin` `:59-68` (coordinator-verified) | Follow-up ticket AUD-17; see F1 |
| A-2 | The lock state is read before BCrypt, so a parallel burst gets more than 5 guesses per cycle. Recommendation: decide after an atomic update (`update ... returning locked_until`), or accept under F1. Reviewer confidence: likely, needs a runtime test | Low | `UserCredentialService.java:75-87` (coordinator-verified) | Follow-up ticket SEC-13 |
| A-3 | Frontend: a failed logout call leaves the server session alive, and a reload restores the session (shared PC). Recommendation: tell the user or retry, do not claim they are logged out. A bug | Low | `session.ts:118-128` (coordinator-verified) | Follow-up ticket FRN-09 |
| A-4 | Temporary passwords never expire. Recommendation: an expiry (for example 72 hours) or accept | Low | `UserAccount.java:118-125` | Follow-up ticket SEC-14. It changes the authentication design, so it needs the developer's approval before implementation |
| A-5 | Refresh and logout rely on `SameSite=Strict` only (no Origin or custom-header check). Recommendation: an optional fixed header or Origin check if the frontend and API share a registrable domain, otherwise accept | Low | `SecurityConfig.java:60`; `AuthController.java:35-52`; `RefreshTokenCookie.java:38` | Follow-up ticket SEC-15 |
| A-6 | The JWT secret check is length only. Recommendation: reject obvious low-entropy keys; document `openssl rand -base64 32` | Low | `TokenConfig.java:46-62` | Follow-up ticket SEC-15 |
| A-7 | Access tokens outlive logout; with the 60-second clock skew a token can be accepted for about 16 minutes. Recommendation: document | Info | `TokenConfig.java:37`; `RefreshTokenService.revoke` `:94-98` | Accepted / informational |
| A-8 | A residual login timing difference between a known and an unknown email (a few ms against about 60 ms of BCrypt). Runtime check needed | Info | Reviewer's reading of the login path | Accepted / informational |
| A-9 | The first administrator's password stays in the container environment if the variable is not removed. Optional startup warning | Info | `FirstAdministratorInitializer.java:34-55`; `operations.md:30` | Accepted / informational |
| A-10 | The last-administrator rule counts locked and must-change administrators; administrators can reset other administrators (by design, audited); the password policy is 12-64 characters with no breach list (D4); the refresh grace is 10 seconds (D13) | Info | `UserService.java:166-170` | Accepted / informational |

F1 (recorded, decision deferred): there is no per-IP rate limiting. Only the per-account lockout exists; the nginx `default.conf.template` has no `limit_req`, and no `X-Forwarded-*` header is trusted (`operations.md:87`). Per-IP or per-account-and-address limiting would also limit A-1 (lockout of the sole administrator) and A-2. The developer decided on 2026-12-26 that the decision waits for the production environment (the proxy or load balancer). Status: recorded; deferred.

Checked and sound:
- HS256 is pinned (`TokenConfig.java:40`); the claims iss, sub, iat and exp are validated.
- Roles and the active state are reloaded on every request (`UserTokenAuthenticationConverter.java:34-46`); the roles claim is unused; the bearer token is read only from the header.
- Refresh token: 32 bytes from `SecureRandom`, stored as a SHA-256 hash, row lock on use, reuse revokes the whole family (committed), a cleanup job, `RefreshConcurrencyTests`; revocation by `tokensValidFrom`.
- Cookie: `HttpOnly`, `SameSite=Strict`, `Path=/api/v1/auth/`, host-only, `Max-Age`, `Secure` (off in the local profile).
- The same 401 for every login failure; a dummy hash of the same cost; an atomic failure counter; a password change revokes the other families; the role-less token is enforced in the backend.
- Bootstrap uses an advisory lock and does not log the password; seed users have an unusable hash and exist in the seed context only.
- `UserController` is `@TechnicalAdminOnly`; last-administrator rule under an advisory lock; deny by default; Actuator exposes health only and nginx answers 404 for `/actuator`; RFC 9457 errors without internals; no CORS is needed; stateless.
- Frontend: the token is in memory only, no web storage, same-origin credentials, a single refresh, a safe `returnPath`.

Not reviewed / needs a runtime check:
- The numbers of A-2 and A-8 (runtime).
- API response headers such as `Cache-Control: no-store`, and the CSP (part f). Secure cookie on localhost in Safari (part f).
- Whether login failures, lockouts and refresh reuse should be audited (part e).
- Dockerfiles and secret delivery (parts h, j).

## 4. Part b: authorization per endpoint

Scope: 72 endpoints in 14 controllers. `SecurityConfig.java:62-64` permits only the public paths and requires authentication for everything else; `@EnableMethodSecurity` with a meta-annotation on every handler. `SecurityConfigTests.everyApplicationEndpointDeclaresItsAuthorization` (line 64) and `TokenAuthenticationTests` (`onlyTheLoginEndpointsArePublic`; `rejectsRequestsWithoutAValidTokenOnEveryProtectedEndpoint`, 9 bad-token variants with real JWTs) back this.

Findings:

| ID | Title | Severity | Evidence | Status |
|---|---|---|---|---|
| B-1 | HR receives the interviewers' private question notes in the evaluations view. It conflicts with the wording of `requirements.md:56` and `CLAUDE.md` section 5, but was decided earlier (backlog E7, Q1, Q7, P2). The HR read is not audited (the workspace view is) | Low | `EvaluationResultsController.java:25-28`; `EvaluationResultsService.java:68` | Accepted: kept as decided; the documents are corrected (section 14) |
| B-2 | Evaluations can still be started, changed and submitted after the interview is COMPLETED and after the hiring decision; the report is recomputed on read and the decision stores no snapshot. This affects the integrity of the decision's evidence | Low (ticket priority Medium: it protects the evidence of a recorded decision) | `AssignedInterviewReference` counts COMPLETED as started (coordinator-verified); `EvaluationService.java:62`, `:147`; `HiringDecisionService.record` `:49-66` | Decided; to be implemented in a follow-up ticket EVA-14 |
| B-3 | A wrong-role caller can get 400 validation details before the 403 (method security runs after argument resolution). It reveals field rules only. Likely; one test to confirm | Low | `ApiExceptionHandler.java:56`, `:83` against `:153` | Follow-up ticket SEC-16 |
| B-4 | A TECHNICAL_ADMIN can grant themselves HR, INTERVIEWER or HIRING_MANAGER and can reset any user's password (impersonation); both are audited (`USER_ROLES_CHANGED`, `USER_PASSWORD_RESET`), but later actions are attributed to the victim | Low/Info | `UserService.replaceRoles` `:103-123`; `resetPassword` `:150-158`; backlog C9 | Accepted: TECHNICAL_ADMIN is a fully trusted role; the audit log is the compensating control |
| B-5 | Test gap: the role matrix uses mock users, which bypass `UserTokenAuthenticationConverter`. Missing: a real-token matrix, the role-less token per controller group, a role change taking effect on the next request. SEC-09 is still open | Medium (test gap) | Reviewer's reading of the tests | Merged into the existing SEC-09 (real-token role matrix) |
| B-6 | Test gap: nothing pins that `@Authenticated` appears only on `CurrentUserController`; `SecurityConfigTests` accepts any `@PreAuthorize` | Info | `SecurityConfigTests` | Follow-up ticket SEC-16 |

Checked and sound:
- Deny by default; a role-less token grants no authorities (`UserTokenAuthenticationConverter.java:42-44`); roles and the active state reloaded on each request.
- Interviewer isolation (`InterviewRepository.java:62-82`, `101-115`): the same 404 for unassigned, draft, cancelled and unknown interviews; removal ends access; a foreign key prevents removing an evaluated interviewer; interviewers can change only in DRAFT or SCHEDULED.
- Hiring manager isolation: 404 before 409; `/reports` filtered by the token's user; the decision takes a PESSIMISTIC_WRITE lock; a second decision gets 409.
- Drafts are excluded from the results (`EvaluationResultsService.java:84-87`); the report removes notes, question content and contact details (asserted by tests).
- No mass assignment (owner and decidedBy come from the current user); the state machine (`InterviewStatus.TRANSITIONS`), a submitted evaluation gives 409, optimistic version; paging cap of 100 and a sort whitelist; nested IDs are checked against their parent; competency criteria are admin-only; 401 and 403 problem details.

Not reviewed / needs a runtime check:
- Business rules of the catalogue services; frontend route guards; items of parts a, d, e, f.
- springdoc paths are permitted in `SecurityConfig` regardless of profile; that it is disabled outside the local profile is shown only by a test (the coordinator also confirmed that springdoc is disabled in `application.properties` and enabled only in `application-local.properties`).
- Seed data; runtime timing; B-3 needs one test to confirm.

## 5. Part c: confidentiality

Exposure summary:
- Question bank content: TECHNICAL_ADMIN only (`QuestionController.java:17-24`); lists carry no content; search covers titles only (`QuestionRepository.java:19`).
- Templates: TECHNICAL_ADMIN sees titles only in the content paths; HR sees `TemplateOptionResponse` (id, name, duration, version).
- Interview snapshot content: the assigned INTERVIEWER only, in SCHEDULED, IN_PROGRESS or COMPLETED (`InterviewerWorkspaceController.java:22`; `InterviewStatus.java:18`); HR's `InterviewQuestionSummary` maps no content columns.
- Evaluation drafts: the owner only; results show SUBMITTED evaluations only.
- Submitted evaluations and question notes: HR reads all, including notes (E7, Q7); an interviewer reads only their own (but see C-1); the hiring manager's report has feedback, strengths, weaknesses and evidence, but no notes (`ReportApiTests` asserts this).
- Reports: HR any completed one; a hiring manager only assigned ones, otherwise 404 (`ReportController.java:39`).
- Candidate email, phone and notes: HR only (`CandidateController.java:28`); others see a name only.
- Audit details hold metadata only (IDs, codes, field names, counts). Password and refresh hashes and the JWT secret are never exposed.

Findings:

| ID | Title | Severity | Evidence | Status |
|---|---|---|---|---|
| C-1 | A user with HR and INTERVIEWER can read the other interviewers' submitted evaluations of an interview they are assigned to, before submitting their own. It conflicts with "interviewers never see each other's evaluations" (backlog E7) and with independent assessments (`requirements.md:336`) | Medium | `EvaluationResultsController.java:15`, `:25` (`@HrOnly`, no interviewer check; coordinator-verified); `api-design.md:436` ("a user with both roles has HR's access"; coordinator-verified) | Decided (see section 13); to be implemented in a follow-up ticket EVA-13 |
| C-2 | The nginx access log carries search terms (candidate and user names, emails) in the query string and in the Referer. It breaks the logging policy of `architecture.md` section 13. Recommendation: `access_log off`, or a `log_format` with `$uri`, status and `$request_id` (no `$request`, `$args` or `$http_referer`); document in `operations.md` section 3 | Medium | `default.conf.template` has no `access_log` or `log_format`; the default `nginx.conf` of `nginx:1.31-alpine` has `log_format main` with `"$request"` and `"$http_referer"`, and `access_log` goes to `/var/log/nginx/access.log`, a symlink to `/dev/stdout` (coordinator-verified). Sources of the terms: `CandidateController.java:34-44`; frontend `candidate/api.ts:23`; `CandidateListPage.tsx:22` | Follow-up ticket AUD-18 |
| C-3 | `Cache-Control: no-store` on API responses relies on Spring Security defaults and is untested. Recommendation: a MockMvc test on the workspace, HR evaluations and report | Low | `SecurityConfig` has no `.headers()`; `operations.md:91` | Follow-up ticket SEC-17 |
| C-4 | The default `toString` on records with confidential content: `QuestionContent`, `QuestionContentRequest`, `QuestionRubric`, `CreateQuestionRequest`, `CreateQuestionVersionRequest`, `QuestionVersionResponse` (questionbank); `HiringDecisionResponse` (reporting); `CandidateResponse`, `CandidateSummaryResponse` (candidate); `CurrentUserResponse` (security); `UserAccountReference` (user). No current log line leaks. Recommendation: IDs-only `toString` overrides or a test | Low | Reviewer's reading | Follow-up ticket SEC-18 |
| C-5 | The rule A4 (no personal data in audit details) holds by convention only; `AuditDetails.with(String,Object)`, `fromTo` and `withAll` accept any object. Recommendation: restrict value types or add a call-site test | Low | `AuditDetails.java:30` | Follow-up ticket SEC-18 |
| C-6 | Reads of expected answers and rubrics by TECHNICAL_ADMIN are not audited (backlog B8 decision) | Low | Backlog B8; `api-design.md` section 5.10 | Accepted per B8; revisit at production readiness |
| C-7 | Unexpected errors log a stack trace and the library's message; documented in `architecture.md` section 13; `spring.mvc.log-resolved-exception` is false by default. Suggestion: an `OutputCapture` test for a validation failure with content | Info | `ApiExceptionHandler.java:160` | Accepted / informational |
| C-8 | `application-local.properties` is inside the production jar; `SPRING_PROFILES_ACTIVE=local` would enable Swagger, the seed context, `show-sql` and a non-Secure cookie. The default is safe (springdoc disabled, `SecurityConfigTests.java:60` asserts 404; nginx forwards only `/api/`). Suggestion: a startup guard or a line in `operations.md` | Low (Reviewer rated Info; raised to Low for the follow-up) | Reviewer's reading; the coordinator confirmed springdoc is disabled in `application.properties` and enabled only in `application-local.properties` | Follow-up ticket AUD-19 |

Checked and sound:
- No entity is returned; records with hand-whitelisted fields; no `@Json*` annotations.
- Module boundaries for content: `QuestionContentLookup` is used only by `InterviewService`; `EvaluationResultsLookup` offers only `resultsWithoutNotes`; `results()` is package-private. A list never shows more than the detail; search is not on content; uniform 404s.
- All `log.*` calls carry IDs, enums or counts; the Hibernate JDBC error log is off; an integrity violation logs the SQL state and the constraint only; problem details never echo rejected values or other users' data (409 responses repeat the administrator's own input).
- Secrets: the token is in memory, no web storage, no `dangerouslySetInnerHTML`, `.env` is ignored, no credentials are committed; seed data in the seed context only.
- Actuator health only, nginx 404 for `/actuator`; OpenAPI disabled outside the local profile.
- Hidden tab panels in the frontend hold only data the role already receives (the report types have no note field).
- nginx: no `proxy_cache`; `index.html` is no-cache; hashed assets are cached; nginx 503 and 413 pages are no-store. The audit log is read-only and TECHNICAL_ADMIN only.

Not reviewed / needs a runtime check:
- Authentication mechanics (parts a, b); the database server's log (part j); Dockerfile, Compose and logging drivers (part h); migrations beyond the seed data; frontend fixtures; runtime behavior.

## 6. Part d: validation, errors and logging

Findings (evidence is the Reviewer's reading unless marked "coordinator-verified"):

| ID | Title | Severity | Evidence | Status |
|---|---|---|---|---|
| D-1 | A NUL character in the login email, or in the question tag filter, is refused by PostgreSQL and becomes a 500 with an ERROR stack trace in the log, with no login needed. With F1 (no per-IP limit) it can flood the logs and alerts. Recommendation: apply the email pattern to `LoginRequest.email` (it still looks like a normal rejected login); reject control characters in the tag filter; tests | Medium | `LoginRequest.java:7` (`@NotNull @Size(max=254)`, no pattern); `UserCredentialService.java:75`; `QuestionService.java:268`; `ApiExceptionHandler.handleUnexpected`. Coordinator-verified at runtime on the developer's local backend: a login with a NUL in the email gave 500, a normal unknown email gave 401 | Fixed in AUD-15 (uncommitted), by the developer's choice despite A1; another Coder is implementing it |
| D-2 | An out-of-range timestamp gives 500 instead of 400. `requireFuture` has a lower bound only; the interview list `from`/`to` and the audit filters have no range (`timestamptz` ends around year 294276). Recommendation: an upper bound (now plus a few years) for `scheduledAt`, bounded filters, 400 | Low | `InterviewService.java:334`; `AuditLogController.java:38-39` | Follow-up ticket INT-12 |
| D-3 | The backend has no request body limit; only nginx has `client_max_body_size 1m`. Jackson parses the whole body before the list limits apply. The backend port is not published. Recommendation: a filter or Tomcat limit returning a 413 problem detail, or document nginx as the only cap. Same as F-8 | Low | `default.conf.template:17`; no limit in the backend configuration | Follow-up ticket SEC-19 (together with F-8); documented in `operations.md` section 3 and `architecture.md` section 13 |
| D-4 | `X-Request-Id` is chosen by the caller (`[A-Za-z0-9._-]{1,64}`) and stored in `audit_log.request_id`, so it can blur correlation. Recommendation: accept, or let nginx set `$request_id` | Info | `RequestId.java:31` | Accepted / informational |
| D-5 | The Jackson coercion defaults are not pinned (a string `"3"` or `4.9` is accepted for an integer score) | Info | Reviewer's reading | Accepted / informational |

Checked and sound:
- `@Valid` on every `@RequestBody`, with nested `@Valid` and `@NotNull`; the DTO `@Size` limits match the column lengths.
- Collection limits (levels 20, tags 10, follow-ups 10, 50 per template and role, scores and marks 50, interviewers and hiring managers 5); duplicates are rejected.
- Numeric ranges (scores 1-5, weights 1-100, durations 15-480, minutes 1-120); unknown enums give 400; the email has `@Email` and an ASCII pattern of 254 characters; `appliedOn` is bounded; the regular expressions are linear.
- IDs are `Long` and an overflow gives 400; `PageQuery` page 0-100000, size 1-100; sort whitelists with an `id` tie-breaker.
- `SearchPattern` escapes `!`, `%` and `_` and rejects control and surrogate characters; every `@Query` is static with named parameters; native queries bind their parameters.
- `ApiExceptionHandler` covers the MVC exceptions as problem details, with a fixed 500 text and no type names.
- All `log.*` calls carry IDs, enums, counts, the SQL state or the constraint name; the MDC holds the request ID only, cleared in `finally`; the ID pattern prevents CR and LF.

Not reviewed / needs a runtime check:
- D-2 and D-3 at runtime; the Jackson coercion; container-level errors through Boot's `/error` (are they RFC 9457?); other PostgreSQL error logs; the nginx 413 is not automated (checked live in Step 53).

## 7. Part e: audit log and AUD-09

Findings:

| ID | Title | Severity | Evidence | Status |
|---|---|---|---|---|
| E-1 | Security events are logged, not audited: the lock transition is not logged as such, refresh-token reuse is only a `log.warn`, and there is no audit entry for login, logout or session revocation. Failed logins stay in the log as decided (A3, U4). Recommendation: audit refresh-token reuse and the lock event (user ID only) | Low | `UserAccountRepository.recordFailedLogin`; `RefreshTokenService.java:84` | Follow-up ticket AUD-20: audit entries for an account becoming locked and for refresh-token reuse, user ID only |
| E-2 | `INTERVIEW_WORKSPACE_VIEWED` writes one row per GET, unbounded, with no retention (Q-09, A9); the application role cannot delete. Recommendation: retention as an owner-side job when Q-09 is decided; consider one entry per interviewer, interview and time window | Low | `InterviewerWorkspaceService.java:89`; `api-design.md` section 5.11 | Follow-up ticket AUD-22 (deferred on Q-09, with the retention) |
| E-3 | No startup check that the application does not run as the owner. `DB_APP_USERNAME` may equal `DB_USERNAME`; equal names would lose the AUD-09 protection or break Liquibase's tables through the REVOKE of migration 023 (unverified). Recommendation: a startup check that the datasource user cannot UPDATE, DELETE or TRUNCATE `audit_log`, or that the names differ; a test | Low | Reviewer's reading of the configuration and migration 023 | Follow-up ticket AUD-23 |
| E-4 | Append-only stops modification and deletion, not forged inserts: migration 022 checks only a non-blank action and the details type, and `actor_user_id` is free | Info | Migration 022 | Accepted / informational; stated in `operations.md` section 2.1 |
| E-5 | `occurredAt` comes from the application clock at creation, and the sort is `occurredAt` then `id` (A1) | Info | `AuditLog.java:57` | Accepted / informational |

Checked and sound:
- 40 `AuditAction` values; `audit.record` is called in every mutating service (the counts match the endpoints); reads are audited only for the workspace (C-6, B-1); evaluation start and save are not audited (A6).
- `AuditTrail` uses `Propagation.MANDATORY`: no entry without a transaction, a rollback removes the entry, and the workspace read fails closed. A password change and its entry are one transaction. The request ID comes from the MDC. Unchanged updates write nothing (A7).
- `AuditLog` is `@Immutable`; the repository offers only `save`, `findById` and `search`.
- Migration 023 grants as designed: no TRUNCATE, the changelog tables revoked, sequences USAGE and SELECT only (so no `setval`), default privileges for the owner. From PostgreSQL 15 `PUBLIC` has no CREATE on the schema (tested on the pinned 18). No code needs UPDATE, DELETE or TRUNCATE on `audit_log`; the refresh-token cleanup deletes from `refresh_token` only.
- `AuditLogController` is TECHNICAL_ADMIN only, with validated paging and filters and a sort on `occurredAt` only.

Not reviewed / needs a runtime check:
- Test gap (Info): tests for `setval`, `ALTER TABLE` and `CREATE TRIGGER` on `audit_log` as the application role; ticket SEC-16 (widened).
- The audit query plans (no index on `action`, a `count(*)` per page); Q-10; the production usernames.

## 8. Part f: HTTP and edge

No Critical, High or Medium finding.

| ID | Title | Severity | Evidence | Status |
|---|---|---|---|---|
| F-1 | The immutable one-year `Cache-Control` is also sent on 404 responses under `/assets/` (`add_header ... always`). A rolling deploy or a CDN could cache a 404 for a year. Recommendation: drop `always` on that header and keep it on the security headers | Low | `default.conf.template:55-59` (`try_files $uri =404`) | Follow-up ticket AUD-24 |
| F-2 | The HTTPS guidance of `operations.md` section 3 was incomplete: no HTTP to HTTPS redirect, no rule that nginx's port is reachable only from the TLS proxy, no HSTS parameters. The backend never sends HSTS | Low | `operations.md` section 3 | Documentation corrected by this review (section 14) |
| F-3 | nginx passes a client's `X-Forwarded-*` headers through unchanged, while `operations.md` said "nginx sends none". No impact today (the backend ignores them). If forwarded headers are ever trusted, nginx must overwrite them (or use `real_ip` with a trusted proxy) | Low | `default.conf.template:21-35` sets only `Host` | Documentation corrected by this review (section 14) |
| F-4 | No `limit_req` or `limit_conn` at the edge. A limit on `/api/v1/auth/` needs a trusted client address (F-3) | Low | `default.conf.template` | Falls under F1 (recorded; decision deferred) |
| F-5 | The security headers are missing on responses nginx generates itself (`@api_unavailable`, `@api_too_large`, `/actuator` 404, server-level 400 and 414). Optional: `nosniff` on the two error locations | Info | `default.conf.template:37-52` | Accepted / informational |
| F-6 | nginx's default `50x.html` stays in the html root and is served with 200. Optional: remove it | Info | `frontend/Dockerfile:21` | Accepted / informational |
| F-7 | No COOP or CORP headers; only the one `_blank` link has `rel="noopener noreferrer"`. Optional | Info | Reviewer's reading | Accepted / informational |
| F-8 | The backend has no request size limit of its own (Tomcat defaults); the 1 MB cap is in nginx only. Acceptable while the backend is not published. Same as D-3 | Info | `default.conf.template:17` | Follow-up ticket SEC-19 (together with D-3) |

Checked and sound:
- CSP: `default-src 'self'`; script, style, image, font and connect sources `'self'`; `object-src 'none'`; `base-uri 'self'`; `form-action 'self'`; `frame-ancestors 'none'`; no `unsafe-inline`, `unsafe-eval` or `data:`. It fits the built output (one module script, one stylesheet, fonts from `/assets`, no `eval`, no style elements, no sourcemaps).
- `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: same-origin` and `Permissions-Policy`, all with `always`. The `add_header` inheritance is correct (none in the server block; `/` and `/assets` include the snippet; the SPA fallback re-enters `location /`).
- `/api/` carries only Spring's headers (checked in Step 53); Spring's defaults send `nosniff`, `DENY` and `no-store`, and no HSTS behind HTTP.
- Proxy: only `/api/` reaches the backend; path normalization sends `/api/../actuator` to the 404; `/v3/api-docs` and `/swagger-ui` fall to the SPA; `client_max_body_size 1m`, `proxy_connect_timeout 5s`, `server_tokens off`, no `autoindex`; a single `server_name _` and the backend ignores `Host`; the SPA fallback serves only the html root.
- No CORS (D14); Actuator exposes health only (`HealthEndpointTests`); the cookie flags come from configuration and are right behind a TLS proxy.
- Ports: PostgreSQL on 127.0.0.1 in development; production publishes only the frontend on 127.0.0.1:8088.
- Frontend: one `_blank` link, gated by `^https?://` (`types.ts:121`); no `window.open` or `innerHTML`; IDs are encoded.

Not reviewed / needs a runtime check:
- R3: a browser check of the CSP (login, every page, printing, fonts, favicon, no violations); `favicon.svg` inline styles when opened directly (cosmetic); F-1 with a real CDN; the real header output on port 8088; path tricks such as `/api/..;/actuator` (`StrictHttpFirewall` expected); the real production proxy; nginx's master process running as root (part h).
- Test gap: Spring's `nosniff` and `X-Frame-Options` on API responses are untested; ticket SEC-17 (widened).

## 9. Part g: dependencies and known vulnerabilities

Findings:

| ID | Title | Severity | Evidence | Status |
|---|---|---|---|---|
| G-1 | No automated vulnerability check: `frontend.yml` runs `npm ci`, lint, test and build but no `npm audit`; `backend.yml` has none; Dependabot is configured for `github-actions` only (B1); the repository's "Dependabot alerts" setting is unknown. Recommendation: (a) enable Dependabot alerts (a repository setting, notifications only, covering npm and Gradle); (b) a non-blocking `npm audit --omit=dev` in `frontend.yml`, blocking at high later; (c) a monthly manual Spring Boot patch check | Medium | `.github/workflows/frontend.yml`, `backend.yml`, `.github/dependabot.yml` | CI step added in AUD-15 (uncommitted); alerts: the developer's repository setting (notifications only, covering npm and Gradle; no version-update pull requests, so B1 is unchanged) |
| G-2 | No Gradle dependency locking or verification metadata (no `gradle.lockfile`). Optional | Low | Build files | Accepted / informational |

G-3 (floating base image tags) is merged into H-1.

npm audit, run by the Reviewer on 2026-12-26: `npm audit --omit=dev` reported 0 vulnerabilities (the first attempt failed with a transient `ENOTFOUND`, the second succeeded); the full audit reported 0 vulnerabilities.

Dependency versions at `71e9e8b` (knowledge-based, not a scan; the versions are newer than the Reviewer's knowledge, so the absence of known vulnerabilities is not confirmed by this list):
- Frontend runtime: react 19.3.1, react-dom 19.3.1, react-router 8.5.5, @fontsource-variable/inter 5.3.2, scheduler 0.28.0. Development: vite 8.4.3, vitest 5.1.2, typescript ~7.0.2, jsdom 29.1.1, oxlint 1.97.
- Backend runtime classpath: Spring Boot 4.2.0; springdoc 3.3.0 (swagger-ui 5.36.0); PostgreSQL JDBC 42.7.14; Hibernate 7.4.15; Liquibase 5.0.4; Tomcat 11.0.27; Jackson databind 3.1.8; Nimbus JOSE 10.9.1; HikariCP 7.1.0; snakeyaml 2.7; commons-lang3 3.21.0. No test dependencies are on the runtime classpath.
- The frontend lockfile is committed, and `npm ci` is used in CI and in the Dockerfile. The Gradle wrapper is committed; there is no dependency lock.

Checked and sound:
- A committed frontend lockfile and `npm ci` in CI and the image build; the Gradle wrapper is committed; no test libraries in the production classpath.

Not reviewed / needs a runtime check:
- A real vulnerability scan of the dependencies and the images (Trivy, grype); the Dependabot alerts setting (the developer's setting).

## 10. Part h: images, Compose and secrets

Findings:

| ID | Title | Severity | Evidence | Status |
|---|---|---|---|---|
| H-1 | Base images are pinned by tag, not by digest: `eclipse-temurin:25-jdk` and `25-jre`, `node:24-alpine`, `nginx:1.31-alpine`; `postgres:18.7-alpine` is exact. Documented in `operations.md`. Digest pinning would need Dependabot for Docker, which is outside B1. Includes G-3 | Low | `backend/Dockerfile:9,22`; `frontend/Dockerfile:8,19` | Accepted / informational (documented in `operations.md` section 1) |
| H-2 | The Compose files set no `read_only`, `cap_drop`, `no-new-privileges`, memory limit or `pids_limit`. `backend/Dockerfile:30` sets `MaxRAMPercentage=75`, which is 75% of the host's memory without a container limit, so the comment "the container's memory limit sets the heap" is true only with a limit. Recommendation: `no-new-privileges`, `cap_drop: ALL` (nginx needs some capabilities), a memory limit for the backend, `read_only` with `tmpfs` for the backend | Low | `compose.production.yaml`; `backend/Dockerfile:30` | Follow-up ticket AUD-21: hardening of `compose.production.yaml` (a memory limit for the backend, `no-new-privileges`, `cap_drop`). The memory note is added to `operations.md` section 2 |
| H-3 | The nginx container's master process runs as root (port 80, no `USER`). Recommendation: `nginx-unprivileged` (a new base image needs its own approval) or rely on `cap_drop` | Low | `frontend/Dockerfile:18-26` | Follow-up ticket AUD-21 (with H-2); nginx stays on the stock image, since a different image would need its own approval |
| H-4 | No `HEALTHCHECK` in the Dockerfiles; the frontend has no Compose healthcheck | Info | Dockerfiles; Compose files | Accepted / informational |
| H-5 | Secrets are plain environment variables (`compose.production.yaml:44-52` for the backend, `:20-21` for the database), readable through `docker inspect` or `/proc/<pid>/environ`. `operations.md` acknowledges it. File-based secrets are the next step for a real Compose deployment | Medium | `compose.production.yaml`; `operations.md` section 2 | Accepted (documented; the sentence on access to the Docker socket is added to `operations.md` section 2) |
| H-6 | The owner's password is in the backend container (`compose.production.yaml:46-47`), so a compromised backend can change the audit log | Medium | `compose.production.yaml` | AUD-16 |
| H-7 | `TECHGAUGE_ADMIN_PASSWORD` is passed on every start (`:-` in `compose.production.yaml:52`); `operations.md` says to remove it. Optional WARN. Same as A-9 | Low | `compose.production.yaml:52` | Accepted / informational (same as A-9) |
| H-8 | The frontend `.dockerignore` is fine; the build context is `frontend/` only; the final image holds `dist` only | Info | `frontend/.dockerignore` | Accepted / informational |
| H-9 | BuildKit caches are not part of the final images | Info | Dockerfiles | Accepted / informational |
| H-10 | No `json-file` log rotation options (`max-size`) in the Compose files, so container logs are unbounded (operational) | Low | Compose files | Follow-up ticket AUD-21 (with H-2) |

H-10 was not numbered in the Reviewer's report ("Also (Low, operational)"); the ID was added here.

Secrets inventory:

| Secret | Where it is used | Rotation | Notes |
|---|---|---|---|
| `DB_PASSWORD` (owner) | `.env` or the secret store; the database container; the backend (Liquibase only, AUD-16) | `ALTER ROLE`, then the variable, then a restart (changing `POSTGRES_PASSWORD` alone applies to a new volume only) | Rotation is not documented (part j) |
| `DB_APP_PASSWORD` | Database init (first volume only); the backend | `ALTER ROLE`, then the variable, then a restart | Rotation is not documented (part j) |
| `TECHGAUGE_JWT_SECRET` | The backend | Change and restart; logs everybody out | Documented in `operations.md` section 2 |
| `TECHGAUGE_ADMIN_PASSWORD` | The backend, first start only | Remove after the account exists | Documented; see H-7 and A-9 |
| CI values | Dummy values for `docker compose config` only | None | No real secret in CI |

There are no other secrets. Checks: the values in `.env.example` are empty; `.env` is git-ignored and was never tracked; the history search found one hit, commit `b4b76ae`, `backend/src/main/resources/application.properties` (`spring.datasource.password`), which is DBI-04, accepted on 2026-12-18 as a local development password (backlog line 53). Part j records the DBI-04 confirmation.

Checked and sound:
- Backend: multi-stage build, a non-root `techgauge` user (`USER` at `Dockerfile:29`), root-owned application files, no `ARG` or `ENV` secrets, an allowlist `.dockerignore`.
- Frontend: multi-stage build; the final image is nginx plus `dist`.
- Compose: PostgreSQL on 127.0.0.1 in development; production publishes only the frontend on 127.0.0.1, with no ports for the database and backend; required variables use `:?`; `db/init` is mounted `:ro`; `restart: unless-stopped`; a readiness healthcheck with `depends_on: service_healthy`.
- CI builds without push or login, uses no secrets, and pins actions by SHA. nginx has `server_tokens off`, a 404 for `/actuator` and a 1 MB body limit.

Not reviewed / needs a runtime check:
- That the backend image really runs as `techgauge`; the `docker inspect` exposure; a real image scan; secrets in the logs (parts d-f); the log driver's rotation.
- For part j: `operations.md` line 150 makes a log claim not verified here; there is no rotation procedure for the database passwords; backlog line 1914 lists DBI-04 under missing tasks although line 53 marks it Done (stale; the Planner's file); the list of third-party actions in `operations.md` (around line 143) omits `setup-node` (it holds for the backend workflow).

## 11. Coordinator verification

The coordinator confirmed in the code:
- A-1, A-2 and A-3: `UserCredentialService.authenticate`; `session.ts` logout.
- B-2: `AssignedInterviewReference` counts COMPLETED as started.
- C-1: `EvaluationResultsController` is `@HrOnly` with no interviewer check; `api-design.md:436` says a user with both roles has HR's access.
- C-2: the default `nginx.conf` of `nginx:1.31-alpine` has `log_format main` with `$request` and `$http_referer`; `access_log` goes to `/var/log/nginx/access.log`, a symlink to `/dev/stdout`.
- Springdoc is disabled in `application.properties` and enabled only in `application-local.properties`.
- D-1 (phase 3): a login with a NUL character in the email gave 500 on the developer's local backend, and a normal unknown email gave 401.
- Jackson databind 3.1.8 (part g): `dependencyInsight` shows it is selected by the Spring Boot 4.2.0 `jackson-bom` constraint ("Selected by rule, By constraint"). Informational.

All other evidence in this document is the Reviewer's reading only.

## 12. Open items affecting production use

- Q-09 (retention of candidate data): undecided.
- Q-10 (the managed database and the application role): to be checked.
- Q-08: still open.

Production use is not recommended until Q-09 is decided and Q-10 is checked. AUD-15 does not block on them (coordinator decision C).

Open questions of the AUD-15 breakdown:
- Q1 (where production runs): open; it decides Q-10, the backup tooling, the log destination, AUD-16 and F1.
- Q2 (who owns the Actions minutes and the volume of Dependabot pull requests): open.
- Q3 (a real-token role matrix, SEC-09): open; the gap is recorded as B-5.
- Q4 (is `architecture.md` section 10 in step with the code): answered by part a. It is in step with the code but thin; section 10 was extended (section 14).

## 13. Decisions of the developer (2026-12-26)

- C-1 (Medium): when an HR user is also an assigned interviewer of that interview, HR's evaluations view and the report show no other interviewer's evaluation until that user has submitted their own. Decided; to be implemented in EVA-13. Until then `api-design.md:436` describes the current behavior (HR's access in full).
- B-1 (Low): kept as decided (E7, Q7, P2). HR sees submitted evaluations including question notes. Drafts stay private to the interviewer. The documents are corrected (section 14). Accepted.
- B-2 (Low): once a hiring decision is recorded, evaluations can no longer be started, changed or submitted (409). Decided; to be implemented in EVA-14.
- B-4 (Low/Info): TECHNICAL_ADMIN is a fully trusted role; the audit log (`USER_ROLES_CHANGED`, `USER_PASSWORD_RESET`) is the compensating control. Accepted.
- F1: no per-IP rate limiting; recorded, with the decision deferred to the production environment (the proxy or load balancer). This includes A-1's scenario, the lockout of the sole administrator.
- A-4 changes the authentication design and needs the developer's approval before implementation.
- Accepted as informational: A-7, A-8, A-9, A-10, C-7. C-6 is accepted per B8 and is revisited at production readiness.
- D-1 (Medium): fixed inside AUD-15 despite A1, by the developer's choice (uncommitted; another Coder is implementing it).
- G-1 (Medium): the developer turns on GitHub Dependabot alerts (a repository setting: notifications only, covering npm and Gradle; no version-update pull requests, so B1 is unchanged), and a non-blocking `npm audit --omit=dev` step is added to `frontend.yml` (uncommitted).
- E-1 (Low): audit entries are to be added for an account becoming locked and for refresh-token reuse (user ID only). Failed logins stay in the log as decided (A3, U4). Ticket AUD-20.
- H-2 and H-3 (Low): ticket AUD-21 for the hardening of `compose.production.yaml` (a memory limit for the backend, `no-new-privileges`, `cap_drop`), with the log rotation (H-10); nginx stays on the stock image, since a different image would need its own approval.
- Accepted as informational (parts d-h): D-4, D-5, E-4, E-5, F-5, F-6, F-7, G-2, H-1 (documented in `operations.md` section 1), H-4, H-7 (same as A-9), H-8, H-9. H-5 is accepted (documented). H-6 is AUD-16. F-4 falls under F1. F-2 and F-3 are corrected in the documents.
- Follow-up tickets (parts d-h): E-1 AUD-20; H-2, H-3 and H-10 AUD-21; E-2 AUD-22 (deferred on Q-09); E-3 AUD-23; F-1 AUD-24; D-2 INT-12; D-3 and F-8 SEC-19; the audit-log test gap of part e widened into SEC-16; the API header assertions of part f widened into SEC-17.
- Follow-up tickets: C-1 EVA-13 (Medium); B-2 EVA-14 (Medium); A-1 AUD-17 (Medium); C-2 AUD-18 (Medium); C-8 AUD-19 (Low); A-2 SEC-13; A-4 SEC-14 (Low, deferred, needs the developer's approval); A-5 and A-6 SEC-15; B-3 and B-6 SEC-16; C-3 SEC-17; C-4 and C-5 SEC-18; A-3 FRN-09; B-5 merged into SEC-09.

## 14. Documentation corrections made by this review

- `requirements.md` section 3.1: the HR statement is aligned with decisions E7, Q7 and P2.
- `api-design.md`: section 5.11 (C-1 decision), section 8 (matrix note, replaced "initial proposal" note, TECHNICAL_ADMIN as a trusted role).
- `architecture.md` section 10 (lockout, refresh cookie, per-request user check) and section 13 (the policy also applies to the nginx access log; not yet enforced, C-2).
- Phase 3: `operations.md` section 2 (the memory limit of the backend; access to the Docker socket reads every secret), section 2.1 (the append-only protection does not stop forged inserts) and section 3 (HTTPS proxy requirements, forwarded headers, the 1 MB body limit enforced only by nginx, `index.html` always revalidated); `api-design.md` Request ID (refused requests write no audit entries); `architecture.md` section 13 (no body limit in the backend); part c of this document (409 responses repeat the administrator's own input).

Backlog decision texts D2, D7, D10, D15, D18 and D19 were corrected in `docs/backlog.md` by the AUD-15 review (2026-12-26): D18 (the code never logs emails), D7 (advisory lock `pg_advisory_xact_lock(5001)`), D2 and D10 (`tokens_valid_from`), D15 (per-IP limiting not configured), D19 (OIDC note). SEC-09 is Ready, with B-5 merged into it.

Open documentation items: the P2 text and the `InterviewReportResponse` Javadoc should state that evidence and general feedback are in the report; `api-design.md` section 5.10 and B8 on unaudited technical-admin catalogue reads.
