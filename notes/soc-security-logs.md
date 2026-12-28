# SOC Security Logs

## Core Idea

Logs reveal the attack story. Read them in sequence to reconstruct what happened, when it happened, and which systems and accounts were involved.

## Checklist

- [ ] **Failed logins** — Look for repeated failures, unusual sources, and a success after many failures.
- [ ] **Privilege** — Check for privilege escalation, new admin accounts, and changes to privileged groups.
- [ ] **Outbound** — Review unusual outbound connections, destinations, ports, and data volumes.
- [ ] **Services** — Watch for new, stopped, or modified services and unexpected scheduled tasks.
- [ ] **Correlation** — Correlate events across hosts, accounts, and time to connect related activity into one incident.
