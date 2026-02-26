# Backend Phase 2 – Configuration Security Review

Environment:
Production API

---

# 1. CORS Policy Review

Observed:
Access-Control-Allow-Origin: *

Risk:
Permissive cross-origin policy.

Severity:
P2 – Medium

Recommendation:
Restrict to trusted frontend domains.

---

# 2. Security Headers Review

Missing Headers:
- Strict-Transport-Security
- X-Frame-Options
- X-Content-Type-Options
- Content-Security-Policy

Severity:
P3 – Minor (Hardening)

Recommendation:
Enable headers via nginx configuration.

---

# 3. Server Signature Exposure

Observed:
- Server: nginx/1.18.0 (Ubuntu)
- X-Powered-By: Express

Severity:
P3 – Minor

Recommendation:
Disable server signature exposure.

---

# 4. Transport Security Observation

HTTPS enforced.
No HTTP downgrade observed.

Status:
PASSED