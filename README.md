
# WEBD 172 — Week 12: Secure Authentication API

## Project Overview

This project is based on the Week 12 Secure Express API Demo, which extends the Week 11C JWT authentication demo.

The project demonstrates how to improve the security of an Express API through security middleware, input validation, authentication, environment variables, rate limiting, and centralized error handling.

## Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token (JWT)
- bcrypt
- Helmet
- CORS
- dotenv
- express-validator
- express-rate-limit
- Postman

## Security Features

- Helmet for HTTP security headers.
- CORS configured for an allowed frontend origin.
- Environment variables for sensitive configuration.
- Password hashing using bcrypt.
- JWT authentication for protected routes.
- Server-side registration and login validation.
- Validation errors that exclude sensitive input values.
- Generic login error messages.
- Centralized error handling.
- Rate limiting to help prevent brute-force attacks.
- Dependency vulnerability auditing.
- Gitignore protection for sensitive files.

## Setup Instructions

1. Install dependencies:

   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env`.

3. Generate a secure JWT secret:

   ```bash
   node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
   ```

4. Add the generated secret to your `.env` file.

5. Make sure MongoDB is running locally.

6. Start the server:

   ```bash
   npm start
   ```

   For development mode:

   ```bash
   npm run dev
   ```

The API runs at:

`http://localhost:3000`

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | /api/register | Register a new user |
| POST | /api/login | Authenticate a user |
| GET | /api/profile | Access a protected user profile |

## API Testing with Postman

### 1. Valid Registration

POST `/api/register`

```json
{
  "name": "Test User",
  "email": "student@example.com",
  "password": "ExamplePassword123!"
}
```

Expected: `201 Created`

### 2. Invalid Registration

POST `/api/register`

```json
{
  "name": "",
  "email": "invalid-email",
  "password": "123"
}
```

Expected: `400 Bad Request`

The response contains validation messages without exposing submitted input values.

### 3. Valid Login

POST `/api/login`

```json
{
  "email": "student@example.com",
  "password": "ExamplePassword123!"
}
```

Expected: `200 OK`

Copy the returned JWT for protected route testing.

### 4. Invalid Login Input

POST `/api/login`

```json
{
  "email": "invalid-email",
  "password": ""
}
```

Expected: `400 Bad Request`

### 5. Incorrect Login Credentials

Expected: `401 Unauthorized`

The API returns a generic error message:

```json
{
  "message": "Invalid email or password"
}
```

### 6. Protected Profile Without JWT

GET `/api/profile`

Expected: `401 Unauthorized`

### 7. Protected Profile With JWT

GET `/api/profile`

Authorization header:

`Authorization: Bearer YOUR_TOKEN_HERE`

Expected: `200 OK`

The user profile is returned without the password field.

### 8. Helmet Security Headers

Verified security headers in Postman, including:

- Content-Security-Policy
- X-Content-Type-Options
- X-Frame-Options
- Referrer-Policy
- Strict-Transport-Security

### 9. CORS Configuration

Allowed frontend origin:

`http://localhost:5173`

The Access-Control-Allow-Origin response header was verified in Postman.

CORS restrictions are enforced by browsers.

### 10. Centralized Error Handling

Malformed JSON was submitted to verify centralized error handling.

The API returned a generic error response without exposing internal server details to the client.

### 11. Rate Limiting

Rate limiting is applied to the registration and login routes.

- Maximum requests: 5 combined requests per IP
- Time window: 15 minutes
- Expected response after exceeding the limit: `429 Too Many Requests`

```json
{
  "message": "Too many requests. Please try again later."
}
```

## Dependency Security Audit

The following commands were used to check dependencies:

```bash
npm audit
npm audit fix
npm audit --omit=dev
```

Audit results:

- Production dependencies: 0 reported vulnerabilities.
- Development dependencies: 2 moderate vulnerabilities associated with minimatch through nodemon.

The development vulnerabilities remained after attempting npm audit fix.

## Testing Results

| Test | Result |
| --- | --- |
| Valid registration | Passed |
| Invalid registration | Passed |
| Valid login | Passed |
| Invalid login input | Passed |
| Incorrect login credentials | Passed |
| Protected route without JWT | Passed |
| Protected route with JWT | Passed |
| Helmet security headers | Passed |
| CORS response headers | Passed |
| Safe validation error responses | Passed |
| Centralized error handling | Passed |
| Rate limiting | Passed |
| Production dependency audit | 0 reported vulnerabilities |
| Server and MongoDB connection | Passed |

## Final Security Pipeline

Request → Helmet → CORS → JSON Parsing → Rate Limiting (authentication routes) → Validation or JWT Authentication → Route Handler → MongoDB → Response

Unexpected errors are forwarded to the centralized error handler.

## Learning Outcomes

Through this assignment, I learned how to implement multiple layers of security in an Express API, protect sensitive information, validate user input, prevent excessive authentication requests, and test security features using Postman.

## Acknowledgments

Based on the WEBD 172 Week 12 Secure Express API Demo provided by Professor Kris Secor.

This project is for educational purposes and is not a complete production-security architecture.

## Author

Miyuki Boulware

WEBD 172 — Full Stack JavaScript

Week 12 — Security
