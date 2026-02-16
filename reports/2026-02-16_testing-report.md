# BONDER – SECURITY & PLATFORM TEST REPORT

Platform Tested:
- iOS Application (TestFlight – v3.1.73 Build 1)
- Web Platform (bonderconnect.com)

Testing Period:
Start Date: 13.02.2026
End Date: 15.02.2026

Submitted By:
Sangeetha Lakshmi

---

## Test Report Summary

Platform: iOS & Web  
Build: 3.1.73 (1)  
Test Coverage: Authentication + Session + Guest Access + Share Flow + Web Access  
Critical Bugs: 3  
Major Bugs: 1  
Medium Bugs: 4  
Optional Improvements: 6  
Status: FAIL  

---

# Findings

---

## P0 – CRITICAL (3)

### 1. OTP Replay Vulnerability
Previously generated OTPs remain valid after successful login, logout, resend, timer expiry, and app reinstall.

Impact:
Account takeover possible. Authentication mechanism compromised.

---

### 2. OTP Expiry Not Enforced
OTP remains valid even after 60-second timer expiry.

Impact:
Backend does not enforce server-side expiry validation.

---

### 3. Multiple Active OTPs
Resending OTP does not invalidate previously generated OTPs. All issued OTPs remain valid simultaneously.

Impact:
Authentication bypass risk.

---

## P1 – MAJOR (1)

### 4. WhatsApp Share Deep Link Failure (App)
Clicking WhatsApp share from app results in:
- "Something went wrong"
- Or "This link couldn't be opened"

Impact:
Core sharing feature not functioning properly.

---

## P2 – MEDIUM (4)

### 5. No OTP Attempt Limiting
No visible lockout or rate limiting mechanism for repeated OTP attempts.

---

### 6. No Session Expiry
User session does not expire even after inactivity.

---

### 7. Unlimited Profile Name Input
Profile name field allows unlimited characters without validation limit.

---

### 8. Website DNS Issue (www)
`www.bonderconnect.com` not resolving on mobile (ERR_NAME_NOT_RESOLVED).

---

## P3 – MINOR / OPTIONAL (6)

### 9. Duplicate Address Display (Web & App)
Vendor address appears twice in service detail page.

---

### 10. White Screen During Rapid Filter Toggle
Frequent enabling/disabling of filters causes temporary white loading screen.

---

### 11. Apply Filters Button Animation Instability
Apply button shakes continuously while adjusting range slider.

---

### 12. Missing manifest.json (404)

---

### 13. Missing favicon.ico (404)

---

### 14. Missing icon.svg (404)

---

# Additional Observations

- Guest users can access vendor listings and phone numbers.
- Vendor pages are publicly accessible via direct URL:
  `/company/service_company/{id}`
- Business design confirms direct client-to-vendor connection model.

No authentication bypass observed in guest-to-admin escalation.

---

# Overall Assessment

FAIL – Critical authentication vulnerabilities must be resolved before production release.

Primary Risk Area:
Authentication Control (OTP System)

Secondary Risk Areas:
Session Handling, Share Functionality, DNS Configuration, UI Stability
