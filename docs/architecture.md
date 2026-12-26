# TechGauge – Software Architecture

**Document status:** Initial version 1.0  
**Architecture style:** Modular Monolith  
**Backend:** Java 25, Spring Boot, Gradle  
**Frontend:** React, TypeScript, Vite  
**Database:** PostgreSQL

---

## 1. Architectural Overview

TechGauge is designed as a modular monolithic application.

The backend is a single deployable Spring Boot application containing multiple business modules.

The frontend is a separate React application communicating with the backend through REST APIs.

PostgreSQL is the primary persistence layer.

The architecture prioritizes:
- Simplicity.
- Maintainability.
- Clear business boundaries.
- Testability.
- Security.
- Future extensibility.

Microservices are not part of the initial architecture.

## 2. High-Level Architecture

```text
                   USERS
                     |
                     v
             React Application
             React + TypeScript
                     |
                 HTTPS/REST
                     |
                     v
          Spring Boot Application
              Modular Monolith
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
   Question      Interview      Evaluation
    Module        Module          Module
       |             |             |
       +-------------+-------------+
                     |
                     v
              Shared Infrastructure
          Security / Persistence / Audit
                     |
                     v
                PostgreSQL
```

The application should be independently testable at module level while remaining a single deployable backend.

## 3. Technology Stack

### Backend

| Technology | Responsibility |
|---|---|
| Java 25 | Programming language |
| Spring Boot | Application framework |
| Gradle | Build and dependency management |
| Spring Web | REST APIs |
| Spring Data JPA | Persistence |
| Hibernate | ORM |
| Spring Security | Authentication and authorization |
| Bean Validation | Input validation |
| PostgreSQL | Relational database |
| Liquibase | Database migrations |
| Spring Boot Actuator | Health and operational endpoints |
| OpenAPI | API documentation |

### Frontend

| Technology | Responsibility |
|---|---|
| React | UI framework |
| TypeScript | Static typing |
| Vite | Development server and build |
| React Hooks | Component state and lifecycle |
| React Router (8.x, declarative mode) | Routing and route guards (approved 2026-12-19, FRN-01) |
| CSS modules | Component styles, built into Vite. Shared design settings (colours, spacing, corners, shadows) are CSS variables in `index.css` |
| Inter (`@fontsource-variable/inter`, OFL-1.1) | The interface font, served with the app; no request to an outside server (approved 2026-12-20, Step 16) |
| Vitest, React Testing Library, `user-event`, `jest-dom` | Frontend tests |

Additional frontend libraries should be introduced only when a concrete requirement justifies them. Decided against for now (FRN-01, 2026-12-19): a server-state library (TanStack Query), a form library, a component library, generated API types and MSW; each has a revisit point in `backlog.md` (FRN section).

### Testing

| Technology | Responsibility |
|---|---|
| JUnit 5 | Backend unit tests |
| Mockito | Mocking |
| Spring Boot Test | Application integration tests |
| Testcontainers | Database integration tests |
| Vitest | Frontend unit tests |
| React Testing Library | Component tests |

### Infrastructure

- Docker for local and deployed containerization: a backend image (`eclipse-temurin` JRE) and a frontend image (nginx), Step 53.
- Git for version control.
- CI/CD pipeline to be defined according to deployment environment.

## 4. Backend Architecture

Use feature-based packaging.

Expected structure:

```text
backend/
└── src/main/java/com/lean/techgauge/
    |
    ├── TechGaugeApplication.java
    |
    ├── common/
    |
    ├── config/
    |
    ├── security/
    |
    ├── user/
    |
    ├── candidate/
    |
    ├── engineeringrole/
    |
    ├── seniority/
    |
    ├── competency/
    |
    ├── questionbank/
    |
    ├── template/
    |
    ├── interview/
    |
    ├── evaluation/
    |
    ├── reporting/
    |
    └── audit/
```

Each business module should encapsulate its own implementation.

A typical module may contain:

```text
competency/
├── controller/
├── service/
├── repository/
├── entity/
├── dto/
└── mapper/
```

This is an illustrative internal structure, not a requirement that every module must contain every folder.

