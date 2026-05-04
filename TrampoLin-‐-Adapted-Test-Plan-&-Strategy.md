# Adapted Test Plan & Strategy

## Document Control

| Field | Value |
| --- | --- |
| Document title | TrampoLin API Test Plan |
| Standard basis | ISO/IEC/IEEE 29119-3 |
| Version | 1.0 |
| Date | 2026-04-30 |
| System under test | TrampoLin API |
| Author | Victor Hugo Feracin |
| Source baseline | Jira Work Items (2026-04-30)<br>TrampoLin API OpenAPI Contract v1.0.0<br> |

## Introduction

This document defines the test plan for the TrampoLin API, a Node.js and Express REST API for job posting and candidate application workflows. The adapted plan is based on ISO/IEC/IEEE 29119-3 and is derived from the artifacts generated on Jira platform and the application OpenAPI Contract.

The API supports two authenticated roles, `recruiter` and `candidate`, plus public job search/discovery without required authentication. The test plan focuses on validating functional behavior, role-based authorization, input validation, error handling, contract integrity, and core business rules across authentication, job management, public search, and application flows.

## 1. Epic and Overall Effort Estimate in Testing

Epic `TRAM-1` covers a role-based job posting and application API with three main capability groups:

- Authentication and authenticated profile access
- Recruiter management of jobs and applicants
- Candidate/public discovery and application flows

The main testing risks are:

- Authentication and authorization failures exposing protected routes
- Ownership failures allowing one recruiter or candidate to view or modify another user's data
- Data integrity issues in job lifecycle transitions such as create, update, delete, close, and job application
- Pagination, filtering, and response-shape inconsistencies in public and authenticated listing endpoints

Overall estimated effort for Epic TRAM-1: **Medium**

Exit focus for this epic:

- All critical happy paths for candidate, recruiter, and visitor roles are covered
- Role and ownership restrictions are proven on protected endpoints
- Error handling and pagination behavior are validated
- Contract mismatches are either corrected or formally accepted before release

## 2. User Stories and Effort Estimate in Testing

Effort is based on:

- Number of business rules
- Complexity of authorization and ownership checks
- Data relationships and persistence impacts
- Negative test surface (validation + edge cases)

| ID | Description | Effort |
| --- | --- | --- |
| TRAM-2 | User registration | Low |
| TRAM-3 | User authentication | Low |
| TRAM-4 | Authenticated profile lookup | Low|
| TRAM-5 | Recruiter job creation | Medium |
| TRAM-6 | Recruiter job update | Medium |
| TRAM-7 | Recruiter job deletion | Low |
| TRAM-8 | Public job search and job detail | Medium |
| TRAM-9 | Candidate application submission | Medium |
| TRAM-10 | Candidate application history | Low |
| TRAM-11 | Recruiter applicant review | Medium |

## 3. Test Conditions and Layers

Recommended layers used in this plan:

- `Service`: business-rule validation close to the domain logic
- `API`: endpoint, persistence, auth, and serialization behavior together
- `Contract`: schema, response shape, field presence, and error format checks
- `Security`: authentication/authorization, data exposure, and ownership boundaries

### Cross-story Conditions

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| C-01 | Error envelope consistency across status code responses | API returns the documented error object structure and a clear, non-sensitive message | Contract |
| C-02 | Date-time fields such as `createdAt` and `appliedAt` | Fields are returned in ISO 8601 format | Contract |
| C-03 | Sensitive fields in all user-facing responses | Password hash and auth secrets are never returned | Security |
| C-04 | Role and ownership checks on all protected routes | Unauthorized role or non-owner access is denied with the documented status code | Security |

### TRAM-2: User registration

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| TRAM-2.1 | Register candidate and recruiter with valid required fields | `201 Created` with created user payload excluding password | API |
| TRAM-2.2 | Submit missing, null, empty or blank required fields | `400 Bad Request` with validation feedback | Contract |
| TRAM-2.3 | Submit invalid email format | `400 Bad Request` with validation feedback | Contract |
| TRAM-2.4 | Submit invalid role value | `400 Bad Request` with validation feedback | Contract |
| TRAM-2.5 | Attempt to register with duplicated email | `409 Conflict` and no duplicate user is created | API |
| TRAM-2.6 | Verify password handling after successful registration | Password is stored hashed and never returned in the response | Security |

### TRAM-3: User authentication

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| TRAM-3.1 | Log in with valid email and password | `200 OK` with the payload containing `token` | API |
| TRAM-3.2 | Submit missing, null, empty, or blank required fields | `400 Bad Request` | Contract |
| TRAM-3.3 | Submit invalid email format | `400 Bad Request` | Contract |
| TRAM-3.4 | Log in with invalid credentials | `401 Unauthorized` with generic message `Invalid credentials` | Security |
| TRAM-3.5 | Use missing, malformed, expired, or invalid token on protected endpoints | Protected routes reject access with `401 Unauthorized` | Security |

