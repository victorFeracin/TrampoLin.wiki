## Summary
As a recruiter, I want to delete my own job postings so that I can remove listings that are no longer available.

## Acceptance Criteria
* The recruiter job deletion route is DELETE /jobs/:id

* Only users with role recruiter can create jobs.

* Users with role candidate must not be able to send the request.

* Recruiter can only delete jobs they created.

* Deletion behavior is definitive (hard deletion).

* Deleted jobs must no longer appear in public job listing endpoints.

* API returns Status 204 No Content when the deletion is successful.

* API returns Status 401 Unauthorized for missing or invalid token.

* API returns Status 403 Forbidden for users with role candidate attempting to access.

* API returns Status 403 Forbidden for users with role recruiter attempting to delete a job that was not created by them.

* API returns Status 404 Not Found when the job does not exist.