Small modules use one flat package instead, so that entities, repositories and services can be package-private and the compiler enforces module boundaries. Other modules may only use the public contracts of a module.

The `common` package contains only shared API infrastructure: error handling, pagination, search, text validation rules and shared request types. It must not contain business logic.

### 4.1 Presentation Layer

Responsibilities:
- REST endpoints.
- Request parsing.
- Input validation.
- Response mapping.
- HTTP status handling.

Controllers should remain thin.

They must not contain business calculations or complex workflows.

### 4.2 Application and Business Layer

Responsibilities:
- Business rules.
- Use-case orchestration.
- Transaction boundaries.
- Authorization checks where appropriate.
- Coordination between domain objects and persistence.

Business logic must not be implemented in controllers.

### 4.3 Persistence Layer

Responsibilities:
- Repository interfaces.
- Database queries.
- Entity persistence.
- Query optimization.

Avoid leaking persistence concerns into the API layer.

### 4.4 DTOs and Mapping

Use separate request and response DTOs.

Do not expose JPA entities directly through REST endpoints.

Use explicit mapping between persistence models and API contracts.

## 5. Business Module Responsibilities

### User Module
- User profile.
- User status.
- Application roles.
- User management.

### Security Module
- Authentication integration.
- Authorization.
- Security configuration.
- Current user context.

### Candidate Module
- Candidate profile.
- Recruitment status.
- Candidate history.
- Candidate data management.

### Engineering Role Module
- Engineering roles (technical positions being assessed). Application roles used for permissions belong to the User Module.
- Role requirements.
- Role-to-competency associations.

### Seniority Module
- Seniority level definitions, reused by engineering roles, questions and templates.

### Competency Module
- Competency definitions.
- Categories.
- Proficiency expectations.
- Competency evaluation criteria.

### Question Bank Module
- Question CRUD.
- Question lifecycle.
- Question search.
- Question versioning.
- Expected answers and rubrics.

### Template Module
- Interview templates (one engineering role each; no published versions, because interviews keep their own copy).
- Template configuration.
- Competency weights.
- Question selection.
- Mandatory thresholds.

### Interview Module
- Interview creation.
- Scheduling.
- Interviewer assignment.
- Interview lifecycle.
- Question snapshots.

### Evaluation Module
- Individual evaluations.
- Scores.
- Feedback.
- Scoring calculations.
- Recommendations.

### Reporting Module
- Candidate reports.
- Interview summaries.
- Score presentation.
- PDF generation.

### Audit Module
- Audit events.
- Actor identification.
- Entity references.
- Change history.

Implemented in Step 48 (AUD A1-A10): `AuditTrail.record(actorId, action, entityId, details)` writes an entry in the caller's transaction (propagation `MANDATORY`, so a change cannot be saved without its entry); `AuditAction` names each operation and the kind of record it concerns (`AuditEntity`); `AuditDetails` builds the details from IDs, codes and the names of changed fields. The module depends only on `common`; the modules whose changes are audited depend on it. The request ID (`RequestId`, `RequestIdFilter`) lives in `common`. Step 49 added the catalogue modules (seniority, competency, engineering role, question bank, template) and the interviewer workspace's reads; replaced lists are recorded with `AuditDetails.listChanges` (IDs added, removed and changed, and whether they were reordered). Step 50 (AUD N1-N10) added reading the log, for technical administrators only (`AuditLogController`, `AuditLogService`, read-only). To name an entry's actor without depending on `user`, which itself depends on `audit` to record its changes, the module declares the interface `AuditActors` and `user` implements it (`UserAuditActors`, the first and last name only): the dependency still goes one way. The entries' records are shown by type and ID, not by name, so the module needs no other module.

## 6. Module Boundaries and Dependencies

Modules should have clear responsibilities.

Expected dependency direction:

```text
REST Controllers
       |
       v
Application Services
       |
       v
Domain / Business Logic
       |
       v
Repositories
       |
       v
PostgreSQL
```

Cross-module communication should use clearly defined service interfaces or application-level contracts.

Avoid:
- Circular module dependencies. For example, the authorization annotations and `CurrentUser` live in `common`, so that every module can use them while `security` depends on `user` only.
- Accessing another module's repositories directly.
- Sharing mutable internal entities between modules.
- Putting all business logic into a common utility package.