### TRAM-4: Authenticated profile lookup

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| TRAM-4.1 | Call `GET /auth/me` with valid token | `200 OK` with authenticated user's own `id`, `name`, `email`, `role`, and `createdAt` | API |
| TRAM-4.2 | Inspect returned profile payload | Response excludes password hash and secrets | Security |
| TRAM-4.3 | Call endpoint with missing or invalid token | `401 Unauthorized` | Security |

### TRAM-5: Recruiter job creation

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| TRAM-5.1 | Recruiter creates a job with valid mandatory fields and optional salary | `201 Created` with `id`, `title`, `description`, `location`, `salary`, `status`, `createdBy`, and `createdAt` | API |
| TRAM-5.2 | Create a job with invalid status, negative salary, or missing/blank mandatory fields | `400 Bad Request` | Contract |
| TRAM-5.3 | Candidate attempts to create a job | `403 Forbidden` | Security |
| TRAM-5.4 | Check job ownership after creation | Job is linked to the authenticated recruiter only | API |
| TRAM-5.5 | Missing or invalid token on job creation | `401 Unauthorized` | Security |

### TRAM-6: Recruiter job update

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| TRAM-6.1 | Recruiter updates one or more allowed fields on a job they created | `204 No Content` and persisted job data reflects only the requested changes | API |
| TRAM-6.2 | Attempt to update immutable fields such as `id`, `createdBy`, or `createdAt` | `400 Bad Request` and immutable values remain unchanged | Security |
| TRAM-6.3 | Submit invalid values such as blank strings, invalid status, or negative salary | `400 Bad Request` | Contract |
| TRAM-6.4 | Candidate or non-owner recruiter attempts update | `403 Forbidden` | Security |
| TRAM-6.5 | Missing or invalid token | `401 Unauthorized` | API |
| TRAM-6.5 | Non-existent job | `404 Not Found` | API |

### TRAM-7: Recruiter job deletion

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| TRAM-7.1 | Recruiter deletes a job they created | `204 No Content` and job is removed definitively | API |
| TRAM-7.2 | Validate downstream visibility after deletion | Deleted job no longer appears in public listing and direct fetch returns `404 Not Found` | API |
| TRAM-7.3 | Candidate or non-owner recruiter attempts deletion | `403 Forbidden` | Security |
| TRAM-7.4 | Missing or invalid token | `401 Unauthorized` | API |
| TRAM-7.5 | Non-existent job | `404 Not Found` | API |

### TRAM-8: Public job search and job detail

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| TRAM-8.1 | Visitor accesses `GET /jobs` and `GET /jobs/{id}` without authentication | `200 OK` and no token is required | API |
| TRAM-8.2 | Apply filters by `title`, `location`, and `status` individually and in combination | Returned data honors query parameters | API |
| TRAM-8.3 | Use default pagination with no query parameters | Response uses `page=1`, `limit=10`, and returns pagination metadata | Contract |
| TRAM-8.4 | Use boundary pagination values and invalid values such as `0`, negative, non-integer, or `limit>100` | Valid values are accepted; invalid values return `400 Bad Request` | Contract |
| TRAM-8.5 | Validate default public listing composition | Non-deleted jobs open and closed jobs may appear by default | API |
| TRAM-8.6 | Inspect public response payload | Job data includes recruiter `createdBy` and `name` and excludes sensitive recruiter data | Security |
| TRAM-8.7 | Fetch a deleted or non-existent job by ID | `404 Not Found` | API |

### TRAM-9: Candidate application submission

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| TRAM-9.1 | Candidate applies to an existing open job with valid `resumeUrl` | `201 Created` with `id`, `jobId`, `candidateId`, `resumeUrl`, and `appliedAt` | API |
| TRAM-9.2 | Submit missing, null, blank, empty, or invalid `resumeUrl` | `400 Bad Request` | Contract |
| TRAM-9.3 | Attempt to inject `candidateId` or bind the application to another user | Candidate identity is always derived from the token | Security |
| TRAM-9.4 | Token is missing/invalid | `401 Unauthorized` | Security |
| TRAM-9.5 | Recruiter attempts to apply | `403 Forbidden` | Security |
| TRAM-9.6 | Candidate applies deleted or non-existent job | `404 Not Found` | API |
| TRAM-9.7 | Candidate applies twice to the same job | `409 Conflict` | API |
| TRAM-9.8 | Candidate applies to closed job | `409 Conflict` | API |

