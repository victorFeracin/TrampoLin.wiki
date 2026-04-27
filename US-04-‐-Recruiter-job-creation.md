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