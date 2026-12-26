# TechGauge – REST API Design

**Document status:** Initial version 1.0  
**API style:** REST  
**Backend:** Spring Boot  
**API documentation:** OpenAPI

---

## 1. API Design Principles

TechGauge exposes backend functionality through REST APIs.

The API should:
- Follow REST conventions.
- Use resource-oriented URLs.
- Use appropriate HTTP methods and status codes.
- Validate incoming requests.
- Return consistent response structures.
- Support pagination and filtering.
- Enforce authorization on the backend.
- Avoid exposing internal JPA entities.
- Be documented using OpenAPI.

The frontend must communicate with the backend through API contracts rather than directly accessing database or business-layer implementation details.

## 2. Base URL and Versioning

Initial local backend URL:

```text
http://localhost:8080
```

API prefix:

```text
/api/v1
```

Example:

```text
GET http://localhost:8080/api/v1/competencies
```

All business APIs should use the `/api/v1` prefix.

Versioning strategy:
- Introduce a new API version when backward-incompatible changes are required.
- Prefer backward-compatible extensions within an existing version.
- Avoid unnecessary versioning for every small change.

## 3. API Response Conventions

Use consistent response structures.

### Successful response

For a resource:

```json
{
  "id": "b8f0b72e-9e28-4b0f-9ad0-20bc35c82b47",
  "name": "Java and JVM",
  "description": "Core Java and JVM knowledge"
}
```

For collections, return a paginated structure:

```json
{
  "content": [
    {
      "id": "b8f0b72e-9e28-4b0f-9ad0-20bc35c82b47",
      "name": "Java and JVM"
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 1,
  "totalPages": 1
}
```

The exact pagination response format should be standardized across the application.

### Error response

Use a consistent error structure, preferably aligned with RFC 9457 Problem Details.

Example:

```json
{
  "type": "about:blank",
  "title": "Validation failed",
  "status": 400,
  "detail": "The request contains invalid data.",
  "instance": "/api/v1/competencies",
  "errors": [
    {
      "field": "name",
      "message": "Name is required"
    }
  ]
}
```

Do not expose stack traces, SQL statements or internal implementation details to clients.

Invalid query parameters and path variables (for example a malformed ID) use the same validation format, with the parameter name in `field`. So do JSON values of the wrong type, such as an unknown enum value, or numbers out of range, with the JSON field name in `field`. Such a value is reported on its own, without the other validation errors, because the request body cannot be read past it.

Names and descriptions are trimmed; codes are not and must match their pattern exactly. Names must contain visible characters and no control, invisible formatting (such as zero-width spaces) or unpaired surrogate characters. Descriptions may contain tabs and line breaks but no other control characters or unpaired surrogates. Required multi-line text, such as evaluation criteria, follows the description rules and must also contain visible characters. Search terms must not contain control characters or unpaired surrogates.

### Request ID

Every response carries an `X-Request-Id` header (Step 48, AUD A5). A request may send its own, for example from a proxy; it is kept only when it matches `[A-Za-z0-9._-]{1,64}`, otherwise a new UUID replaces it, so that callers cannot write text of their choice into the logs. The same ID is in every log line of the request and in the audit entries the request writes. Refused requests (401, 403) write no audit entries; their request ID is in the log lines and the response header only.

## 4. HTTP Method Conventions

| Method | Purpose |
|---|---|
| GET | Retrieve resource |
| POST | Create resource or execute a defined action |
| PUT | Replace resource |
| PATCH | Partially update resource |
| DELETE | Delete or deactivate resource according to business rules |

Use appropriate status codes:

| Status | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 204 | Successful request without response body |
| 400 | Invalid request |
| 401 | Unauthenticated |
| 403 | Authenticated but not authorized |
| 404 | Resource not found |
| 409 | Business conflict |
| 422 | Semantically invalid request, if adopted consistently |
| 500 | Unexpected server error |

## 5. Proposed API Modules and Endpoints

The endpoints below are proposed initial contracts. They should be refined before implementation.

### 5.1 Authentication and Current User

```text
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
POST   /api/v1/auth/logout
GET    /api/v1/me
PUT    /api/v1/me/password
```

Authentication decision (2026-12-18): TechGauge manages its own accounts. Implemented in Step 6 (decisions D9-D19 in `backlog.md`, SEC section). `GET /me/permissions` is dropped until resource-level permissions exist.

