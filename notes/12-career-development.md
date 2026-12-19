# 12 — Certifications and Career Development

## Table of Contents

- [1. Security certifications](#1-security-certifications)
- [2. Application Security Engineer roles](#2-application-security-engineer-roles)
- [3. Product Security Engineer roles](#3-product-security-engineer-roles)
- [4. AI Security Engineer roles](#4-ai-security-engineer-roles)
- [5. UK cybersecurity job preparation](#5-uk-cybersecurity-job-preparation)
- [6. Resume and portfolio](#6-resume-and-portfolio)
- [Career progress checklist](#career-progress-checklist)

This section turns your learning into a realistic job-readiness plan. These are career-planning topics, so “vulnerable code” is not applicable in the same way as a technical vulnerability. The four-part format is adapted to show a weak preparation approach, a better approach and how to measure progress.

## 1. Security certifications

### 1. Simple explanation

Certifications can show structured knowledge, but they do not replace practical skills, code review experience or a portfolio.

Choose a certification based on the role and job descriptions you are targeting. Check current exam objectives, prerequisites, price and availability on the issuer's official site before booking.

### 2. Weak preparation approach

Choosing a certification only because it is popular, then memorizing answers without practising the skills.

### 3. Secure preparation approach

1. Read the official exam objectives.
2. Compare them with your current skill level.
3. Build a small lab for practical topics.
4. Practise explaining findings and fixes.
5. Schedule the exam only when practice results are consistent.

### 4. How to test the fix

Create a checklist from the official objectives. Mark a topic complete only when you can explain it, demonstrate it in a lab and answer scenario questions without relying on memorized wording.

---

## 2. Application Security Engineer roles

### 1. Simple explanation

An Application Security Engineer helps development teams build and maintain secure applications. Work may include threat modelling, secure code review, vulnerability testing, developer guidance and security automation.

### 2. Weak preparation approach

Applying to AppSec roles with only tool names on a resume and no examples of finding or fixing vulnerabilities.

### 3. Better preparation approach

Build evidence that connects development experience to security:
- Review a React application for XSS and unsafe URL handling.
- Secure an Express API against BOLA and mass assignment.
- Add SAST, SCA and secret scanning to CI.
- Write concise vulnerability reports with retest evidence.

### 4. How to test the fix

Compare your portfolio with real AppSec job descriptions. For every required skill, identify one note, project, code sample or test report that demonstrates it.

---

## 3. Product Security Engineer roles

### 1. Simple explanation

Product Security focuses on security across a product's lifecycle, including design, architecture, development, release and operation. It often involves working closely with product managers, architects and developers.

### 2. Weak preparation approach

Focusing only on penetration testing and ignoring design reviews, threat models, product risks and security requirements.

### 3. Better preparation approach

Practise writing:
- Threat models and data-flow diagrams.
- Security requirements and abuse cases.
- Secure design recommendations.
- Risk-based findings and remediation plans.
- Release security checklists.

### 4. How to test the fix

Take one portfolio application and produce a threat model, security requirements, code review and test report. Ask a developer to review whether the recommendations are clear and implementable.

---

## 4. AI Security Engineer roles

### 1. Simple explanation

AI Security roles focus on securing AI-enabled systems, including models, prompts, retrieval data, tools, agents, integrations and deployment infrastructure.

The work overlaps with AppSec, cloud security, privacy, identity and data security.

### 2. Weak preparation approach

Learning prompt tricks only, while ignoring application permissions, RAG access controls, tool execution, data leakage and operational limits.

### 3. Better preparation approach

Build a safe AI assistant that:
- Retrieves only documents the current user can access.
- Uses a small allowlist of tools.
- Validates tool arguments.
- Requires approval for important write actions.
- Treats retrieved text and model output as untrusted.
- Logs decisions without storing secrets.

### 4. How to test the fix

Create direct and indirect prompt-injection tests, cross-user document-access tests, invalid tool-argument tests and unauthorized-action tests. Record expected and actual behavior.

---

## 5. UK cybersecurity job preparation

### 1. Simple explanation

Job requirements vary by employer and role. Read current job descriptions rather than assuming all UK security roles require the same tools, certifications or experience.

### 2. Weak preparation approach

Sending the same generic resume to every security job and describing yourself as an expert in tools you have only tried once.

### 3. Better preparation approach

1. Select a target role, such as Application Security Engineer.
2. Collect several current job descriptions.
3. Group repeated requirements into coding, AppSec, cloud, tooling and communication.
4. Match each requirement to real evidence.
5. Be transparent about hands-on experience and learning projects.
6. Practise explaining security findings to both developers and non-technical stakeholders.

### 4. How to test the fix

Track applications, required skills, interview questions and feedback. Update the resume only when you have real evidence for a skill. Re-check job requirements regularly because role descriptions change.

---

## 6. Resume and portfolio

### 1. Simple explanation

A portfolio helps an employer see how you think and work. It should show the problem, the risk, the fix and the evidence that the fix works.

### 2. Weak portfolio approach

A repository with copied payloads and code snippets but no explanation, tests or clear indication of what was actually executed.

### 3. Better portfolio approach

For each project, include:
- Project purpose and architecture.
- Threats considered.
- Deliberately vulnerable local example, clearly labelled.
- Secure implementation.
- Tests and expected results.
- Screenshots or test logs with secrets removed.
- Known limitations and next improvements.

Never publish real credentials, tokens, customer data or private employer code.

### 4. How to test the fix

Ask someone unfamiliar with the project to follow the README. They should be able to set up the lab, reproduce the issue, apply the fix and run the tests without needing private information or undocumented steps.

---

## Career progress checklist

- [ ] I can explain common web vulnerabilities in simple language.
- [ ] I can identify insecure JavaScript and Node.js patterns.
- [ ] I can demonstrate secure fixes and test them.
- [ ] I understand sessions, cookies, SOP, CORS and CSRF.
- [ ] I can test authentication and authorization independently.
- [ ] I can review API endpoints for BOLA and mass assignment.
- [ ] I can use at least one proxy and one code scanner in a lab.
- [ ] I can explain secure SDLC and threat modelling.
- [ ] I have at least two complete projects with test evidence.
- [ ] I can explain my findings clearly in an interview.
