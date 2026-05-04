# TRAM-2 - User Registration

## Summary
As a new user, I want to register as either recruiter or candidate so that I can access the API with the correct profile.

## Acceptance Criteria
* The registration route is POST /auth/register

* User can register with name, email, password, and role as required fields.

* Fields cannot be null, empty or contain blank spaces.

* Password must be stored securely as a hash code and never returned in API responses.

* Email must be unique.

* Email must follow a valid format.

* Password is stored securely in hashed form.

* Role is restricted to recruiter or candidate.

* API returns status 201 Created in case of success, with the created user data excluding password.

* API returns status 400 Bad Request for invalid or missing fields.

* API returns status 409 Conflict in case of attempted registration with duplicated email

# TRAM-3 ‐ User authentication

## Summary
As a registered user, I want to log in and receive authentication credentials so that I can access protected routes.

## Acceptance Criteria
* The authentication route is POST /auth/login

* User can authenticate with valid email and password.

* Both email and password fields are required

* Invalid credentials return an authentication error.

* Protected endpoints reject missing or invalid tokens.

* API returns Status 200 OK and a valid JWT Bearer Token on successful login.

* API returns Status 400 Bad Request for missing, null, blank, empty or invalid email format.

* API returns Status 401 Unauthorized for invalid email and/or password credentials with the generic message “Invalid credentials”.

# TRAM-4 ‐ Authenticated profile lookup

## Summary
As an authenticated user, I want to view my own profile information so that I can confirm who is logged in.

## Acceptance Criteria
* The authenticated profile lookup route is GET /auth/me

* A valid JWT Bearer Token is required.

* Authenticated user can retrieve their own profile data, containing id, name, email, role and createdAt.

* createdAt information should be returned in ISO 8601 format (e.g., YYYY-MM-DDThh:mm:ss).

* Response excludes sensitive fields such as password hash and authentication secrets.

* The user can only retrieve their own profile information based on the authenticated token.

* API returns Status 200 OK and the profile data on successful request.

* API returns Status 401 Unauthorized for missing or invalid token.

# TRAM-5 ‐ Recruiter job creation

## Summary
As a recruiter, I want to create job postings so that candidates can apply to them.

## Acceptance Criteria
* The recruiter job creation route is POST /jobs

* Only users with role recruiter can create jobs.

* Users with role candidate must not be able to send the request.

* Job creation requires the mandatory fields: title, description, location, and status.

* The field status must accept either “open” or “closed”

* The field salary will not be mandatory and must not be less than 0.

* Created job is linked to the recruiter who created it.

* API returns Status 201 Created and the response must contain: id, title, description, location, salary, status, createdBy, createdAt for successful creation.

* API returns Status 400 Bad Request for missing, null, blank, empty or invalid fields (Except salary, that is not mandatory).

* API returns Status 401 Unauthorized for missing or invalid token.

* API returns Status 403 Forbidden for users with role candidate attempting to access.

# TRAM-6 ‐ Recruiter job update

## Summary
As a recruiter, I want to update my own job postings so that I can keep listing information accurate.

## Acceptance Criteria
* The recruiter job update route is PUT /jobs/:id

* Only users with role recruiter can update jobs.

* Users with role candidate must not be able to send the request.

* The field status must accept either “open” or “closed”

* Recruiter can only update jobs they created.

* Updatable fields are: title, description, location, salary, status.

* Fields id, createdBy and createdAt cannot be updated.

* Updated job data is validated before being saved.

* API returns Status 204 No Content for successful update.

* API returns Status 400 Bad Request for missing, null, blank, empty or invalid fields.

* API returns Status 401 Unauthorized for missing or invalid token.

* API returns Status 403 Forbidden for users with role candidate attempting to access.

* API returns Status 403 Forbidden for users with role recruiter attempting to update a job that was not created by them.

* API returns Status 404 Not Found when the job does not exist.

# TRAM-7 ‐ Recruiter job deletion

## Summary
As a recruiter, I want to delete my own job postings so that I can remove listings that are no longer available.

## Acceptance Criteria
* The recruiter job deletion route is DELETE /jobs/:id

* Only users with role recruiter can delete jobs.

* Users with role candidate must not be able to send the request.

* Recruiter can only delete jobs they created.

