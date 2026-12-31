# Day 35: JWT Security

A JWT is not encryption. Its payload is base64url-encoded and readable by anyone who holds the token; the signature only proves integrity and authenticity if it is verified correctly.

## Key points

1. Verify the signature and use an algorithm allowlist — never accept `none` or let the token choose an unexpected algorithm.
2. Keep expiry short, validate `exp`, `iss`, and `aud`, and use refresh-token rotation with revocation where needed.
3. Never put secrets, passwords, or sensitive personal data in the payload.
4. Store tokens securely (prefer HttpOnly, Secure, SameSite cookies for web sessions), protect signing keys, and rotate keys regularly.

## Takeaway

Treat a JWT like a signed, readable statement — not a sealed envelope. Verify it strictly, keep it short-lived, and keep secrets out.

Question: Where do you store JWTs in your apps, and why?

#CyberSecurity #WebSecurity #InfoSec #AppSec