Agreed dependencies: `engineeringrole` depends on `competency` and `seniority`, which do not depend on it or on each other. `questionbank` depends on `competency` and `seniority`. `template` depends on `engineeringrole`, `seniority`, `competency` and `questionbank` through their public lookups (`EngineeringRoleLookup`, `SeniorityLevelLookup`, `CompetencyLookup`, `QuestionLookup`, which never exposes question content); nothing depends on `template` yet.

The remaining module dependency graph should be refined during implementation.

## 7. Frontend Architecture

The frontend is organized by business features (decided 2026-12-19, FRN-01 D11 in `backlog.md`).

```text
frontend/src/
├── main.tsx
├── app/                    # App, routes, route guards (RequireAuth, RequireRole), layout and navigation,
│                           # error boundary, home, 403 and 404 pages
├── shared/
│   ├── api/                # fetch wrapper, problem details, pagination, select options, in-memory token, refresh
│   ├── components/         # LoadingState, ErrorState, EmptyState, Pagination, FormField (also TextAreaField,
│   │                       # SelectField, CheckboxGroupField), ConflictMessage, ConfirmDialog, PagedList, StatusFeedback,
│   │                       # LiveStatus, StatusBadge (also ActiveBadge), DateTime
│   ├── hooks/              # data loading (useAsync), list parameters in the address (useListParams), IDs in the
│   │                       # address (useIdParam),
│   │                       # status changes (useStatusChange), one-time messages (useNavigationNotice),
│   │                       # the warning before unsaved changes are lost (useUnsavedChangesWarning),
│   │                       # ordered lists edited in place: move, add, remove, focus, announcements (useOrderedList)
│   ├── format/             # dates in the browser's language and time zone
│   ├── styles/             # CSS shared by the list, details and form pages and by the list editors
│   ├── domain/             # reference values used by several features (competency categories; the draft,
│   │                       # active and archived lifecycle of questions and templates; question types and
│   │                       # difficulties)
│   └── config.ts           # API base path (/api/v1), page size
├── features/
│   ├── auth/               # login, logout, password change, current user, open tabs kept in step (tabSync)
│   ├── seniority/
│   ├── competency/
│   ├── engineeringrole/
│   ├── questionbank/
│   ├── template/
│   ├── audit/              # the audit log for technical administrators (Step 51)
│   └── user/
│       (each: api.ts, types.ts, hooks, components/, pages/, tests next to the code)
└── test/                   # test setup, render helpers, fetch stubs
```

Rules:

