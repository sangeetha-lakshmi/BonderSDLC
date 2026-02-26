# iOS – Authentication Test Cases

Environment:
TestFlight v3.1.73 (Build 1)

---

## 1. Valid Login Test

Steps:
1. Enter registered phone/email
2. Enter valid OTP
3. Complete login

Expected:
User authenticated and redirected to home screen.

Observed:
Login successful.

Status:
PASSED

---

## 2. Invalid OTP Test

Steps:
1. Enter valid phone/email
2. Enter incorrect OTP

Expected:
Authentication denied.

Observed:
Authentication rejected.

Status:
PASSED

---

## 3. OTP Replay Test

Steps:
1. Login successfully using OTP
2. Logout
3. Reuse previously generated OTP

Expected:
OTP should be invalid.

Observed:
OTP remained valid.

Status:
FAILED – P0 Critical