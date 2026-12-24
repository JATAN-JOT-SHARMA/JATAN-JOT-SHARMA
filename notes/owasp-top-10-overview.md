# OWASP Top 10 Overview
## Core Idea
The OWASP Top 10 lists the most critical web application security risks, giving teams a shared checklist for design, testing and remediation.
## Key Risks
- Broken access control
- Cryptographic failures
- Injection
- Insecure design
- Security misconfiguration
- Vulnerable and outdated components
- Authentication failures
- Software and data integrity failures
- Logging and monitoring failures
- Server-side request forgery
## Defensive Checklist
- [ ] Enforce authorization on every request, server-side
- [ ] Encrypt sensitive data in transit and at rest
- [ ] Use parameterized queries and input validation
- [ ] Harden defaults and remove unused features
- [ ] Patch components and monitor dependencies
- [ ] Log security events and alert on anomalies
## Key Takeaway
Fix known risks first, by impact, and re-test after every fix.