- Feature folders are named after the backend modules. Features import from `shared` and from `auth` (the current user) only, never from each other. `shared` never imports from features; the layout and navigation, which need the current user, are in `app/`.
- When a page shows data of another feature, the page takes a render prop (for example `CompetencyDetailsPage`'s `renderRelated`, a function of the competency's ID) and `app/AppRoutes.tsx` passes a component of the other feature (`questionbank/components/CompetencyQuestions`), keyed by the ID. Only the app layer knows both features (Step 18, 2026-12-20). If such connections grow in number, they move from `AppRoutes.tsx` to their own file in `app/`.
- API calls live in each feature's `api.ts` and use the shared client; components never call `fetch` directly.
- API types are written by hand per feature and match the backend DTOs.
- The access token is kept in memory only. The refresh token is an `HttpOnly` cookie that the frontend cannot read.
- Open tabs of the browser are kept in step with logins and logouts through the `BroadcastChannel` `techgauge-auth` (FRN-05). The messages are only the event names `logged-in`, `logged-out` and `login-ended`, never tokens or user data; a tab that receives one logs out locally or refreshes its login once.
- Route guards only shape the UI; the backend enforces all access.
- Admin screens are pages with their own addresses (`/<area>`, `/<area>/new`, `/<area>/:id`, `/<area>/:id/edit`); dialogs are used only to confirm deactivations. Lists that are saved as a whole (a role's or template's competencies, a template's questions) are edited on their own pages (`/<area>/:id/competencies`, `/<area>/:id/questions`), keyed by the version like the edit forms. Only a 409 with the stale-version problem type offers "Load the latest version"; edit forms are keyed by the version, so reloading starts them again with the new values.
- Business logic stays out of presentation components.

## 8. API Communication

The frontend communicates with the backend through REST APIs.

Initial local development addresses:

- Frontend: http://localhost:5173
- Backend: http://localhost:8080

Use a centralized API client.

Do not hardcode backend URLs throughout components.

The frontend uses relative URLs under `/api/v1`. In development the Vite proxy forwards `/api` to the backend, so the frontend and the API share one origin (no CORS) and the refresh token cookie works.

All API operations must handle:
- Loading states.
- Successful responses.
- Validation errors.
- Authorization failures.
- Unexpected server errors.

API contracts should be documented using OpenAPI.

## 9. Database Architecture

PostgreSQL is the primary relational database.

Spring Data JPA and Hibernate provide ORM capabilities.

Liquibase is responsible for all schema changes.

Rules:
- Use versioned migration files.
- Do not use Hibernate schema auto-update.
- Use `ddl-auto=validate`.
- Add database constraints for important business invariants.
- Use indexes for frequently queried fields.
- Use numeric `bigint` identity identifiers (decided 2026-12-20; see `CLAUDE.md` §6).
- Use transactions for multi-step business operations.

The database model must preserve historical interview snapshots.

## 10. Security Architecture

Use Spring Security.

Authentication approach (decided 2026-12-18): TechGauge manages its own accounts. Users log in with email and password, and the backend issues a short-lived JWT access token and a rotated refresh token. There is no external identity provider; company SSO can replace the password login later without changing roles or authorization checks. Details: `backlog.md`, SEC section (D1-D19).

The application must distinguish authentication from authorization.

Authentication answers: Who is the user?

Authorization answers: What can the user do?

Use backend-enforced role and resource-based authorization.

Sensitive data includes:
- Candidate personal information.
- Expected technical answers.
- Interviewer notes.
- Evaluation details.

Do not rely exclusively on frontend restrictions.

Implementation notes (security review, part a):
- Per-account lockout: repeated failed logins lock the account for a period (5 failures per 15 minutes); there is no per-IP limit (finding F1, decision deferred to the production environment).
- The refresh token is stored only as a hash and sent in a cookie that is `HttpOnly`, `SameSite=Strict`, `Secure` (off in the local profile) and scoped to the path `/api/v1/auth/`.
- On every request the user's roles and active state are reloaded from the database; the roles claim in the access token is not used for authorization.

Use HTTPS in deployed environments and secure secret management.

## 11. Historical Data and Versioning

Question bank content and interview templates are reusable and changeable.

Interviews are historical business records.

Therefore, creating an interview must capture the exact content and configuration used at creation time.

Snapshots should include:
- Question text.
- Expected answer.
- Rubric.
- Question type.
- Competency association.
- Competency weight.
- Mandatory threshold.
- Relevant template information.

The interview must not depend on mutable question bank content for historical evaluation.

## 12. Transaction Management

Transactions should be managed at the application/service layer.

Examples:
- Creating an interview and its question snapshots.
- Assigning interviewers.
- Submitting an evaluation.
- Updating related business records.

Avoid unnecessarily large transactions.

## 13. Observability and Operations

Use Spring Boot Actuator for health and operational endpoints.

Since Step 52 (AUD U5, U6) Actuator exposes health only, without login and without details or components: `/actuator/health`, `/actuator/health/liveness` (the application itself) and `/actuator/health/readiness` (`readinessState` and `db`). Without its database the application is alive but not ready (503), so an orchestrator stops sending it requests instead of restarting it.

Logging should:
- Use structured, meaningful messages.
- Include correlation information where practical. Since Step 48 every log line carries the request's ID (`logging.pattern.level`, from the logging context set by `RequestIdFilter`), which is also returned in `X-Request-Id` and stored with audit entries.
- Avoid logging passwords, tokens or confidential candidate data.
- Include sufficient context for troubleshooting.

Logging policy (Step 52, AUD U1-U4):
- Allowed in log lines: IDs, codes, counts and the request ID. Never: names, email addresses, phone numbers, notes, feedback, reasons, passwords, tokens or question content. Our own exceptions' messages follow the same rule (CAN C5).
- A write the database refuses: `ApiExceptionHandler` logs the SQL state and the constraint's name only, without the message or the stack trace, because PostgreSQL's message names the refused values (for a check constraint, the whole row). A duplicate returned as 409 is not logged. Hibernate's own line for such errors is off (`logging.level.org.hibernate.orm.jdbc.error=OFF`; the category of `SqlExceptionHelper` in Hibernate 7).
- Other unexpected errors keep their stack trace, which troubleshooting needs; messages of other libraries cannot be fully controlled. Other database errors (a failed commit, a serialization failure, a JPA system error) therefore still log the database's message; none is known to contain personal data.
- Known limits: the constraint's name comes from Hibernate, so a refused write that does not pass through Hibernate (for example from `JdbcTemplate`, unused in the main code today) logs `constraint null`; the PostgreSQL driver could name it, if such a path appears. The Hibernate category is off everywhere, also for connection errors and outside requests (startup, scheduled jobs); in requests our handler logs those with the stack trace, and outside requests whoever calls (for example Spring's scheduler) logs the exception.
- The database server's own log can still contain refused values; that is a matter for its configuration in operation (Step 57).
- Failed logins stay at INFO with the user's ID (an unknown email without the address).
- The policy also applies to the nginx access log, which today logs `$request` and `$http_referer` (search terms with names and emails). It is not yet enforced there (security review C-2, follow-up ticket).

