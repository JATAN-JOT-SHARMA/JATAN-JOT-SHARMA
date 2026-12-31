# Day 34: Secure File Uploads

A file upload button looks harmless — until someone uploads a script instead of a photo.

## Why risky

Uploaded files are untrusted input. If an application accepts, stores, or serves them without enough checks, an attacker may upload a script or malicious file instead of the expected photo or document.

## Validate type

1. Check the real file type and signature server-side — do not trust only the extension or the browser-provided content type.
2. Use an allowlist of permitted file types, require authentication, and log upload activity.

## Store safely

Rename uploaded files with random names, store them outside the web root, and never execute uploaded files.

## Limit size/rate

Limit file size, file count, and timeouts to reduce abuse and resource exhaustion.

## Scan/log

Scan uploads for malware, serve files with safe headers, and log who uploaded what and when.

## Checklist

- [ ] Validate real type/signature server-side
- [ ] Rename randomly and store outside the web root; never execute uploads
- [ ] Limit size, count, and timeouts
- [ ] Scan for malware and serve with safe headers
- [ ] Use an allowlist, authentication, and logging

## Takeaway

Treat every uploaded file as untrusted.

## Reference

- OWASP Cheat Sheet Series: File Upload Cheat Sheet — https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
