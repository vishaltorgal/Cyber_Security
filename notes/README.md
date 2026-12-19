# Beginner-Friendly Cybersecurity Notes

These notes are written for a developer who is new to security. JavaScript is the main teaching language, with browser, React, Node.js and Express examples where appropriate.

## The four-part format

Every topic contains:

1. **Simple explanation** — what it means and why it matters.
2. **Vulnerable code or configuration** — a deliberately unsafe example, labelled clearly.
3. **Secure code or configuration** — a safer implementation and what changed.
4. **How to test the fix** — local steps and expected results.

For topics that are not caused by application code (for example DNS or TLS), the vulnerable example demonstrates a common unsafe implementation or configuration instead.

## Notes

- [01 — Cybersecurity Fundamentals](01-fundamentals.md)
- [02 — Web Application Security](02-web-application-security.md)

## Upcoming sections

The full roadmap will be documented in the same format:

3. Authentication and Authorization
4. API Security
5. Backend and Infrastructure Security
6. Secure SDLC and DevSecOps
7. Application Security Tools
8. Azure Cloud Security
9. AI Security Fundamentals
10. Hands-on Security Projects
11. Security Interview Preparation
12. Certifications and Career Development

## Safety and testing

- Run deliberately vulnerable code only on localhost or an isolated lab you own.
- Never test systems without explicit permission.
- Use fake accounts and sample data. Never paste real passwords, API keys, tokens or personal data into exercises.
- The test steps are instructions for you to run. A test is marked as passed only after it has actually been executed and observed.
- Keep secrets out of source code and Git history.