The backend has no request body limit of its own; nginx enforces 1 MB (security review D-3, F-8).

Metrics and distributed tracing can be added when deployment and operational requirements are known.

## 14. Deployment Architecture

Initial development uses local processes:

- React development server.
- Spring Boot application.
- Local PostgreSQL database.

Docker should be used to make local database setup and later deployment reproducible.

Since Step 53 (AUD-12) the application is packaged as two images (`docs/operations.md`):

```text
  users --HTTPS--> environment's proxy / load balancer --HTTP--> frontend (nginx)
                                                                  |  static files, security headers
                                                                  |  /api/ --> TECHGAUGE_BACKEND_URL (Spring Boot, no profile)
                                                                  |                |
                                                                  |                v
                                                                  |            PostgreSQL
  orchestrator --> backend:8080/actuator/health/{liveness,readiness}
```

- The frontend's nginx serves the built application (every unknown path is `index.html`) and forwards `/api/` to the backend, as the Vite proxy does in development; so the browser sees one origin and no CORS is needed (D14). It does not forward `/actuator`.
- The backend has no settings per environment in its image: the database, the token key and the first administrator come from environment variables. Without a profile it is safe by default; the `local` profile is for development only.
- HTTPS is ended in front of nginx; the backend trusts no forwarded headers.
- `compose.production.yaml` runs the images with their own PostgreSQL to try a release locally.

The production environment (orchestrator, HTTPS, database service, backups) is not yet defined.

Do not introduce Kubernetes, message brokers, Redis or distributed infrastructure into the MVP without a demonstrated requirement.

## 15. Architectural Decisions

| Decision | Current direction |
|---|---|
| Architecture | Modular monolith |
| Backend | Spring Boot |
| Frontend | React + TypeScript |
| Database | PostgreSQL |
| ORM | Spring Data JPA |
| Migrations | Liquibase |
| API | REST |
| Authentication | Own accounts with JWT access tokens (HS256, 15 minutes) and rotated refresh tokens (8 hours, `HttpOnly` cookie), decided 2026-12-18 and implemented in Steps 5 and 6. Stateless; every endpoint except health, login, refresh, logout (and local API docs) requires a token |
| Testing | Unit + integration + frontend tests |
| Deployment | Docker images for the backend and the frontend (nginx), Step 53; the environment is still open |
| Messaging | Not required initially |
| Caching | Not required initially |
| AI integration | Future phase |

## 16. Open Architecture Decisions

- UI component library (none for now; revisit for complex widgets). The visual design is plain CSS: shared settings in `index.css`, a sidebar layout and status badges (Step 16).
- Exact API versioning strategy.
- Deployment environment.
- File and CV storage strategy.
- Email notification provider.
- PDF generation approach.
- Backup and disaster recovery requirements.

These decisions should be made when the relevant functionality is designed.