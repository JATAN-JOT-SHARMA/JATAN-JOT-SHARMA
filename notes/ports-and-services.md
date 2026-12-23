# Ports and Services

## Core Idea
Ports help direct network traffic to the right service on a system. From a defensive view, every listening service should have a clear purpose, an owner, and appropriate access controls.

## Key Concepts
- A port identifies a communication endpoint; the service behind it determines the real risk.
- Open or listening services increase attack surface when they are unnecessary or misconfigured.
- Firewalls, segmentation, and least-privilege access reduce who can reach a service.
- Service inventories help teams find forgotten, duplicate, or outdated systems.
- Authorized scanning in a lab or with written permission can help validate what is exposed.

## Defensive Checklist
- [ ] Inventory systems and the services they are expected to run
- [ ] Disable or remove services that are not needed
- [ ] Restrict access with firewalls and network segmentation
- [ ] Keep exposed services updated and securely configured
- [ ] Use strong authentication where a service supports it
- [ ] Review logs and alerts for unexpected service activity
- [ ] Re-check exposure after changes, installs, or migrations

## Key Takeaway
Security improves when every open service is intentional, protected, and regularly reviewed.
