# TechGauge – Product Requirements

**Document status:** Initial version 1.0  
**Product:** TechGauge  
**Purpose:** Internal technical interview management and candidate evaluation platform.

---

## 1. Product Overview

TechGauge is an internal platform designed to standardize and improve technical interview processes across software engineering roles.

The platform provides a centralized environment for defining technical competencies, maintaining interview questions, creating interview templates, managing candidates, conducting interviews and evaluating technical skills.

The main goal is to make technical interviews:
- Consistent across interviewers and teams.
- Structured around clearly defined competencies.
- Measurable through standardized evaluation criteria.
- Transparent and evidence-based.
- Easier to manage for HR and technical interviewers.

TechGauge is initially intended for internal company use.

## 2. Product Goals

The platform should:

1. Provide a centralized technical question bank.
2. Define competencies for different engineering roles and seniority levels.
3. Support reusable interview templates.
4. Allow HR to manage candidates and interview schedules.
5. Allow technical interviewers to conduct structured interviews.
6. Provide standardized evaluation rubrics.
7. Calculate competency and overall scores.
8. Generate structured candidate evaluation reports.
9. Preserve historical interview data and evaluation context.
10. Maintain appropriate access control and audit history.

## 3. User Roles and Permissions

The application supports the following roles.

### 3.1 HR

HR users manage the recruitment and interview process.

Responsibilities:
- Create and manage candidate records.
- Create interviews.
- Select interview templates.
- Schedule interviews.
- Assign interviewers.
- Monitor interview progress.
- View authorized interview results and reports.

HR users have no access to expected answers, evaluation rubrics or interview content. HR does read the interviewers' submitted evaluations, including their question notes; an interviewer's drafts are private to that interviewer.

### 3.2 Interviewer

Interviewers conduct technical interviews and evaluate candidates.

Responsibilities:
- View assigned interviews.
- Review interview questions and evaluation criteria.
- Record observations and evidence.
- Evaluate candidates against competencies.
- Submit individual assessments.
- Provide strengths, weaknesses and recommendations.

Interviewers should only access interviews to which they are assigned, unless additional permissions are granted.

### 3.3 Technical Administrator

Technical administrators maintain the technical assessment framework.

Responsibilities:
- Manage competencies.
- Manage engineering roles and seniority levels.
- Create and maintain questions.
- Define expected answers.
- Define evaluation rubrics.
- Create and maintain interview templates.
- Configure competency weights and thresholds.

### 3.4 Hiring Manager

Hiring managers review completed interview results and support final hiring decisions.

Responsibilities:
- View authorized candidate reports.
- Review competency scores.
- Review interviewer assessments where authorized.
- Compare candidates.
- Record or review hiring recommendations.

### 3.5 Permission Principles

Permissions must be enforced by the backend.

Frontend visibility alone is not sufficient authorization.

Access should follow the principle of least privilege. Users should only see information necessary for their responsibilities.

A user may have multiple roles if explicitly supported by the authorization model.

## 4. Main Functional Modules

### 4.1 User Management

The system must support:
- User accounts.
- User activation and deactivation.
- User role assignments.
- User profile information.
- Authentication integration.
- Audit history for important user-management operations.

Authentication (decided 2026-12-18): TechGauge manages its own accounts with email and password, and issues JWT access tokens and refresh tokens. User identity and roles are kept independent of the login, so that company SSO can replace the password login later.

### 4.2 Role and Seniority Management

A role represents a technical position being assessed.

Examples:
- Senior Java Developer.
- Senior Full-Stack Developer.
- Software Architect.
- Technical Lead.

A role should define:
- Name.
- Description.
- Expected seniority.
- Required competencies.
- Competency weights.
- Mandatory competency thresholds.
- Default interview duration.
- Active/inactive status.

Seniority levels should initially support configurable values such as:
- Junior.
- Mid-level.
- Senior.
- Lead.
- Architect.

The final seniority taxonomy should be configurable rather than hardcoded throughout the application.

### 4.3 Competency Management

Competencies represent technical or professional skills assessed during interviews.

Examples:
- Core Java and JVM.
- Spring Framework.
- Database Design.
- SQL and Query Optimization.
- Concurrency and Multithreading.
- Distributed Systems.
- Microservices Architecture.
- System Design.
- Cloud and DevOps.
- Security.
- Testing.
- Technical Leadership.
- Communication.

A competency should contain:
- Name.
- Description.
- Category.
- Expected proficiency by seniority.
- Evaluation criteria.
- Active/inactive status.

Competencies should be reusable across multiple roles and interview templates.

### 4.4 Question Bank Management

The question bank is the central repository of reusable technical interview questions.

A question should support:

- Title.
- Question text.
- Question type.
- Competency.
- Applicable seniority levels.
- Difficulty.
- Expected answer.
- Evaluation rubric.
- Follow-up questions.
- Practical scenarios.
- Tags.
- Estimated answering duration.
- Status.
- Version information.

