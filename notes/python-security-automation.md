# Python for Security Automation

A practical checklist for using Python to automate repetitive security tasks safely and consistently.

## Log Parsing

- [ ] Identify the log source, format, and time zone before parsing.
- [ ] Use structured parsers (for example, `json`, `csv`, or regular expressions) instead of fragile string splitting.
- [ ] Normalize timestamps, usernames, IP addresses, and event types.
- [ ] Handle malformed or incomplete records without stopping the whole run.
- [ ] Filter for high-value events such as failed logins, privilege changes, and unusual access.

## Hashing

- [ ] Use SHA-256 or stronger (`hashlib.sha256`) for file-integrity checks.
- [ ] Read large files in chunks to avoid loading them entirely into memory.
- [ ] Record the file path, hash, size, and timestamp together.
- [ ] Compare hashes against a trusted baseline and flag unexpected changes.
- [ ] Never use MD5 or SHA-1 for security decisions.

## Inventory

- [ ] Collect assets, owners, software versions, and exposed services.
- [ ] Deduplicate records using a stable identifier such as hostname or asset ID.
- [ ] Flag unknown, unmanaged, or end-of-life assets for review.
- [ ] Store inventory output in a structured format such as CSV or JSON.
- [ ] Schedule regular refreshes so the inventory does not go stale.

## Alerts

- [ ] Define clear alert conditions and severity levels before automating notifications.
- [ ] Include the key evidence in each alert: who, what, when, and where.
- [ ] Deduplicate and throttle alerts to avoid alert fatigue.
- [ ] Send alerts only through approved channels and protect any tokens or webhook URLs as secrets.
- [ ] Test alerts with sample events before relying on them.

## Reports

- [ ] Summarize findings with counts, trends, and the most important exceptions first.
- [ ] Include the data sources, time range, and generation time in every report.
- [ ] Export reports in a shareable format such as Markdown, CSV, or PDF.
- [ ] Remove secrets and unnecessary personal data before sharing.
- [ ] Keep raw data separate from the final report for auditability.

## Safety Checks

- [ ] Run new scripts against sample or read-only data first.
- [ ] Log what the script did, including errors and skipped records.
- [ ] Use least-privilege credentials and never hard-code secrets.
- [ ] Add timeouts and error handling for network requests.
- [ ] Review automated actions before allowing scripts to make changes.
