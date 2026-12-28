# User Management API Testing Project (Postman)

Automated REST API test suite built in Postman against the DummyJSON API.

## What Is Tested
- **CRUD Operations:** Create (`POST`), Read (`GET`), Update (`PUT`), Delete (`DELETE`) users.
- **Authentication:** User login (`POST /auth/login`), automatic JWT Bearer token extraction, and protected route access (`GET /auth/me`).
- **Negative Testing:**
  - Invalid login credentials (`400`/`401`)
  - Missing password validation (`400`)
  - Non-existent user lookup (`404`)
  - Unauthorized access without token (`401`)

## Key Features
- Environment variables (`base_url`, `auth_token`, `existing_user_id`)
- Request chaining using Post-response JavaScript scripts
- 17 automated assertions passing in Collection Runner

## How to Run
1. Import both `.json` files into Postman.
2. Select `DummyJSON-Env` in the top-right dropdown.
3. Click **Run** on the collection.