### TRAM-10: Candidate application history

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| TRAM-10.1 | Candidate retrieves `GET /applications/me` with existing applications | `200 OK` with only the authenticated candidate's applications and job references | API |
| TRAM-10.2 | Candidate retrieves history with no applications | `200 OK` with empty list and valid pagination object | API |
| TRAM-10.3 | Use default, boundary, and invalid pagination values | Default is `page=1`, `limit=10`; invalid values return `400 Bad Request` | Contract |
| TRAM-10.4 | Token is missing/invalid | `401 Unauthorized` | Security |
| TRAM-10.5 | Recruiter attempts access | `403 Forbidden` | Security |

### TRAM-11: Recruiter applicant review

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| TRAM-11.1 | Recruiter retrieves applicants for a job they created | `200 OK` with applications containing `id`, candidate summary, `resumeUrl`, and `appliedAt` | API |
| TRAM-11.2 | Recruiter retrieves applicants for a job with no applications | `200 OK` with empty list and valid pagination object | API |
| TRAM-11.3 | Use default, boundary, and invalid pagination values | Default is `page=1`, `limit=10`; invalid values return `400 Bad Request` | Contract |
| TRAM-11.4 | Candidate or non-owner recruiter attempts access | `403 Forbidden` | Security |
| TRAM-11.5 | Recruiter requests applications for non-existent job | `404 Not Found` | API |

## 4. Exploratory Test Missions

1. Explore authentication boundary behavior using malformed, expired, tampered, and cross-role tokens across all protected endpoints.
2. Explore ownership leakage by creating data with multiple recruiters and candidates, then trying cross-account read, update, delete, and application actions.
3. Explore pagination and filter combinations on public and protected list endpoints, including extreme but valid values and invalid serialization formats.
4. Explore the full recruiter job lifecycle from creation to update, closure, deletion, and subsequent public visibility and recruiter authenticated application visibility.
5. Explore the candidate application flow by performing registration, authentication, job viewing, application and candidate application visibility.

## 5. Test Automation

Automation priority should focus first on stable business-critical API regression at the integration layer, then add contract validation and supporting service-level checks for critical business rules.

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| AUTO-01 | Registration happy path and negative validation matrix | Fast regression coverage for `201`, `400`, and `409` outcomes | API |
| AUTO-02 | Login plus token reuse on `/auth/me` | Valid token generation and protected-route access are proven on every run | API |
| AUTO-03 | Protected-route auth matrix with missing, malformed, invalid, and wrong-role tokens | `401` and `403` behavior remains consistent | Security |
| AUTO-04 | Recruiter create, update, and delete job lifecycle | Critical recruiter workflow remains stable end to end | API |
| AUTO-05 | Public job listing, filters, detail, and pagination | Public discovery contract stays stable, including pagination metadata | Contract |
| AUTO-06 | Candidate apply happy path, duplicate apply, closed job, and deleted job | Core application business rules remain enforced | API |
| AUTO-07 | Candidate application history and recruiter applicant review | Role-scoped list endpoints remain correct and isolated | API |
| AUTO-08 | Response-schema validation for auth, jobs, and applications | Payloads stay aligned with the contract | Contract |
| AUTO-09 | Service-level business rules for duplicate application, ownership, and deletion visibility | Critical domain rules are validated close to the implementation | Service |

## 8. Test Data Mapping

| Data | Type | Owner | Status |
| --- | --- | --- | --- |
| Valid recruiter account | Seed test data | QA / Automation | Required |
| Valid candidate account | Seed test data | QA / Automation | Required |
| Duplicate email dataset | Negative test data | QA / Automation | Required |
| Valid JWT token per role | Generated during execution | Automation | Required |
| Invalid, expired, and malformed tokens | Synthetic negative data | QA / Automation | Required |
| Open job created by recruiter A | Seed or generated fixture | QA / Automation | Required |
| Closed job created by recruiter A | Seed or generated fixture | QA / Automation | Required |
| Deleted job created by recruiter A | Derived execution data | QA / Automation | Required |
| Job created by recruiter B | Seed data for ownership checks | QA / Automation | Required |
| Valid resume URL | Synthetic test data | QA / Automation | Required |
| Invalid resume URL variants | Negative test data | QA / Automation | Required |
| Existing application for candidate A on job X | Seed or generated fixture | QA / Automation | Required |
| Candidate with empty application history | Seed test data | QA / Automation | Required |
| Job list with more than 10 items | Pagination volume data | QA / Automation | To be provisioned |
| Job with more than 10 applications | Pagination volume data | QA / Automation | To be provisioned |
| Candidate history with more than 10 applications | Pagination volume data | QA / Automation | To be provisioned |