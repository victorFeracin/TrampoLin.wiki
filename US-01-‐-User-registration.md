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