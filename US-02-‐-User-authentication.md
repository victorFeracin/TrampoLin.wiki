## ## Summary
As a registered user, I want to log in and receive authentication credentials so that I can access protected routes.

## ## Acceptance Criteria
* * The authentication route is POST /auth/login

* * User can authenticate with valid email and password.

* * Both email and password fields are required

* * Invalid credentials return an authentication error.

* * Protected endpoints reject missing or invalid tokens.

* * API returns Status 200 OK and a valid JWT Bearer Token on successful login.

* * API returns Status 400 Bad Request for missing, null, blank, empty or invalid email format.

* * API returns Status 401 Unauthorized for invalid email and/or password credentials with the generic message “Invalid credentials”.

* * * Role is restricted to recruiter or candidate.

* * * API returns status 201 Created in case of success, with the created user data excluding password.

* * * API returns status 400 Bad Request for invalid or missing fields.

* * * API returns status 409 Conflict in case of attempted registration with duplicated email