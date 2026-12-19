# Beginner-Friendly Cybersecurity Notes

These notes are designed for developers who are new to security. JavaScript is the main teaching language, with browser, React, Node.js, Express, API, cloud, and AI examples where appropriate.

## Table of Contents

- [The four-part learning format](#the-four-part-learning-format)
- [Complete learning roadmap](#complete-learning-roadmap)
- [Special reference notes](#special-reference-notes)
- [Safety and testing](#safety-and-testing)

## The four-part learning format

Where it fits the topic, each section follows this structure:

1. **Simple explanation** — what the concept means and why it matters.
2. **Vulnerable example** — a deliberately unsafe code sample or configuration, clearly labelled.
3. **Safer approach** — an improved implementation and an explanation of the change.
4. **How to test** — local steps and the expected result.

Some topics are conceptual or process-based, so examples may use a vulnerable design or workflow rather than executable code.

## Complete learning roadmap

1. [01 — Cybersecurity Fundamentals](01-fundamentals.md)
2. [02 — Web Application Security](02-web-application-security.md)
3. [03 — Authentication and Authorization](03-authentication-and-authorization.md)
4. [04 — API Security](04-api-security.md)
5. [05 — Backend and Infrastructure Security](05-backend-and-infrastructure-security.md)
6. [06 — Secure SDLC and DevSecOps](06-secure-sdlc-and-devsecops.md)
7. [07 — Application Security Tools](07-application-security-tools.md)
8. [08 — Azure Cloud Security](08-azure-cloud-security.md)
9. [09 — AI Security Fundamentals](09-ai-security-fundamentals.md)
10. [10 — Hands-on Security Projects](10-hands-on-projects.md)
11. [11 — Security Interview Preparation](11-security-interview-preparation.md)
12. [12 — Certifications and Career Development](12-career-development.md)

## Special reference notes

- [OWASP Web Application Top 10 — 2025 Edition](owasp-top-10-2025.md)
- OWASP API Security Top 10 — 2023: https://owasp.org/projects/api-security-project
- OWASP GenAI LLM Top 10 — 2026: https://genai.owasp.org/top-10-for-llm-applications-2026/

## Safety and testing

- Run intentionally vulnerable code only on localhost or in an isolated lab you own.
- Never test systems without explicit permission.
- Use fake accounts and sample data. Do not paste real passwords, API keys, tokens, or personal data into exercises.
- Test instructions are not evidence that a fix works. Mark a test as passed only after running it and observing the expected result.
- Keep secrets out of source code and Git history.
