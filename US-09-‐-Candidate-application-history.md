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