# Authentication vs Authorization

## Core Idea
Authentication verifies identity: who is signing in. Authorization decides permission: what that verified identity is allowed to access or do. A system can have strong authentication and still be insecure if authorization checks are missing.

## The Difference
- **Authentication (AuthN):** Proving identity — passwords, multi-factor authentication, secure session handling.
- **Authorization (AuthZ):** Enforcing permission — roles, ownership checks, and access rules on every request.

## Common Defensive Pitfalls
- Trusting an ID sent by the browser (for example `/invoice/102`) without checking it belongs to the signed-in user — this leads to broken access control / IDOR-style issues.
- Hiding buttons in the UI instead of enforcing permission on the server. Hidden is not the same as protected.
- Giving broad admin access by default instead of least-privilege roles.
- Checking permission once at login, then not re-checking on sensitive actions.

## Defensive Checklist
- [ ] MFA enabled for sensitive and admin accounts
- [ ] Server-side authorization check on every page, record, and API endpoint
- [ ] Ownership verified before showing or changing a record
- [ ] Least-privilege roles; admin rights reviewed regularly
- [ ] Two-account test done: User A cannot access User B's data by changing IDs
- [ ] Failed access attempts logged and reviewed

## Key Takeaway
Authentication is the front door; authorization is the lock on every room. Test both — especially permission checks on individual records, which beginners often overlook.
