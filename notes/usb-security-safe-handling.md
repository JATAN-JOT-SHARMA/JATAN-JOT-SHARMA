# USB Security Risks and Safe Device Handling

Day 24 of my cybersecurity learning series. Defensive, educational notes on why unknown USB devices are a security risk and how to handle them safely.

## Why USB Devices Are Risky

USB is a trust boundary. When you plug in a device, your computer may trust it as storage, a keyboard, a network adapter, or another device class — sometimes more than one at once.

## Common Risks

- **Malware on storage** — malicious documents, executables, or shortcut files designed to be opened out of curiosity.
- **Device-class impersonation** — a device that presents itself as a keyboard or network adapter instead of (or as well as) storage.
- **Social engineering** — "found" or free drives left where a curious person will plug them in.
- **Tampered charging points** — unknown USB charging ports that are not just power.
- **Data leakage** — unencrypted personal drives carrying sensitive work files that can be lost.

## Safe Handling Checklist

- [ ] Never plug in a found, free, or unknown USB device to inspect it
- [ ] Hand found drives to IT/security through your organisation's process
- [ ] Use only your own labelled drives from trusted sources
- [ ] Disable AutoRun/AutoPlay for removable media
- [ ] Keep endpoint protection and operating-system updates enabled
- [ ] Encrypt drives that carry sensitive data, and back them up
- [ ] Prefer a wall adapter or charge-only cable over unknown USB charging ports
- [ ] Apply device-control policies in a lab before enforcing them for others
- [ ] Report a suspicious device instead of testing it on a production machine

## For Learners

- Practise only with your own devices in your own lab.
- Learn how your operating system logs device connections.
- Document which device classes you allow, block, or monitor, and why.

## Key Takeaway

Curiosity is the exploit. An unknown USB device should stay unplugged: verify the source, use trusted hardware, and let IT/security handle anything suspicious.
