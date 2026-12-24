# Firewall Fundamentals and Network Segmentation
## Core Idea
Firewalls enforce which traffic may flow between systems. Segmentation divides a network into zones so a compromise in one area cannot freely reach everything else.
## Key Concepts
- Default-deny rules allow only justified traffic.
- Zones separate users, servers, management and sensitive data.
- Stale rules expand exposure over time and need regular review.
- Logging and alerting turn a firewall into a detection source.
- Segmentation must be tested, not assumed.
## Defensive Checklist
- [ ] Start from default deny and document every allowed rule
- [ ] Segment critical systems and management interfaces
- [ ] Remove unused and overly broad rules on a schedule
- [ ] Log, alert on and review denied/unusual traffic
- [ ] Validate segmentation with authorized testing
- [ ] Review rules after every major network change
## Key Takeaway
Allow only what is needed, separate what is critical, and review the rules before they review you.
