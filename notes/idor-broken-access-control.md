# Day 32 — IDOR / Broken Access Control

Changing one number in a URL should never unlock someone else's data.

## Key points

1. **What IDOR is:** Insecure Direct Object Reference (IDOR) is a broken access control flaw where an application exposes an object reference — such as a user, invoice, or file ID — without verifying that the signed-in user is allowed to access that specific object.
2. **Example:** In authorized testing only, changing an ID in a URL (for example, from your own test record to another test record) and reaching data you should not see can reveal missing authorization checks. Test only systems and accounts you own or have explicit permission to test.
3. **The fix:** Enforce server-side authorization on every request and for every object. Never rely on the browser, hidden fields, or the fact that a user is logged in.
4. **Defense in depth:** Use unpredictable IDs (such as UUIDs) to make guessing harder, and log and alert on repeated or denied access attempts. Unpredictable IDs support — but never replace — authorization checks.

## Checklist

- [ ] Identify endpoints that accept object IDs in URLs, parameters, or request bodies.
- [ ] Verify the server checks ownership or permission for each object on every request.
- [ ] Test with two authorized test accounts: User A must not access User B's objects.
- [ ] Return a safe error (such as 403 or 404) without leaking whether another user's object exists.
- [ ] Prefer unpredictable IDs where appropriate.
- [ ] Log denied and suspicious access attempts and review them.
- [ ] Re-test after every fix and add authorization tests to regression testing.

## Takeaway

Authentication proves who you are. Authorization decides what you may access — check it server-side, for every object, every time.

**Question:** Do you test access control with two separate accounts, or only check that login works?

#CyberSecurity #IDOR #WebSecurity #EthicalHacking #AppSec
