# iOS – Session Management Tests

---

## 1. Logout Session Invalidation

Steps:
1. Login
2. Logout
3. Attempt API call using old session

Expected:
Session invalidated.

Observed:
Session still active (if applicable).

Status:
Based on backend behavior.

---

## 2. App Reinstall Session Test

Steps:
1. Login
2. Uninstall app
3. Reinstall
4. Attempt login without OTP

Expected:
Fresh authentication required.

Observed:
OTP reuse possible (if earlier observed).

Status:
P0