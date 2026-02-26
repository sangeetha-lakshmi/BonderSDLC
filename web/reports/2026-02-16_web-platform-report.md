# BONDER – WEB PLATFORM TEST REPORT

Platform Tested:
- Web Platform (bonderconnect.com)

Testing Period:
Start Date: 13.02.2026  
End Date: 15.02.2026  

Submitted By:
Sangeetha Lakshmi

---

## Test Report Summary

Platform: Web  
Test Coverage: DNS, Guest Access, Resource Loading, Vendor Public Pages  
Critical Bugs: 0  
Major Bugs: 1  
Medium Bugs: 2  
Optional Improvements: 3  
Status: FAIL  

---

# Findings

---

## P1 – MAJOR (1)

### 1. DNS Resolution Failure (www)
`www.bonderconnect.com` not resolving on mobile devices.

Error:
ERR_NAME_NOT_RESOLVED

Impact:
Brand credibility issue and accessibility problem.

---

## P2 – MEDIUM (2)

### 2. Public Vendor Pages Accessible via Direct URL
Vendor pages accessible without authentication:
`/company/service_company/{id}`

Observation:
Guest users can view vendor details and phone numbers.

Business Note:
Design suggests open marketplace model, but should confirm if intentional.

---

### 3. Duplicate Address Display
Vendor address displayed twice in service detail page.

---

## P3 – MINOR / RESOURCE ERRORS (3)

### 4. Missing manifest.json (404)

---

### 5. Missing favicon.ico (404)

---

### 6. Missing icon.svg (404)

---

# Additional Observations

- Guest users can access vendor listings.
- Contact numbers visible without login.
- No authentication bypass observed.

---

# Overall Assessment

FAIL – DNS and resource configuration issues should be corrected before full production release.