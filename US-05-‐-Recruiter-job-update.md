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