* Deletion behavior is definitive (hard deletion).

* Deleted jobs must no longer appear in public job listing endpoints.

* API returns Status 204 No Content when the deletion is successful.

* API returns Status 401 Unauthorized for missing or invalid token.

* API returns Status 403 Forbidden for users with role candidate attempting to access.

* API returns Status 403 Forbidden for users with role recruiter attempting to delete a job that was not created by them.

* API returns Status 404 Not Found when the job does not exist.

# TRAM-8 ‐ Public job search and job detail

## Summary
As any visitor, I want to search jobs and view job details so that I can explore open opportunities without logging in.

## Acceptance Criteria
* Public route supports listing jobs with simple filters accessing the route GET /jobs.

* Public route supports fetching a job by ID accessing the route GET /jobs/:id.

* Authentication must not be required to access these endpoints.

* Search filters can include the searchable fields: title, location, and status.

* Filters must work as query parameters.

* Job listing endpoint must support basic pagination using query parameters (page and limit).

* Only jobs that were not deleted must be returned.

* Sensitive recuiter data must not be returned.

* API returns Status 200 OK and the response must contain a list of jobs containing: id, title, description, location, salary, status, recruiter (createdBy and name), createdAt.

* API returns Status 200 OK for a job fetch by id and the response must contain the job containing: id, title, description, location, salary, status, recruiter (createdBy and name), createdAt.

* API returns Status 404 Not Found when the requested job was not found.

# TRAM-9 ‐ Candidate application submission

## Summary
As a candidate, I want to apply to a job once so that I can submit my interest in an opportunity.

## Acceptance Criteria
* The candidate application creation route is POST /jobs/:id/apply.

* Only users with role candidate can apply to jobs.

* Users with role recruiter must not be able to send the request.

* Applications require the mandatory field resumeUrl.

* Candidate can apply only once per job.

* The application must be automatically linked to both the authenticated candidate and the target job.

* The candidate must not be able to manually provide candidateId.

* API returns Status 201 Created and the application data containing the id, jobId, candidateId, resumeUrl and appliedAt.

* API returns Status 400 Bad Request for missing, null, blank or empty mandatory field.

* API returns Status 401 Unauthorized for missing or invalid token.

* API returns Status 403 Forbidden for users with role recruiter attempting to access.

* API returns Status 404 Not Found for applications to deleted or non-existing jobs.

* API returns Status 409 Conflict for applications to jobs with status closed.

* API returns Status 409 Conflict for duplicate applications to the same job.

# TRAM-10 ‐ Candidate application history

## Summary
As a candidate, I want to view my previous applications so that I can track where I have applied.

## Acceptance Criteria
* The candidate application history route is GET /applications/me.

* Only users with role candidate can access their application history.

* Users with role recruiter must not be able to send the request.

* The response must return only the applications created by the authenticated candidate.

* The endpoint must support basic pagination using query parameters (page and limit).

* API must return status 200 OK and the response must contain a list of applications containing: id, appliedAt, job reference containing: id, title, description, location, salary, status, recruiter (createdBy and name), createdAt.

* API must return status 200 OK and an empty list if the candidate does not have any applications.

* API returns Status 401 Unauthorized for missing or invalid token.

* API returns Status 403 Forbidden for users with role recruiter attempting to access.

# TRAM-11 ‐ Recruiter applicant review

## Summary
As a recruiter, I want to view applicants for jobs I created so that I can review candidates.

## Acceptance Criteria
* The recruiter applicant review route is GET /jobs/:id/applications.

* Only users with role recruiter can view the applicants for jobs they created.

* Users with role candidate must not be able to send the request.

* Recruiter can only view applications for their own jobs.

* Response includes candidate information and application metadata.

* The endpoint must support basic pagination using query parameters (page and limit).

* API returns Status 200 OK and the response must contain a list of applications containing: id, candidate(id, name, email), resumeUrl, appliedAt.

* API returns Status 200 OK and the response must contain an empty list if the job does not have any applications.

* API returns Status 401 Unauthorized for missing or invalid token.

* API returns Status 403 Forbidden for users with role candidate attempting to access.

* API returns Status 403 Forbidden for users with role recruiter attempting to view applications to jobs that were not created by them.

* API returns Status 404 Not Found for non existent jobs.