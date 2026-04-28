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