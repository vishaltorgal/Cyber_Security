# Beginner-Friendly Cybersecurity Notes

These notes are written for a developer who is new to security. JavaScript is the main teaching language, with browser, React, Node.js and Express examples where appropriate.

## Table of Contents

- [The four-part format](#the-four-part-format)
- [Notes](#notes)
- [Complete roadmap](#complete-roadmap)
- [Versioned security references](#versioned-security-references)
- [Safety and testing](#safety-and-testing)

---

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
- [OWASP Top 10 — 2025 Edition](owasp-top-10-2025.md)

## Complete roadmap

3. [Authentication and Authorization](03-authentication-and-authorization.md)
4. [API Security](04-api-security.md) — OWASP API Security Top 10 is labelled as the 2023 edition.
5. [Backend and Infrastructure Security](05-backend-and-infrastructure-security.md)
6. [Secure SDLC and DevSecOps](06-secure-sdlc-and-devsecops.md)
7. [Application Security Tools](07-application-security-tools.md)
8. [Azure Cloud Security](08-azure-cloud-security.md)
9. [AI Security Fundamentals](09-ai-security-fundamentals.md) — includes the OWASP GenAI LLM Top 10 2026 reference.
10. [Hands-on Security Projects](10-hands-on-projects.md)
11. [Security Interview Preparation](11-security-interview-preparation.md)
12. [Certifications and Career Development](12-career-development.md)

## Versioned security references

- [OWASP Web Application Top 10 — 2025](owasp-top-10-2025.md)
- API Security Top 10 — 2023: https://owasp.org/projects/api-security-project
- OWASP GenAI LLM Top 10 — 2026: https://genai.owasp.org/top-10-for-llm-applications-2026/

## Safety and testing

- Run deliberately vulnerable code only on localhost or an isolated lab you own.
- Never test systems without explicit permission.
- Use fake accounts and sample data. Never paste real passwords, API keys, tokens or personal data into exercises.
- The test steps are instructions for you to run. A test is marked as passed only after it has actually been executed and observed.
- Keep secrets out of source code and Git history.
