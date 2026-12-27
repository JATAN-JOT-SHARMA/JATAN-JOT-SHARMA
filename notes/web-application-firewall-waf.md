# Web Application Firewalls: What They Can and Cannot Stop

Day 26 of my cybersecurity learning series.

## What is a WAF?

A web application firewall sits between users and a web application, inspecting HTTP/HTTPS traffic and blocking or logging requests that match attack patterns or policy rules. It works at the application layer (Layer 7), unlike a network firewall that mainly filters by IP, port, and protocol.

## What a WAF can stop or reduce

- Common injection attempts (SQL injection, XSS, path traversal) that match known signatures
- Credential stuffing and brute-force attempts, through rate limiting and bot controls
- Known vulnerability exploits, via virtual patching while the real fix is prepared
- Abusive scraping and simple denial-of-service patterns at the application layer

## What a WAF cannot fix

- Broken access control: a request from the wrong user can still look perfectly valid
- Business-logic flaws in the application itself
- Novel or carefully encoded attack variants that evade pattern matching
- Unpatched software, weak authentication, or secrets stored in code

## WAF vs network firewall

- Network firewall: filters traffic by address, port, and protocol; protects the network edge.
- WAF: understands HTTP requests, parameters, and cookies; protects a specific web application.
- They complement each other; neither replaces the other.

## Defensive checklist

- [ ] Keep the WAF in blocking mode for high-confidence rules; review logs for false positives.
- [ ] Tune rules for your application instead of running defaults blindly.
- [ ] Use virtual patching as a bridge, then still patch the application.
- [ ] Fix root causes: parameterised queries, output encoding, input validation, access checks on every request.
- [ ] Rate-limit login and sensitive endpoints.
- [ ] Alert on WAF block spikes — probing often precedes a real attack.
- [ ] Test changes in a staging environment so legitimate users are not blocked.

## Key takeaway

A WAF is a valuable layer for blocking known attacks, throttling abuse, and gaining visibility — but secure code, access control, and patching remain the foundation it protects, not a replacement for them.
