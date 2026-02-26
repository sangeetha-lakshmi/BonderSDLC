# Admin User API Test Cases – Phase 1

Environment:
Production API  
Base URL: https://bonder.api.prod.bonderconnect.com/

---

## 1. Admin Login Test

Valid credentials → Access token generated  
Invalid credentials → Error returned  

Status: PASSED

---

## 2. GET /users (Admin Token)

Request:
GET /users?page=1&per_page=30

Expected:
Paginated user list returned

Observed:
- 6800+ users
- Metadata returned
- Status mapping correct

Status: PASSED

---

## 3. GET /users (No Token)

Request without Authorization header.

Observed:
{
  "status_text": ["authorization_header_required"],
  "data": []
}

Status: PASSED

---

## 4. GET /user/:id (Admin Context)

Request:
GET /user/1
GET /user/999

Observed:
User data returned successfully.

Status: PASSED (Expected for SUPER-ADMIN)

---

## 5. Create User – Invalid Schema

Request with invalid fields.

Observed:
Structured validation error.

Status: PASSED

---

## 6. Invalid Routes

Test:
PUT /users/update

Observed:
404 Not Found

Status: PASSED