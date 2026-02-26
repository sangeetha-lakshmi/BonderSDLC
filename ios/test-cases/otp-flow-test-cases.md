# iOS – OTP Flow Test Cases

---

## 1. OTP Expiry Enforcement

Steps:
1. Request OTP
2. Wait for timer expiry
3. Enter OTP after expiry

Expected:
OTP rejected.

Observed:
OTP accepted.

Status:
FAILED – P0

---

## 2. Multiple OTP Generation

Steps:
1. Request OTP
2. Request OTP again
3. Try old OTP

Expected:
Old OTP invalidated.

Observed:
Old OTP still valid.

Status:
FAILED – P0