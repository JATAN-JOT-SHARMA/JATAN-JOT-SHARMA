# Windows and Linux Hardening Checklist

Day 21 of my cybersecurity learning series.

A default installation is not a secure installation. Hardening means reducing the attack surface: patching, removing what is not needed, limiting privilege, and reviewing settings regularly.

## Core Principles
- [ ] Patch the operating system and applications regularly
- [ ] Remove or disable unused services, software, and accounts
- [ ] Use least-privilege accounts for daily work
- [ ] Allow only needed ports and services through the firewall
- [ ] Enable disk encryption, screen lock, and tested backups
- [ ] Document changes so they can be reviewed and repeated

## Windows Checklist
- [ ] Keep Windows Update and Microsoft Defender protections enabled
- [ ] Use a standard user account for daily work; reserve administrator access for specific tasks
- [ ] Review startup apps and remove software you do not need
- [ ] Confirm Windows Firewall is on for all network profiles
- [ ] Enable BitLocker where available and set a short screen-lock timeout

## Linux Checklist
- [ ] Apply distribution security updates regularly
- [ ] Use sudo only for specific administrative tasks
- [ ] Disable unused services and review listening ports
- [ ] Configure the host firewall to allow only needed services
- [ ] Protect SSH with key-based login and disable password login where appropriate
- [ ] Review user accounts and file permissions regularly

## Review Habits
- [ ] Re-check settings after major updates or role changes
- [ ] Test that backups can actually be restored
- [ ] Keep a simple hardening record for each system

## References
- Microsoft security baselines documentation
- CIS Benchmarks
- NIST Cybersecurity Framework
