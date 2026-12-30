# Day 33: SSRF (Server-Side Request Forgery)

## What is SSRF?
SSRF happens when a server fetches a URL supplied or influenced by a user without enough validation. The request then comes from the server itself, so it may reach internal services that are not exposed to the internet.

## Why it matters
- Internal admin panels or metadata services may be reachable from the server.
- Responses can leak internal data or confirm which internal hosts and ports exist.
- It can bypass network controls that trust traffic from the application server.

## Common warning signs
- Features that fetch URLs: link previews, image import, webhooks, PDF generators.
- User-controlled host, port, or redirect targets.
- Error messages or timing differences that reveal internal responses.

## Defenses
- Allowlist exact hosts and schemes; prefer IDs mapped server-side over raw URLs.
- Block private, loopback, and link-local address ranges after DNS resolution.
- Re-validate on every redirect; disable redirects where possible.
- Use a dedicated egress proxy with strict rules and logging.
- Require authentication and least-privilege credentials for internal services; never trust network position alone.
- Set short timeouts and limit response size and content type.

## Safe testing
Only test systems you own or have written permission to test, in a lab or authorized scope. Use harmless canary endpoints you control to confirm whether the server makes outbound requests.

## Key takeaway
Never let user input decide where your server connects. Validate the destination, not just the URL format.

Follow Jatanjot Cyber Lab
#CyberSecurity #SSRF #WebSecurity #JatanjotCyberLab