- Every other endpoint requires `Authorization: Bearer <access token>`. Missing, invalid, expired or revoked tokens get 401 ("Authentication is required."). The backend keeps no session and has no CSRF protection: another site cannot add the header.
- `POST /auth/login` (public) takes `email` and `password` and returns `accessToken`, `tokenType` (`Bearer`), `expiresIn` (900 seconds) and `user` (the current user). Every failure, also for unknown, deactivated or locked accounts, is 401 with "Invalid email or password.". Five consecutive failures lock the account for 15 minutes; a successful login or password change resets the count.
- The refresh token is never in a body. It is the cookie `techgauge_refresh`: `HttpOnly`, `SameSite=Strict`, `Path=/api/v1/auth`, `Secure` except in the local profile, valid for 8 hours from the login.
- `POST /auth/refresh` (public, uses the cookie) returns a new access token and replaces the cookie. Within 10 seconds of a replacement the old cookie still returns an access token, without a new cookie; later the whole login ends. Failures are 401 with "Your login has ended. Log in again." and clear the cookie.
- `POST /auth/logout` (public, uses the cookie) ends the login and clears the cookie; 204.
- `GET /me` returns `id`, `email`, `firstName`, `lastName`, `roles` and `mustChangePassword`. While `mustChangePassword` is true the token grants no roles: only `GET /me`, `PUT /me/password`, refresh and logout work.
- `PUT /me/password` takes `currentPassword` and `newPassword` (the user password rules; must differ from the current one). A wrong current password is 400 and counts as a failed login. Returns new tokens like the login and ends the user's other logins.
- Every request loads the user: deactivation, role changes and password resets apply at the next request. Deactivation, password changes and password resets end all earlier logins for good; reactivating a user does not bring them back.
- The login, refresh and logout endpoints ignore the `Authorization` header, so a client may send its expired access token along.

### 5.2 User Management

```text
GET    /api/v1/users
GET    /api/v1/users/{userId}
POST   /api/v1/users
PUT    /api/v1/users/{userId}
PUT    /api/v1/users/{userId}/roles
PATCH  /api/v1/users/{userId}/status
POST   /api/v1/users/{userId}/password-reset
```

Access: Technical Administrator only. Implemented in Step 5.

Rules:
- Users: `email` (printable ASCII, unique, stored in lowercase, at most 254 characters), `firstName` and `lastName` (at most 100 characters each), `roles` (one or more of HR, INTERVIEWER, TECHNICAL_ADMIN, HIRING_MANAGER; duplicates ignored).
- Passwords: 12 to 64 characters and at most 72 bytes in UTF-8 (the BCrypt limit), not blank and not the email address. Passwords set by an administrator (`temporaryPassword` on create and on password reset) are temporary: the user must change them. A password reset also ends a lockout.
- Responses never contain password data. They include `active`, `mustChangePassword` and `locked` (temporarily blocked after failed logins).
- `PUT /users/{id}` changes the email and names. `PUT /users/{id}/roles` replaces the roles. Every change requires the user's `version`.
- At least one active technical administrator must remain (409). Administrators cannot deactivate themselves or remove their own TECHNICAL_ADMIN role (409). These checks are serialized, so two concurrent changes cannot remove the last administrator.
- Users are deactivated, never deleted.
- The caller must be identified by a user ID (the principal name). Any other caller is refused with 403, so the rules about one's own account cannot be skipped.

List filters: `role`, `active` and `search` (full name or email). Sort fields: `lastName` (default), `email`, `createdAt`.

### 5.3 Engineering Roles

```text
GET    /api/v1/engineering-roles
GET    /api/v1/engineering-roles/{engineeringRoleId}
POST   /api/v1/engineering-roles
PUT    /api/v1/engineering-roles/{engineeringRoleId}
PATCH  /api/v1/engineering-roles/{engineeringRoleId}/status

PUT    /api/v1/engineering-roles/{engineeringRoleId}/competencies
```

Responsibilities:
- Manage technical roles.
- Configure seniority.
- Associate competencies.
- Configure role-level expectations.

The role details include its competencies. Replacing the competency set requires the current role version and increments it in the same transaction, so two updates based on the same version cannot both succeed.

Reads (list and details) are available to all application roles; writes are restricted to Technical Administrators. Responses never include competency evaluation criteria.

List filters: `active`, `seniorityLevelId` and `search` (name). Sort fields: `name` (default), `defaultDurationMinutes`, `createdAt`. The list does not include competencies.

Role responses contain `seniorityLevel` (`id`, `code`, `name`, `displayOrder`, `active`). Details also contain `totalWeight` and `competencies` in display order, each with `competency` (`id`, `name`, `category`, `active`), `weight`, `mandatory`, `minimumScore` and `expectedScore`. An `active: false` reference was deactivated after it was selected; it remains in use until it is replaced.

Rules:
- New roles start inactive. Activation returns 409 unless the competency weights total 100. A role can be activated while it still uses a seniority level or competencies that were deactivated after they were selected; the responses flag them with `active: false`.
- Names are unique among active roles, ignoring case: renaming an active role or activating a role so that two active roles would share a name returns 409.
- POST and PUT require an existing, active seniority level. A role may keep its current level after the level is deactivated.
- `PUT /competencies` takes `{"version": n, "competencies": [...]}` with at most 50 items; the list order becomes the display order. Each item has `competencyId`, `weight` (1–100), `mandatory`, and optional `minimumScore` and `expectedScore` (1–5). Rule violations return 400 with all invalid fields in list order, for example `competencies[2].minimumScore`: unknown, duplicate or newly selected inactive competencies; `minimumScore` on an optional competency; `expectedScore` below `minimumScore`; weights totalling more than 100, or not exactly 100 for an active role.
- PUT on the role replaces `name`, `description`, `seniorityLevelId` and `defaultDurationMinutes`; the status and the competency set have their own endpoints.

