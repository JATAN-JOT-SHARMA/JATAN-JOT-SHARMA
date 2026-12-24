# Wireshark Basics: Reading Normal Traffic First

## Core Idea
Wireshark shows packets moving across a network. Defensive analysis starts with understanding normal traffic, because anomalies are only visible against a known baseline.

## Key Concepts
- Capture only where you have ownership or explicit authorization.
- Normal traffic includes DNS resolution, TCP three-way handshakes, TLS setup, and routine application requests.
- Display filters narrow a capture by protocol, host, port, or conversation.
- Following a stream reconstructs one conversation in order.
- Baselines for destinations, volume, and timing make unusual behaviour easier to spot.

## Defensive Checklist
- [ ] Confirm authorization before capturing any traffic
- [ ] Record a baseline of normal protocols and destinations
- [ ] Practise display filters for DNS, TCP, and HTTP/TLS
- [ ] Follow one stream end to end and explain each step
- [ ] Compare new captures against the baseline before escalating
- [ ] Store captures securely — they may contain sensitive data

## Key Takeaway
Learn normal first. In packet analysis, the baseline is what turns raw packets into evidence.