Supported question types:
- Theoretical.
- Coding.
- System Design.
- Architecture Decision.
- Behavioral and Leadership.

The question bank should support:
- Creating questions.
- Editing questions.
- Activating and deactivating questions.
- Searching and filtering.
- Filtering by competency, role, seniority, difficulty and type.
- Reviewing question history.
- Reusing questions across templates.

Questions should have a controlled lifecycle, for example Draft, Active and Archived.

Historical interviews must retain the exact question content and evaluation criteria used when the interview was created.

### 4.5 Interview Template Management

Interview templates define reusable interview structures for specific roles and seniority levels.

A template should contain:
- Name.
- Description.
- Target role.
- Seniority.
- Expected duration.
- Selected competencies.
- Selected questions.
- Competency weights.
- Mandatory competencies.
- Minimum competency thresholds.
- Question ordering.

Example templates:

| Template | Duration | Purpose |
|---|---:|---|
| Technical Screening | 30 min | Initial technical assessment |
| Senior Developer | 60 min | Advanced technical assessment |
| Architecture Interview | 90 min | Architecture and system design |

Template administrators should be able to modify templates without changing historical interviews already created from them.

### 4.6 Candidate Management

HR should be able to:
- Create candidate records.
- Update candidate information.
- View candidate interview history.
- Associate candidates with recruitment processes.
- Track candidate status.

Candidate information may include:
- Full name.
- Email.
- Phone number (optional).
- Position applied for.
- Recruitment reference.
- CV or profile reference (optional).
- Internal notes with restricted access.
- Current recruitment status.

Candidate personal data must be protected according to applicable data-protection and retention requirements.

### 4.7 Interview Management

HR creates an interview using an existing template.

An interview should contain:
- Candidate.
- Target role.
- Selected template.
- Scheduled date and time.
- Interview duration.
- Assigned interviewers.
- Interview status.
- Question and rubric snapshots.
- Evaluation status.

Possible interview statuses:

- Draft.
- Scheduled.
- In Progress.
- Completed.
- Cancelled.

The system should support:
- Creating interviews.
- Assigning one or more interviewers.
- Rescheduling interviews.
- Cancelling interviews.
- Viewing interview details.
- Tracking completion.
- Preventing unauthorized changes to completed interviews.

**Historical snapshot requirement:**

When an interview is created, the system must preserve the version of the template, questions, expected answers, rubrics, competency weights and thresholds used at that moment.

Subsequent modifications to the question bank or template must not alter existing interviews.

### 4.8 Evaluation Management

Each assigned interviewer should be able to submit an individual assessment.

An evaluation should include:
- Interviewer.
- Interview.
- Competency.
- Score.
- Written feedback.
- Supporting observations.
- Strengths.
- Weaknesses.
- Recommendation.
- Submission timestamp.

Use a standardized score scale from 1 to 5.

Suggested interpretation:

| Score | Meaning |
|---:|---|
| 1 | Insufficient knowledge |
| 2 | Below expected level |
| 3 | Meets expected level |
| 4 | Above expected level |
| 5 | Excellent / expert level |

The final rubric descriptions should be configurable per competency and seniority.

The platform must:
- Support independent interviewer assessments.
- Preserve individual scores.
- Identify missing assessments.
- Support evaluation submission.
- Prevent unauthorized modification after submission.
- Record changes and corrections through an auditable process.

Conflicting interviewer opinions must remain visible.

The system must not silently replace individual evaluations with a single average.

### 4.9 Scoring and Recommendations

Scoring calculations must be performed by the backend.

The initial scoring model should support weighted competency scores.

Example:

Overall score = Sum of (Competency score × Competency weight) / Sum of applicable weights.

The system must also support mandatory competency thresholds.

For example, a Software Architect candidate may need to achieve at least 3/5 in System Design and Distributed Systems, regardless of the overall average.

The system should distinguish:
- Individual interviewer scores.
- Aggregated competency scores.
- Overall weighted score.
- Mandatory threshold results.
- Final human recommendation.

A numerical score must not automatically determine the hiring decision.

Final hiring decisions remain human decisions.

### 4.10 Reporting

The platform should provide structured candidate evaluation reports.

Reports should include:
- Candidate information.
- Target role and seniority.
- Interview details.
- Competency scores.
- Individual interviewer assessments.
- Strengths.
- Weaknesses.
- Mandatory competency results.
- Overall weighted score.
- Recommendations.

Reports should support appropriate access restrictions.

PDF export is a planned feature.

### 4.11 Audit Logging

Important operations should be recorded.

Examples:
- User and role changes.
- Question creation and modification.
- Template changes.
- Interview creation and assignment.
- Evaluation submission.
- Evaluation corrections.
- Candidate status changes.
- Access to sensitive information where required by policy.

