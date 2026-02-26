# Backend Phase 1 – API Edge Case Test Cases

Environment:
Production API  
Base URL: https://bonder.api.prod.bonderconnect.com/

---

## 1. Large Payload Login Test

Endpoint:
POST /auth/login

Payload:
Extremely long strings (10k+ characters)

Observed:
400 Bad Request returned.

Status:
PASSED

---

## 2. JWT Tampering Test

Action:
Modified one character in valid access token.

Observed:
401 response returned.

Status:
PASSED

---

## 3. Refresh Token Replay Test

Action:
Used same refresh token twice.

Observed:
1st call → Success  
2nd call → 403 session_not_found

Status:
PASSED

---

## 4. Malformed SQL Injection Payload Test

Payload:
' OR 1=1 --

Observed:
No structured response returned.
Request remains open.

Severity:
P1 – Major

Status:
FAILED

---

## 5. Missing Authorization Header Test

Endpoint:
GET /user

Observed:
authorization_header_required

Status:
PASSED