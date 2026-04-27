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