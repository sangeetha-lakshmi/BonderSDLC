# BONDER – iOS APPLICATION SECURITY TEST REPORT

Platform Tested:
- iOS Application (TestFlight – v3.1.73 Build 1)

Testing Period:
Start Date: 13.02.2026  
End Date: 26.02.2026  

Submitted By:
Sangeetha Lakshmi

---

## Test Report Summary

Platform: iOS  
Build: 3.1.73 (1)  
Test Coverage: OTP Authentication + Session Handling + Share Flow + Input Validation  
Critical Bugs: 3  
Major Bugs: 1  
Medium Bugs: 3  
Optional Improvements: 2  
Status: FAIL  

---

# Findings

---

## P0 – CRITICAL (3)

### 1. OTP Replay Vulnerability
Previously generated OTPs remain valid after:
- Successful login
- Logout
- OTP resend
- Timer expiry
- App reinstall

Impact:
Account takeover risk. Authentication system compromised.

---

### 2. OTP Expiry Not Enforced
OTP remains valid even after 60-second timer expiry.

Impact:
Server-side expiry validation not implemented.

---

### 3. Multiple Active OTPs
Resending OTP does not invalidate previous OTPs. All generated OTPs remain valid simultaneously.

Impact:
Authentication bypass possible.

---

## P1 – MAJOR (1)

### 4. WhatsApp Share Deep Link Failure
Clicking WhatsApp share:
- Shows "Something went wrong"
- Or link cannot be opened

Impact:
Core vendor sharing functionality broken.

---

## P2 – MEDIUM (3)

### 5. No OTP Attempt Limiting
No lockout or rate limiting observed for repeated OTP attempts.

---

### 6. No Session Expiry
User session remains active after:
- Long inactivity
- App restart
- Force close

---

### 7. Unlimited Profile Name Input
Profile name field allows unlimited characters without validation.

---

## P3 – MINOR / UI (2)

### 8. White Screen During Rapid Filter Toggle
Rapid filter enable/disable causes temporary white screen.

---

### 9. Apply Filter Button Instability
Apply button shakes continuously while adjusting range slider.

---

# Overall Assessment

FAIL – Critical authentication vulnerabilities must be fixed before production release.

Primary Risk Area:
OTP Authentication & Session Control