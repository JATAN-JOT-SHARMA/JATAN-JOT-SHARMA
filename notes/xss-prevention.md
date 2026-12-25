# XSS Prevention

## Core Idea
Cross-site scripting happens when untrusted input is rendered as code in a victim browser. Output encoding and safe rendering prevent it.

## Key Concepts
- Encode output for its exact context
- Framework auto-escaping by default
- Server-side validation and allowlists
- Content Security Policy as defence in depth
- HttpOnly and Secure session cookies

## Defensive Checklist
- [ ] Encode HTML, attribute, URL and JS contexts correctly
- [ ] Avoid unsafe raw HTML sinks
- [ ] Sanitize rich text with a maintained library
- [ ] Deploy a strict CSP and monitor violations
- [ ] Set HttpOnly, Secure, SameSite cookies
- [ ] Test reflected, stored and DOM paths in your own app

## Key Takeaway
User input is data, never code.