Audit records should include the actor, action, timestamp and relevant entity reference.

## 5. Main Business Workflows

### Workflow A – Define Technical Framework

1. Technical administrator creates competencies.
2. Technical administrator defines roles and seniority levels.
3. Technical administrator creates questions.
4. Technical administrator defines expected answers and rubrics.
5. Technical administrator creates interview templates.
6. Technical administrator activates templates.

### Workflow B – Create and Schedule an Interview

1. HR creates a candidate.
2. HR selects the target role.
3. HR selects an interview template.
4. HR schedules the interview.
5. HR assigns interviewers.
6. The system creates immutable interview snapshots.
7. Interviewers receive access to their assigned interviews.

### Workflow C – Conduct an Interview

1. Interviewer opens an assigned interview.
2. Interviewer reviews questions and assessment criteria.
3. Interviewer conducts the interview.
4. Interviewer records observations.
5. Interviewer evaluates competencies.
6. Interviewer submits the assessment.

### Workflow D – Review Results

1. The system verifies required evaluations.
2. The backend calculates competency and overall scores.
3. Mandatory competency thresholds are evaluated.
4. Authorized users review the report.
5. Hiring manager makes the final human decision.

## 6. Non-Functional Requirements

### Security
- Authentication must be required for protected functionality.
- Backend authorization must enforce permissions.
- Sensitive data must not be exposed through unauthorized APIs.
- Passwords must never be stored in plaintext if local authentication is introduced.
- Use HTTPS in deployed environments.
- Protect secrets and credentials.
- Apply secure input validation and output handling.

### Performance
- Use pagination for large collections.
- Avoid unnecessary database queries.
- Optimize search and filtering.
- Keep API response times appropriate for normal internal business usage.
- Avoid premature performance optimization.

### Maintainability
- Modular monolith architecture.
- Clear module boundaries.
- Consistent coding standards.
- Automated tests.
- Version-controlled database migrations.
- Technical documentation.

### Reliability
- Validate business rules on the backend.
- Use database constraints where appropriate.
- Apply transactional boundaries to important business operations.
- Preserve historical interview data.

### Usability
- Clear navigation.
- Consistent user experience.
- Responsive layout.
- Accessible controls.
- Meaningful validation and error messages.

### Privacy and Data Retention
- Restrict access to candidate personal information.
- Define retention and deletion policies.
- Avoid exposing confidential technical assessments to unauthorized users.
- Record important data changes.

## 7. AI Features – Future Phase

AI functionality is explicitly excluded from the initial MVP.

Potential future capabilities:
- Generate interview questions from competency descriptions.
- Suggest expected answers and evaluation rubrics.
- Generate interview templates from job descriptions.
- Summarize interviewer notes.
- Assist with report preparation.
- Identify competency coverage gaps.

AI must not independently:
- Score candidates.
- Make hiring decisions.
- Reject candidates.
- Replace human interviewer judgment.

All AI-generated content must be reviewed by authorized users before becoming part of the official question bank or interview process.

## 8. MVP Scope

The initial MVP includes:

1. User authentication and authorization.
2. User and role management.
3. Competency management.
4. Role and seniority management.
5. Question bank management.
6. Interview template management.
7. Candidate management.
8. Interview scheduling and interviewer assignment.
9. Interview question snapshots.
10. Individual interviewer evaluations.
11. Weighted scoring and mandatory thresholds.
12. Candidate evaluation reports.
13. Basic audit logging.

Advanced analytics, calendar integrations and AI-assisted features are outside the initial MVP.

## 9. Open Business Decisions

The following decisions should be finalized before implementing the corresponding functionality:

- Which OIDC/SSO provider will be used? Resolved on 2026-12-18: none for now; TechGauge manages its own accounts (see §4.1).
- Can users have multiple application roles? Resolved on 2026-12-18: yes.
- Can interviewers edit submitted evaluations? Resolved on 2026-12-22: no; a submitted evaluation is final (EVA E5 in `backlog.md`).
- What is the approval process for evaluation corrections? Deferred on 2026-12-22 to the audit chapter; there are no corrections until then (EVA E5).
- Can an interview have multiple interview sessions? Resolved on 2026-12-22: no; one evaluation per interviewer and interview (EVA E1).
- What is the exact candidate retention period? Still open (Q-09 in `backlog.md`); candidates are not deleted until it is decided.
- Which candidate information is mandatory? Resolved on 2026-12-21: the full name and email; phone, profile reference and internal notes are optional (CAN C2 in `backlog.md`).
- Should HR see aggregated scores, detailed interviewer feedback or both? Resolved on 2026-12-22: both, for submitted evaluations only (EVA E7).
- Should question and template changes require approval?
- Which PDF report format is required?
- What is the final seniority taxonomy?
- Should interviewers be able to add ad hoc questions during an interview?

Until these decisions are made, use simple, configurable designs and avoid hardcoding assumptions.