### 5.4 Seniority Levels

```text
GET    /api/v1/seniority-levels
GET    /api/v1/seniority-levels/{seniorityLevelId}
POST   /api/v1/seniority-levels
PUT    /api/v1/seniority-levels/{seniorityLevelId}
PATCH  /api/v1/seniority-levels/{seniorityLevelId}/status
```

Filters: `active` and `search` (name). Sort fields: `displayOrder` (default), `code`, `name`, `createdAt`.

PUT replaces the editable fields (`name`, `description`, `displayOrder`), so an omitted description is cleared. The code cannot change after creation; a `code` in the PUT body is ignored. Levels are deactivated, never deleted.

### 5.5 Competencies

```text
GET    /api/v1/competencies
GET    /api/v1/competencies/{competencyId}
POST   /api/v1/competencies
PUT    /api/v1/competencies/{competencyId}
PATCH  /api/v1/competencies/{competencyId}/status
```

Support filtering:

```text
GET /api/v1/competencies?category=BACKEND&active=true
```

Filters: `category`, `active` and `search` (name). Sort fields: `name` (default), `category`, `createdAt`.

Evaluation criteria are returned only by the details endpoint, which is restricted to Technical Administrators. The list is available to all application roles and never includes the evaluation criteria. Writes are restricted to Technical Administrators.

Names are unique among active competencies, ignoring case. Creating, renaming or reactivating a competency so that two active competencies would share a name returns 409. A deactivated competency's name can be reused.

PUT replaces the editable fields (`name`, `description`, `category`, `evaluationCriteria`), so an omitted description is cleared; fields that are not editable, such as `active`, are ignored. Competencies are deactivated, never deleted. Setting the status to its current value succeeds without changing the version.

### 5.6 Question Bank

```text
GET    /api/v1/questions
GET    /api/v1/questions/{questionId}
POST   /api/v1/questions
PUT    /api/v1/questions/{questionId}
PATCH  /api/v1/questions/{questionId}/status

GET    /api/v1/questions/{questionId}/versions
GET    /api/v1/questions/{questionId}/versions/{versionId}
POST   /api/v1/questions/{questionId}/versions
```

Example filters:

```text
GET /api/v1/questions
    ?competencyId={id}
    &seniorityLevelId={id}
    &difficulty=ADVANCED
    &type=SYSTEM_DESIGN
    &status=ACTIVE
    &page=0
    &size=20
```

Question creation and version updates must validate:
- Required content.
- Competency.
- Question type.
- Applicable seniority.
- Rubric structure.

Every endpoint is restricted to Technical Administrators (§8: the other roles have no default access; interviewers will see questions only through assigned interviews).

List filters: `competencyId`, `seniorityLevelId`, `type`, `difficulty`, `status`, `tag` (one tag, exact match, ignoring case; an empty value is ignored) and `search` (title). Sort fields: `title` (default), `createdAt`, `updatedAt`. The list never includes content (question text, expected answer, rubric).

Metadata and content:
- Metadata: `title`, `competencyId`, `type`, `difficulty`, `estimatedDurationMinutes` (1–120), `seniorityLevelIds` (1–20, no duplicates) and `tags` (at most 10, each at most 50 characters; words of letters and digits separated by single hyphens; stored in lowercase, duplicates ignored).
- Content: `questionText` (required), `expectedAnswer` (required), `rubric` with `score1` to `score5` (all required, one description per score of the 1–5 scale), `practicalScenario` (optional) and `followUpQuestions` (at most 10).

Operations:
- `POST /questions` takes the metadata and `content`, and creates a DRAFT question with content version 1.
- `PUT /questions/{id}` replaces the metadata (omitted tags are cleared) and requires the question's `version`. It never creates a content version, and a request without changes keeps the `version`.
- `POST /questions/{id}/versions` takes `{"version": n, "content": {...}}`, where `version` is the question's version. It adds the next content version, makes it current, increments the question's version and returns 201 with the question details and the new version's `Location`.
- `PATCH /questions/{id}/status` takes `{"status": "ACTIVE", "version": n}`. Allowed transitions: DRAFT → ACTIVE or ARCHIVED, ACTIVE → ARCHIVED, ARCHIVED → ACTIVE; others return 409. Setting the current status again succeeds without changing the version.
- Archived questions are read-only: `PUT` and `POST /versions` return 409 until the question is reactivated.
- `GET /questions/{id}` returns the metadata and the full current version (`currentVersion`). `GET /questions/{id}/versions` lists the versions without content, sorted by `versionNumber` (ascending by default; `direction=DESC` for newest first). `GET /questions/{id}/versions/{versionId}` returns one version's full content.
- Inactive competencies and seniority levels cannot be newly selected; existing selections remain, are shown with `active: false` and do not block activation.

### 5.7 Interview Templates

Implemented in Step 19 (decisions D1-D9 in `backlog.md`, TPL). Technical administrators only on every endpoint; HR read access to active templates comes with the interviews chapter.

