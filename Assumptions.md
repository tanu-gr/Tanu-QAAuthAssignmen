Assumptions:

1. Environment setup: The application (React.js frontend + Spring Boot backend) is deployed and accessible at a known base URL before testing begins, and test data can be created/reset without affecting production data.
2.  JWT behavior: A valid JWT is issued only on successful login and is required in the request (e.g., Authorization header or secure cookie) to access the Dashboard.
3.  Token expiration: JWT tokens expire after a fixed, configurable duration (assumed 1 hour for this assignment); expired tokens are treated the same as missing tokens and redirect the user to Login.
4. Validation rules: All validation rules stated in the assignment (name length, email format/uniqueness, password complexity, rate limiting) are enforced on both frontend (for UX) and backend (for security), with the backend being the source of truth.
5. Rate limiting scope: The 10 attempts/hour limit is applied per IP address and resets on a rolling one-hour window, as no persistence/storage mechanism is specified in the assignment.
