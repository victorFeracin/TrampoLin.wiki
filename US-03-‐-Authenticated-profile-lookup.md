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

* API returns Status 401 Unauthorized for missing, invalid or expired token.