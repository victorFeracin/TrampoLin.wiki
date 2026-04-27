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