```text
GET    /api/v1/interview-templates
GET    /api/v1/interview-templates/{templateId}
POST   /api/v1/interview-templates
PUT    /api/v1/interview-templates/{templateId}
PATCH  /api/v1/interview-templates/{templateId}/status
PUT    /api/v1/interview-templates/{templateId}/competencies
PUT    /api/v1/interview-templates/{templateId}/questions
```

- The list is paged; filters `engineeringRoleId`, `seniorityLevelId` (the seniority level of the template's role), `status` (`DRAFT`, `ACTIVE`, `ARCHIVED`) and `search` (name); sort by `name` (default), `durationMinutes`, `createdAt` or `updatedAt`. Items carry the role, its seniority level and the numbers of competencies and questions.
- `POST` creates a draft for an active role, with the role's active competencies copied (weight, mandatory, minimum score) and, without `durationMinutes`, the role's default duration.
- `PUT /{templateId}` changes the name, description, role and duration (15-480 minutes). The two `PUT` replacements send the complete, ordered list. Every change requires the template's `version` and increments it.
- Competencies: weights 1-100, total at most 100; `minimumScore` 1-5 only for mandatory competencies; at most 50.
- Questions: at most 50, each once, with an optional `allocatedDurationMinutes` (1-120). Each records the exact question version: a new question must be active and belong to one of the template's competencies, and gets its current version; a question already in the template keeps its version unless `questionVersionId` names the current version (the update to the newest version).
- Status: DRAFT → ACTIVE or ARCHIVED, ACTIVE → ARCHIVED, ARCHIVED → ACTIVE. Activation requires an active role, weights totalling 100, at least one question, a question for every competency and every question in one of the competencies; an active template must keep meeting the rules about its content. Archived templates are read-only (409).
- Details list the competencies with their question counts, and the questions with their metadata, selected and current version numbers, the current version's ID (`currentQuestionVersionId`, to send as `questionVersionId` to take the newest version) and flags (`newerVersionAvailable`, `status`, `competencyInTemplate`), never the questions' content. `activationIssues` lists what would prevent activation.
- Templates have no published versions: interviews will keep their own copy of the template, questions, expected answers, rubrics, weights and thresholds when they are created, so changing a template never changes them.

### 5.8 Candidate Management

```text
GET    /api/v1/candidates
GET    /api/v1/candidates/{candidateId}
POST   /api/v1/candidates
PUT    /api/v1/candidates/{candidateId}
POST   /api/v1/candidates/{candidateId}/applications
PUT    /api/v1/candidates/{candidateId}/applications/{applicationId}
PATCH  /api/v1/candidates/{candidateId}/applications/{applicationId}/status
```

Implemented in Step 23 (CAN decisions C1-C9 in `backlog.md`).

- HR only (`@HrOnly`); a user with HR among other roles has access. Hiring managers and interviewers get access limited to their interviews with the interview and reporting chapters. A candidate's interviews are listed with `GET /interviews?candidateId=` (§5.9).
- The list is paged; `search` matches the name or email (ignoring case); `engineeringRoleId` and `applicationStatus` keep candidates with an application that matches both; sort by `fullName` (default), `email`, `createdAt` or `updatedAt`. Items carry the name, email and applications (role and status) only: no phone, profile reference or internal notes.
- Candidates: `fullName` (required, 200), `email` (required, 254, ASCII, stored in lowercase, unique), `phone` (optional, 40: digits, spaces and `+ ( ) . / -`), `profileReference` (optional, 500), `internalNotes` (optional, 4000). `PUT` clears omitted optional fields. A duplicate email is refused (409) without repeating the address.
- Applications: `engineeringRoleId` (an active role; a role deactivated later is kept and flagged by `engineeringRole.active`), `recruitmentReference` (optional, 100), `appliedOn` (defaults to today when adding; from 2000-01-01 to at most one day ahead, for time zones; the screens offer dates up to the browser's today, or the saved date when it is later). A new application is `NEW`; a candidate has at most one open application per role (409). The role can change only while the application is `NEW`; closed applications cannot be changed (409).
- Status: `NEW` → `IN_PROCESS`, `ON_HOLD`, `REJECTED` or `WITHDRAWN`; `IN_PROCESS` → `ON_HOLD`, `HIRED`, `REJECTED` or `WITHDRAWN`; `ON_HOLD` → `IN_PROCESS`, `REJECTED` or `WITHDRAWN`. `HIRED`, `REJECTED` and `WITHDRAWN` are final: a new attempt is a new application. Setting the current status again changes nothing.
- Applications are part of the candidate: every application request sends the candidate's `version`, which is checked and incremented, and returns the whole candidate (200).
- Personal data never appears in error messages or application logs; request objects leave it out of their `toString`.

### 5.9 Interview Management

```text
GET    /api/v1/interviews
GET    /api/v1/interviews/{interviewId}
POST   /api/v1/interviews
PUT    /api/v1/interviews/{interviewId}
PUT    /api/v1/interviews/{interviewId}/interviewers
PUT    /api/v1/interviews/{interviewId}/hiring-managers
PATCH  /api/v1/interviews/{interviewId}/status

GET    /api/v1/interviews/interviewer-options
GET    /api/v1/interviews/hiring-manager-options
GET    /api/v1/interviews/template-options?applicationId={applicationId}
```

Implemented in Step 27 (INT decisions I1-I10 in `backlog.md`).

- HR only (`@HrOnly`); a user with HR among other roles has access. Assigned interviewers use the interviewer workspace (§5.10); hiring managers with reporting. Technical administrators have no access.
- No response contains question texts, expected answers, rubrics, practical scenarios or follow-up questions: HR sees the competencies and the questions' title, type, difficulty and minutes only, read through a view that does not load the content. The separate `/questions` and `/competencies` endpoints of the first draft are part of the details.
- Create: `candidateApplicationId` (an application that is `NEW` or `IN_PROCESS`; on hold or closed: 409), `interviewTemplateId` (an active template of the application's role: 400 otherwise), optional `scheduledAt` (an instant with a time zone offset, in the future), optional `durationMinutes` (15-480, default the template's), optional `interviewerIds` (at most 5, each once, active users with the INTERVIEWER role). A new interview is a `DRAFT`. The application's status is not changed. An application can have several interviews, also from the same template (for example after a cancellation).
- Creation is one transaction: it locks the application's candidate and the template for share, copies the template's competencies (weights, mandatory, minimum scores, with the competency's name and category) and questions (the content of the exact question version the template names, with the question's title, type, difficulty and estimated duration), and writes the interviewers. A failure in any part writes nothing. A template whose question has moved out of its competencies is refused (409) until a technical administrator updates it. The copy is never changed afterwards: later changes to the template, the question bank or the competencies do not change the interview.
- `PUT` (draft or scheduled only): `scheduledAt` and `durationMinutes`. A scheduled interview keeps a time; a time that is set or changed must be in the future (an unchanged time may have passed). Rescheduling and changing the interviewers do not check the application, so HR can keep arranging an interview while the application is on hold; scheduling and starting do.
- `PUT /interviewers` (draft or scheduled only): the complete list. Newly assigned users must be active interviewers; users who stay assigned are kept even if they no longer are, and are flagged by `available: false`. A scheduled interview keeps at least one interviewer. Users who stay keep their assignment time.
- Status: `DRAFT` → `SCHEDULED` or `CANCELLED`; `SCHEDULED` → `IN_PROGRESS` or `CANCELLED`; `IN_PROGRESS` → `COMPLETED` or `CANCELLED`; `COMPLETED` and `CANCELLED` are final. Scheduling needs a time in the future and at least one interviewer, all of them available. Scheduling and starting need the application to be `NEW` or `IN_PROCESS`. Setting the current status again changes nothing. All statuses are set by HR in this phase.
- The list is paged; filters `status`, `candidateId`, `interviewerUserId`, `from` (inclusive) and `to` (exclusive) on the scheduled time (with either, interviews without a time are left out); sort by `scheduledAt` (default; interviews without a time last in both directions), `createdAt` or `updatedAt`. Items carry the candidate's name, the role, the template's name and the interviewers. There is no search by candidate name: the candidate module owns the names, and HR filters by `candidateId` from the candidate's page.
- `PUT /hiring-managers` (Step 43, RPT P4, P5; any status but cancelled, 409 for a cancelled interview): the complete list of the hiring managers who read the interview's report, at most 5, each once. Newly assigned users must be active users with the HIRING_MANAGER role; users who stay assigned are kept even if they no longer are (`available: false`) and keep their assignment time. The list may be empty. `hiring-manager-options`: the active users with the HIRING_MANAGER role, by name. HR's details carry `hiringManagers` by name; the list does not.
- `interviewer-options`: the active users with the INTERVIEWER role, by name (ID, names, email). `template-options`: the active templates of the application's role, by name (ID, name, duration, version); this is HR's only read access to templates.
- Every change sends the interview's `version`, which is checked and incremented (stale: 409 `urn:techgauge:problem:stale-version`).

### 5.10 Interviewer Workspace

```text
GET /api/v1/interviews/assigned-to-me
GET /api/v1/interviews/{interviewId}/workspace
```

Implemented in Step 28 (INT decisions I11-I18 in `backlog.md`). Read-only.

- INTERVIEWER only (`@InterviewerOnly`); HR, technical administrators and hiring managers without the role get 403. The role alone gives no access to an interview: the caller must be one of its interviewers. An interview the caller is not assigned to is answered with 404, the same as an unknown ID, so that its existence is not revealed. Removing an interviewer ends their access at once. A user who has HR and INTERVIEWER sees here only the interviews they are assigned to.
- Interviewers see an interview once it is `SCHEDULED`, and while it is `IN_PROGRESS` or `COMPLETED`; drafts (still being arranged by HR) and cancelled interviews are left out of the list and answered with 404.
- Of the candidate, only the ID and full name are shown: no email, phone, profile reference, notes or application. Other interviewers are shown by name only.
- `assigned-to-me`: paged; optional `status` (`SCHEDULED`, `IN_PROGRESS` or `COMPLETED`; any other status: 400); sort by `scheduledAt` (default, soonest first) or `updatedAt`. Items carry the candidate's name, the role, the template's name, the time, the duration, the status and the interviewers' names; no competencies or questions.
- `workspace`: the interview (candidate's name, role, template's name and version at creation, time, duration, status, interviewers' names), the copied competencies in order (name, category, weight, mandatory, minimum score) and the copied questions in order with their full content: question and version IDs, version number, competency, title, type, difficulty, estimated and allocated minutes, text, expected answer, the five rubric levels (`rubric`, for the scores 1 to 5), practical scenario and follow-up questions. The content is the interview's own copy (§5.9), so later changes to the question bank or the template do not change it.
- Expected answers and rubrics are shown to assigned interviewers before and during the interview, so that they can prepare (`requirements.md` Workflow C). Interviewers change nothing in this phase; starting and completing an interview stay with HR. Since Step 49 every successful opening of the workspace writes an audit entry (`INTERVIEW_WORKSPACE_VIEWED`: the interviewer, the interview and the time, not the content; AUD-02); the list writes none. If the entry cannot be written, the workspace is not shown (500).

### 5.11 Evaluations

```text
POST   /api/v1/interviews/{interviewId}/evaluations
GET    /api/v1/interviews/{interviewId}/evaluations/mine
GET    /api/v1/evaluations/{evaluationId}
PUT    /api/v1/evaluations/{evaluationId}
POST   /api/v1/evaluations/{evaluationId}/submit
GET    /api/v1/interviews/{interviewId}/evaluations
```

Implemented (Step 33, INTERVIEWER only; decisions E1-E11 in `backlog.md` under EVA):
- `POST .../evaluations` starts the caller's evaluation as an empty draft (201 with `Location`). Only once per interviewer and interview (409), and only while the interview is in progress or completed (409 while scheduled).
- `GET .../evaluations/mine` returns the caller's evaluation of the interview, or 204 No Content when it is not started.
- `GET /evaluations/{id}` returns the caller's own evaluation; another interviewer's is 404.
- `PUT /evaluations/{id}` replaces the whole draft: `recommendation` (STRONG_YES, YES, MIXED, NO, STRONG_NO), `generalFeedback` (4000), `strengths` (2000), `weaknesses` (2000), `scores` (at most 50 of `competencyId`, `score` 1-5, `evidence` 2000; each competency of the interview at most once; since Step 41 a `score` only for a competency without questions in the interview, 400 on `scores[i].score` otherwise, as the others are calculated), `questions` (Step 39, EVA-09: at most 50 of `questionId`, `score` 1-5, `notAsked`, `note` 2000; each question of the interview at most once; a question that was not asked has no score, 400 on `questions[i].score`; empty marks are dropped) and `version`. Every field but `version` may be left out; omitted ones are cleared and blank texts are stored as none. Saving the same content again keeps the version.
- `POST /evaluations/{id}/submit` with `version` submits the evaluation as last saved. It needs a score or "Not asked" for every question (since Step 41), a score for every competency, a recommendation and general feedback (409 naming what is missing) and makes the evaluation final: changing or submitting it again gives 409.
- An interview the caller may not see (a draft, a cancelled one, one they are not assigned to) gives 404, with its evaluation. Every change checks and increments the version (stale: 409).
- Responses list every competency of the interview in its order, with `score` and `evidence` null when none, and every question in the interview's order, with `score` and `note` null and `notAsked` false when not marked; `submittedAt` is null for a draft.
- Since Step 41 (D1-D10), the `score` of a competency with questions is calculated on every save: the mean of the scored questions of the competency, with two decimals (3.50), questions not asked left out, null without a scored question. Scores in responses have two decimals. Submitting calculates them again from the saved marks first, so that a draft saved before Step 41 with a score entered by hand for such a competency is not submitted with it. Submitted evaluations keep their stored scores. (Before Step 41, question marks were never scored.)

Implemented (Step 34, HR only; S1-S8 in `backlog.md` under EVA): `GET /interviews/{interviewId}/evaluations` returns, for any interview:
- `interviewers`: every assigned interviewer by name with `progress` (NOT_STARTED, IN_PROGRESS, SUBMITTED) and `submittedAt`. Drafts are never shown or scored.
- `evaluations`: the submitted ones in full, with the interviewer's own `overallScore` and, since Step 39, the `questions` with their marks (since Step 41 their scores give the competency scores).
- `competencies`: in the interview's order, the copied name, weight, mandatory flag and minimum score, each interviewer's `scores`, the mean `combinedScore`, `interviewersDisagree` (2 or more apart), `thresholdMet` (null without a threshold) and `interviewersBelowMinimum`.
- `overallScore` (from the unrounded means), `mandatoryThresholdsMet` (reported apart from the overall score), and `complete` (false while some interviewers have not submitted: the results are provisional). Scores have two decimals, half up; null without a submitted evaluation.
- Unknown interview: 404. Users without HR get 403, also when they interview for it; a user with both roles has HR's access. Decided 2026-12-26, not yet implemented (see `security-review.md`, C-1): when an HR user is also an assigned interviewer of the interview, this view and the report show no other interviewer's evaluation until that user has submitted their own. Recommendations are listed per evaluation and never combined; nothing here is a hiring decision.
- `thresholdMet` is checked on the exact mean: a mean just under the minimum is not met even when `combinedScore` displays as the minimum.

Submitted evaluations cannot be changed. Corrections, if introduced, must be auditable (deferred to the audit chapter).

### 5.12 Reports

```text
GET /api/v1/interviews/{interviewId}/report
GET /api/v1/reports
POST /api/v1/interviews/{interviewId}/hiring-decision
```

Implemented in Step 43 (RPT decisions P1-P9 in `backlog.md`).

- `GET /interviews/{id}/report` (`@HrOrHiringManager`): HR for any interview; a hiring manager only for the interviews they are assigned to (§5.9). Anyone else with the hiring manager role gets 404, also for an interview without a report, so that its existence is not revealed; interviewers and technical administrators get 403.
- Only a completed interview has a report; another status, cancelled included, gives 409 "The report is available once the interview is completed.".
- Content: the candidate's full name; the engineering role and its seniority level (current names); the template's name and version as copied; time and duration; every assigned interviewer with whether they submitted; `complete` (false while one has not: the results are provisional); the results as HR's view calculates them (§5.11: overall weighted score, each competency's weight, individual and combined scores, thresholds, who is below a minimum, disagreements); each submitted evaluation with its recommendation, texts, competency scores with evidence, overall score and question scores by number and title (`score`, `notAsked`). Never drafts, question notes, question texts, expected answers, rubrics or the candidate's contact details.
- Assembled on every read from the interview and its submitted evaluations; nothing is stored (`database-design.md` §11.2). The evaluation module hands its results to reporting without the question notes.
- A hiring manager who is deactivated, loses the role or is removed from the interview loses access on the next request: the caller's account and roles are loaded on every request.
- `GET /reports` (`@HiringManagerOnly`): the caller's completed interviews as a hiring manager, paged, sorted by `scheduledAt` only, newest first unless `direction=ASC`; each with the candidate, role, template, time, the number of interviewers and of submitted evaluations.
- Deferred: reports across an application's interviews or a candidate's applications, audit entries for reading a report (AUD). The PDF export is the browser's print dialog (Step 45), with no endpoint.

The final hiring decision (Step 46, RPT decisions H1-H10 in `backlog.md`):

- `POST /interviews/{id}/hiring-decision` (`@HiringManagerOnly`): `decision` (`HIRE` or `NO_HIRE`) and `reason` (required, at most 4000 characters, tabs and line breaks allowed, stored trimmed). 201 with `decision`, `reason`, `decidedBy` (`id`, `firstName`, `lastName`) and `decidedAt`. Only a hiring manager assigned to the interview: 404 for anyone else with the role and for an unknown interview; HR, interviewers and technical administrators get 403 (HR reads the decision but does not make it). A user with HR and hiring manager decides only when assigned.
- Only a completed interview: 409 "A hiring decision can be recorded once the interview is completed.". Provisional results (not every interviewer submitted) may be decided on.
- Final: a second decision, by the same or another hiring manager, gives 409 "A hiring decision has already been recorded for this interview.". The interview is locked for update while the decision is recorded, so two hiring managers deciding at once are served one after the other. It stays when the hiring manager is later removed from the interview or deactivated.
- It does not change the application's status, which HR still sets (HIRED, REJECTED).
- The report has `hiringDecision` (as above, or null) and `canRecordDecision` (true for an assigned hiring manager while none is recorded); `GET /reports` has `hiringDecision` (`HIRE`, `NO_HIRE` or null) on each row.

### 5.13 Audit

```text
GET /api/v1/audit-logs
GET /api/v1/audit-logs/{id}
```

Access should be restricted to authorized administrators.

Implemented in Step 50 (AUD-07, decisions N1-N10 in `backlog.md` under AUD); the entries are recorded since Steps 48 and 49 (see `database-design.md` §11.1 for the operations recorded).

- `@TechnicalAdminOnly`: 401 without a token, 403 for every other role. Read only: no endpoint changes or deletes an entry. Reading the log is not itself recorded.
- `GET /audit-logs`: paginated, newest first (`occurredAt`, the only sort field; `direction=ASC` for oldest first). Optional filters, combined: `actorUserId`, `action` and `entityType` (the codes of `AuditAction` and `AuditEntity`, listed in the OpenAPI description), `entityId` (only with `entityType`, since IDs repeat across tables), `from` (inclusive) and `to` (exclusive), as instants with a time zone offset. 400 for `to` not after `from`, `entityId` without `entityType`, an unknown code or a malformed time, and another sort field.
- `GET /audit-logs/{id}`: one entry; 404 "Audit entry {id} was not found.".
- An entry: `id`, `occurredAt`, `actor` (`id`, `firstName`, `lastName`; no email; null when the application itself acted, such as the first administrator created at startup; deactivated users are still named), `action`, `entityType`, `entityId`, `requestId` (null outside a request), `details` (a JSON object of IDs, codes and the names of changed fields, never values; null without details). The record an entry is about is given by type and ID only, not by name.
- A page takes at most three queries (the page, its count, the actors); one entry at most two.

## 6. Request and Response DTOs

Use dedicated DTOs.

Example:

```java
public record CreateCompetencyRequest(
    @NotBlank
    String name,

    @NotBlank
    String description,

    @NotNull
    CompetencyCategory category
) {}
```

Response:

```java
public record CompetencyResponse(
    Long id,
    String name,
    String description,
    String category,
    boolean active
) {}
```

Do not expose JPA entities directly.

Separate request and response models when their purposes differ.

Validate requests using Bean Validation.

## 7. Pagination, Sorting and Filtering

Collection endpoints should support pagination.

Recommended query parameters:

```text
page
size
sort
direction
```

Example:

```text
GET /api/v1/questions?page=0&size=20&sort=createdAt&direction=DESC
```

Use server-side filtering for potentially large datasets.

The default page size is 20 and the maximum is 100. Each endpoint accepts only its documented sort fields; other values return 400.

## 8. Authorization

Authorization must be enforced on the backend.

Initial authorization matrix:

| Resource | HR | Interviewer | Technical Admin | Hiring Manager |
|---|---|---|---|---|
| Candidates | Manage (HR only for now) | Assigned access only (with INT) | No default access | Authorized read (with INT and RPT) |
| Questions | No default access | Assigned questions | Manage | No default access |
| Competencies | Read as needed | Read as needed | Manage | Read as needed |
| Seniority levels | Read | Read | Manage | Read |
| Engineering roles | Read | Read | Manage | Read |
| Templates | Select/use | Read assigned template | Manage | Read as needed |
| Interviews | Manage, including assigning hiring managers | Assigned interviews | No default access | Only through the reports of assigned interviews (Step 43) |
| Evaluations | Reads the submitted evaluations in full, including question notes (never drafts) | Create own | No default access | Authorized read |
| Reports | Any interview's report (Step 43), with the hiring decision (Step 46) | No access (Step 43) | No access | The reports of the interviews they are assigned to (Step 43); records the final hiring decision of those interviews (Step 46) |
| Users | No default access | No default access | Manage | No default access |
| Audit log | No access | No access | Read (Step 50) | No access |

Public without login (Step 52, AUD U5, U6): `GET /actuator/health`, `/actuator/health/liveness` (the application itself) and `/actuator/health/readiness` (it can serve requests, including the database: 503 without it). Each answers with `status` only, never details or components, also to technical administrators. No other Actuator endpoint is exposed.

The matrix is implemented and checked by the security review (`security-review.md`, part b). Two rows are implemented more restrictively than the matrix says:
- Candidates: only HR reads candidate data; interviewers and hiring managers see a candidate's name only.
- Templates: only TECHNICAL_ADMIN reads templates; HR gets only the option list (id, name, duration, version), and interviewers and hiring managers have no template access (interviewers use the interview's snapshot).

A TECHNICAL_ADMIN is a fully trusted role: it can grant itself roles and reset any user's password. Both operations are audited (`USER_ROLES_CHANGED`, `USER_PASSWORD_RESET`), and the audit log is the compensating control (accepted, `security-review.md`, B-4).

Do not assume that every user with a role automatically has access to every record in that module.

## 9. Error Handling

Use centralized exception handling.

Suggested error categories:
- Validation errors.
- Authentication errors.
- Authorization errors.
- Resource not found.
- Business rule violations.
- Duplicate resources.
- Concurrency conflicts.
- Unexpected server errors.

Use consistent response formats.

Updates and status changes include the `version` the client last read. If the record has changed since, the API returns 409 with the problem `type` `urn:techgauge:problem:stale-version`, so that clients can offer to reload the record. Other conflicts (duplicates, business rules) have no `type` (RFC 9457: `about:blank`) and are explained by their `detail`.

Log technical details internally without exposing sensitive data.

## 10. API Documentation

Use OpenAPI to document:
- Endpoints.
- HTTP methods.
- Request DTOs.
- Response DTOs.
- Validation rules.
- Error responses.
- Security requirements.
- Query parameters.

The OpenAPI specification should be generated from the backend API implementation and kept consistent with actual behavior.

## 11. API Security Rules

- Require authentication for protected endpoints.
- Enforce authorization at the backend.
- Validate all incoming data.
- Avoid mass assignment.
- Protect sensitive response fields.
- Use appropriate CORS configuration.
- Avoid exposing internal error details.
- Never log authentication tokens or passwords.
- Use HTTPS in deployed environments.

## 12. Open API Decisions

- Final authentication and logout flow. Decided 2026-12-18 and implemented in Step 6 (§5.1).
- Exact pagination response format.
- Whether API versioning uses URL prefixes only.
- Whether evaluation corrections use PUT, PATCH or a separate revision endpoint.
- Whether reports require asynchronous generation.
- Whether interview creation supports idempotency keys.
- Whether candidate search requires additional filtering and privacy restrictions.

The endpoint list is a proposed contract, not a requirement to implement all endpoints at once.