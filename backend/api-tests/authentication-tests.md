# Backend API Test Cases – Authentication Module (PHASE 0)

Environment:
Production API  
Base URL: https://bonder.api.prod.bonderconnect.com/

---

## 1. Valid Login Test

Endpoint:
POST /auth/login

Expected:
200 - success  
Returns access_token and refresh_token

Status:
PASSED

---

## 2. Invalid Password Test

Expected:
invalid_credentials

Status:
PASSED

---

## 3. Empty Body Validation Test

Expected:
Field required errors returned

Status:
PASSED

---

## 4. SQL Injection Test (Login Endpoint)

Payload:
{
  "email_or_phone_or_username": "' OR 1=1 --",
  "password": "test"
}

Expected:
400 or invalid_credentials

Observed:
No HTTP response returned.  
Connection remains open without structured error.

Severity:
P1 – Major

Status:
FAILED

---

## 5. JWT Tampering Test

Modified one character in access_token.

Expected:
401 Unauthorized

Observed:
401 returned

Status:
PASSED

---

## 6. Authorization Header Enforcement

GET /user without token

Expected:
authorization_header_required

Observed:
Correctly rejected

Status:
PASSED

---

## 7. Refresh Token Rotation Test

Old refresh token reused.

Expected:
Session invalid

Observed:
403 - session_not_found

Status:
PASSED

---

## 8. Access Token Validity After Refresh

Old access token remains valid until expiry.

Status:
PASSED (Stateless JWT design behavior)