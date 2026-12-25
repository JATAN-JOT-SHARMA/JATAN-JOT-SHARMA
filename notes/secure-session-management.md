# Secure Session Management
## Core Idea
A session ID is a bearer credential. Protect generation, transport, expiry and invalidation.
## Key Concepts
- Long random server-side session IDs
- HttpOnly, Secure, SameSite cookies
- Idle and absolute timeouts
- Rotation after login and privilege change
- Server-side invalidation on logout
## Defensive Checklist
- [ ] Use a maintained session framework
- [ ] Set cookie flags correctly
- [ ] Expire and rotate sessions
- [ ] Invalidate on logout/password change
- [ ] Re-authenticate for sensitive actions
- [ ] Log session anomalies
## Key Takeaway
Protect the session like a password.
