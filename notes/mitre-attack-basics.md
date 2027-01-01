# Day 36: MITRE ATT&CK Basics

Happy New Year! Starting the year by mapping how attackers operate — so defenders can detect them earlier.

## Tactic vs. technique

- **Tactic = the goal.** Why is the attacker doing this? (Example: Initial Access — get into the environment.)
- **Technique = how.** What method achieves that goal? (Example: Phishing.)

## The 14 Enterprise tactics

1. Reconnaissance
2. Resource Development
3. Initial Access
4. Execution
5. Persistence
6. Privilege Escalation
7. Defense Evasion
8. Credential Access
9. Discovery
10. Lateral Movement
11. Collection
12. Command and Control
13. Exfiltration
14. Impact

## Phishing example

A phishing email tries to achieve **Initial Access** (the tactic / goal) using **Phishing, T1566** (the technique / how). If the user opens a malicious attachment, that can lead to **Execution** next.

## Why defenders use it

- Map alerts and detections to tactics and techniques.
- Find coverage gaps across the attack lifecycle.
- Prioritize detections by real attacker behavior, not just indicators.
- Communicate incidents in a shared language.

**Question:** Which tactic do you think is hardest for a SOC to detect, and why?

#CyberSecurity #MITREATTACK #BlueTeam #SOC
