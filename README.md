
# Cyber Security Learning Roadmap (2026–2027)

A practical cybersecurity learning journey covering fundamentals, web security, API security, and common vulnerabilities with hands-on examples.

---



# 📚 Table of Contents

1. [Cybersecurity Fundamentals](#1-cybersecurity-fundamentals)
   - [Networking Basics](#networking-basics)
   - [HTTP and HTTPS](#http-and-https)
   - [TLS](#tls)
   - [DNS](#dns)
   - [TCP/IP](#tcpip)
   - [Cookies and Sessions](#cookies-and-sessions)
   - [Same-Origin Policy (SOP)](#same-origin-policy-sop)
   - [CORS and Preflight](#cors-and-preflight)
   - [Browser Security](#browser-security)
   - [Input Validation](#input-validation)
   - [Output Encoding](#output-encoding)

2. [Web Application Security](#2-web-application-security)
   - [OWASP Top 10](#owasp-top-10)
   - [Cross-Site Scripting (XSS)](#cross-site-scripting-xss)
   - [Cross-Site Request Forgery (CSRF)](#cross-site-request-forgery-csrf)
   - [SQL and NoSQL Injection](#sql-and-nosql-injection)
   - [Server-Side Request Forgery (SSRF)](#server-side-request-forgery-ssrf)
   - [File Upload Security](#file-upload-security)
   - [Path Traversal](#path-traversal)
   - [Open Redirect](#open-redirect)
   - [Clickjacking](#clickjacking)
   - [Security Headers](#security-headers)
   - [Content Security Policy (CSP)](#content-security-policy-csp)

3. [Authentication and Authorization](#3-authentication-and-authorization)
   - [Authentication vs Authorization](#authentication-vs-authorization)
   - [Session-Based Authentication](#session-based-authentication)
   - [JWT](#jwt)
   - [OAuth 2.0](#oauth-20)
   - [OpenID Connect (OIDC)](#openid-connect-oidc)
   - [Multi-Factor Authentication (MFA)](#multi-factor-authentication-mfa)
   - [Password Hashing](#password-hashing)
   - [RBAC and ABAC](#rbac-and-abac)
   - [Session Hijacking](#session-hijacking)
   - [Account Takeover Prevention](#account-takeover-prevention)

4. [API Security](#4-api-security)
   - [OWASP API Security Top 10](#owasp-api-security-top-10)
   - [API Authentication](#api-authentication)
   - [API Authorization](#api-authorization)
   - [Broken Object Level Authorization (BOLA)](#broken-object-level-authorization-bola)
   - [Broken Function Level Authorization (BFLA)](#broken-function-level-authorization-bfla)
   - [Rate Limiting](#rate-limiting)
   - [API Input Validation](#api-input-validation)
   - [Mass Assignment](#mass-assignment)
   - [GraphQL Security](#graphql-security)
   - [API Gateway Security](#api-gateway-security)
   - [API Security Testing](#api-security-testing)

5. [Backend and Infrastructure Security](#5-backend-and-infrastructure-security)
   - [Node.js Security](#nodejs-security)
   - [Express.js Security](#expressjs-security)
   - [Database Security](#database-security)
   - [Secrets Management](#secrets-management)
   - [Encryption and Hashing](#encryption-and-hashing)
   - [File and Storage Security](#file-and-storage-security)
   - [Logging and Monitoring](#logging-and-monitoring)

6. [Secure SDLC and DevSecOps](#6-secure-sdlc-and-devsecops)
   - [Secure Software Development Lifecycle](#secure-software-development-lifecycle)
   - [Threat Modelling](#threat-modelling)
   - [Security Requirements](#security-requirements)
   - [Secure Code Review](#secure-code-review)
   - [CI/CD Pipeline Security](#cicd-pipeline-security)
   - [SAST](#sast)
   - [DAST](#dast)
   - [SCA](#sca)
   - [Dependency Scanning](#dependency-scanning)
   - [Secret Scanning](#secret-scanning)
   - [Software Supply Chain Security](#software-supply-chain-security)
   - [Container Security](#container-security)
   - [Infrastructure as Code Security](#infrastructure-as-code-security)

7. [Application Security Tools](#7-application-security-tools)
   - [Burp Suite](#burp-suite)
   - [OWASP ZAP](#owasp-zap)
   - [Postman](#postman)
   - [Semgrep](#semgrep)
   - [SonarQube](#sonarqube)
   - [Nmap](#nmap)
   - [GitHub Advanced Security](#github-advanced-security)

8. [Azure Cloud Security](#8-azure-cloud-security)
   - [Microsoft Entra ID](#microsoft-entra-id)
   - [Azure RBAC](#azure-rbac)
   - [Managed Identities](#managed-identities)
   - [Azure Key Vault](#azure-key-vault)
   - [Private Endpoints](#private-endpoints)
   - [Azure API Management](#azure-api-management)
   - [Microsoft Defender for Cloud](#microsoft-defender-for-cloud)
   - [Azure Networking Security](#azure-networking-security)
   - [Logging and Monitoring](#azure-logging-and-monitoring)

9. [AI Security Fundamentals](#9-ai-security-fundamentals)
   - [LLM Security Basics](#llm-security-basics)
   - [OWASP Top 10 for LLM Applications](#owasp-top-10-for-llm-applications)
   - [Prompt Injection](#prompt-injection)
   - [RAG Security](#rag-security)
   - [RAG Data Leakage](#rag-data-leakage)
   - [AI Agent Security](#ai-agent-security)
   - [AI Agent Tool Permissions](#ai-agent-tool-permissions)
   - [Insecure AI Output Handling](#insecure-ai-output-handling)
   - [MCP Security](#mcp-security)
   - [AI Red Teaming](#ai-red-teaming)

10. [Hands-on Security Projects](#10-hands-on-security-projects)
    - [Secure React Application](#secure-react-application)
    - [JWT Authentication System](#jwt-authentication-system)
    - [CSRF Protection Implementation](#csrf-protection-implementation)
    - [API Security Testing Lab](#api-security-testing-lab)
    - [SSRF Prevention Lab](#ssrf-prevention-lab)
    - [Secure File Upload System](#secure-file-upload-system)
    - [Threat Modelling Exercise](#threat-modelling-exercise)
    - [CI/CD Security Pipeline](#cicd-security-pipeline)
    - [Azure Security Implementation](#azure-security-implementation)
    - [AI Agent Security Lab](#ai-agent-security-lab)

11. [Security Interview Preparation](#11-security-interview-preparation)
    - [Application Security Questions](#application-security-questions)
    - [Web Security Scenarios](#web-security-scenarios)
    - [API Security Questions](#api-security-questions)
    - [Cloud Security Questions](#cloud-security-questions)
    - [Secure Code Review Exercises](#secure-code-review-exercises)
    - [Practical Security Assessments](#practical-security-assessments)

12. [Certifications and Career Development](#12-certifications-and-career-development)
    - [Security Certifications](#security-certifications)
    - [Application Security Engineer Roles](#application-security-engineer-roles)
    - [Product Security Engineer Roles](#product-security-engineer-roles)
    - [AI Security Engineer Roles](#ai-security-engineer-roles)
    - [UK Cybersecurity Job Preparation](#uk-cybersecurity-job-preparation)
    - [Resume and Portfolio](#resume-and-portfolio)


---

# 1. Road Map

Learning roadmap and progress tracking.

---

# 2. Cybersecurity Fundamentals

## HTTPS and TLS

- Imagine sending your password over the internet.
- Without encryption, someone who can observe network traffic might be able to read it.
- TLS protects communication between your browser and the server.

### How Does TLS Work? (Simplified)

When you visit an HTTPS website:

1. Your browser contacts the server.
2. The server presents its digital certificate.
3. Your browser checks whether the certificate is trusted and valid for the website.
4. They negotiate encryption keys using a TLS handshake.
5. They communicate using encrypted data.

**Important:** HTTPS protects data while travelling between the browser and server. It does not automatically protect against a compromised server, malicious JavaScript, or broken backend permissions.

---

## Sessions

A session is a way for a server to remember a user between requests.

Remember, HTTP is stateless. Normally, each request is independent.

Without sessions, the server wouldn't automatically know that you logged in on your previous request.

### Simple Example: Session as a Wristband

Think of a session like a wristband at a theme park.

- **The problem:** HTTP has no memory. Every time your browser asks a server for something, the server treats it like meeting you for the first time.
- **The fix:** When you log in, the server gives you a wristband (a session ID). It also keeps a note on its side: "Wristband #4821 belongs to Asha."
- From then on, every time you make a request, your browser sends the wristband automatically. The server checks its notes and identifies you.

### Step-by-Step: How a Session Works

1. You log in with your username and password.
2. The server creates a session and gives your browser a session ID (usually stored in a cookie).
3. Your browser sends that ID with every request.
4. The server looks it up and knows who you are.
5. When you log out or the session expires, the server invalidates the session.

**Why it matters:** Without sessions, you'd have to type your password on every single page. Sessions allow you to stay logged in, keep items in a shopping cart, and move around a site smoothly.

---

## OWASP Top 10

### 1. Broken Access Control

Users can do or see things they shouldn't, like opening another person's account by changing a number in the URL.

**Example:**

A normal user can view their own profile:

```http
GET /api/users/101
```

But they change the URL to:

```http
GET /api/users/102
```

If the backend returns another user's private information, you have an access-control vulnerability.

This is also an example of IDOR (Insecure Direct Object Reference), commonly associated with BOLA in APIs.

---

### 2. Security Misconfiguration

Settings left unsafe, like default passwords or a cloud storage bucket left public.

**Example:**

Imagine your application displays detailed server errors to visitors.

An attacker sees:

```text
Database connection failed.
Username: admin
Internal server path: /var/www/app/
```

This reveals information that should not be public.

**Other examples:**

- Default passwords.
- Unnecessary open ports.
- Debug mode enabled in production.
- Public cloud storage.
- Incorrect CORS configuration.

**Prevention:**

- Disable debug mode in production.
- Remove default credentials.
- Restrict access to sensitive services.
- Configure security headers.
- Keep production configuration separate from development.

---

### 3. Software Supply Chain Failures

The danger comes from libraries, tools, and dependencies your application relies on.

What if one of those packages contains malicious code or has been compromised?

Your application could become vulnerable even if your own code is perfectly written.

**Examples:**

- Using a package with a known vulnerability.
- Installing a malicious npm package.
- Compromised build tools.
- Someone tampering with a software update.

**Prevention:**

- Keep dependencies updated.
- Review package changes.
- Use `npm audit`.
- Use dependency scanning tools such as Snyk or Dependabot.
- Protect your build and deployment pipeline.

---

### 4. Cryptographic Failures

Encryption that is weak or missing, so sensitive data is exposed.

**Example:**

Imagine your application stores passwords like this:

```text
vishal123
rahul456
```

If attackers access the database, they can read those passwords.

This is a cryptographic failure.

**Correct approach:**

Passwords should be hashed using a password-hashing algorithm such as Argon2id or bcrypt, with appropriate parameters and unique salts.

**Prevention:**

- Use HTTPS.
- Encrypt sensitive data where appropriate.
- Never store passwords as plain text.
- Never hardcode encryption keys in frontend code.

---

### 5. Injection

Injection happens when an application treats untrusted input as a command or query.

An attacker might enter specially crafted SQL instead of a normal username. This can manipulate the database query.

**Other injection types:**

- SQL Injection
- NoSQL Injection
- Command Injection
- Cross-Site Scripting (XSS)

#### SQL Injection Example

**Normal use:**

Username: `asha`

Password: `mypass123`

The application creates:

```sql
SELECT * FROM users
WHERE username = 'asha'
AND password = 'mypass123';
```

**The attack:**

Typing `' OR '1'='1` as the username can manipulate an unsafe query:

```sql
SELECT * FROM users
WHERE username = '' OR '1'='1'
AND password = 'anything';
```

#### Vulnerable Code

```javascript
// Vulnerable: user input is concatenated into SQL
const query = `SELECT * FROM users WHERE username = '${username}'`;

db.query(query);
```

#### Secure Code

Use parameterised queries:

```javascript
db.query(
  "SELECT * FROM users WHERE username = ?",
  [username]
);
```

**Why is this secure?**

- The database treats the SQL command and user input separately.
- User input cannot change the structure of the SQL query.
- An attack string is treated as ordinary data.

**Rule:** Always use parameterised queries. Never directly concatenate untrusted input into SQL statements.

---

### 6. Insecure Design

The plan itself is flawed, so no amount of careful coding fixes it.

Sometimes the application design itself has a security weakness.

**Example:**

You build a money transfer application.

The application allows users to transfer unlimited money without checking:

- Transaction limits.
- Available balance.
- Duplicate transactions.
- Suspicious activity.

Even if the code works exactly as designed, the design is insecure.

**Prevention:**

- Think about security before development.
- Define permissions and limits.
- Perform threat modelling.
- Consider abuse cases, not just normal user flows.

---

### 7. Authentication Failures

Weak login protection, such as weak passwords or sessions that aren't handled properly.

A stolen session ID is like a stolen wristband.

**Example:**

Imagine a login page allows unlimited password attempts.

An attacker can repeatedly guess passwords.

**Other examples:**

- Weak password policies.
- No multi-factor authentication where needed.
- Session fixation.
- Poor session management.
- Insecure password reset functionality.

**Prevention:**

- Rate-limit login attempts.
- Use secure password hashing.
- Implement MFA where appropriate.
- Use secure session cookies.
- Expire and invalidate sessions correctly.

---

### 8. Software or Data Integrity Failures

Trusting updates, code, or data without checking they're genuine.

**Example:**

Imagine your application downloads a software update.

How does it know the update hasn't been modified by someone?

If the application trusts unverified updates, attackers might introduce malicious code.

**Other examples:**

- Unsafe deserialisation.
- Trusting unsigned software updates.
- Accepting unverified data from external systems.
- CI/CD processes that allow unauthorised changes.

**Prevention:**

- Verify signatures and integrity.
- Protect deployment pipelines.
- Validate trusted data sources.
- Avoid unsafe deserialisation.

---

### 9. Logging and Alerting Failures

Attacks happen but nobody notices because logs and alerts are missing.

**Example:**

Imagine someone tries to log in to your admin account 500 times.

Your application doesn't record or alert anyone.

You might never know an attack is happening.

**Prevention:**

- Log failed login attempts.
- Monitor suspicious API activity.
- Alert on unusual access patterns.
- Protect logs from unauthorised modification.
- Never log passwords, access tokens or sensitive data.

---

### 10. Mishandling of Exceptional Conditions

Poor error and exception handling can lead to unpredictable or insecure behaviour.

**Example:**

Imagine your payment application deducts money from a user's account but crashes before confirming the transaction.

The system may leave the account in an inconsistent state.

**Another example:**

When an API fails, the application accidentally allows access instead of denying it. This is called failing open.

**Prevention:**

- Handle errors safely.
- Use database transactions.
- Fail securely (deny access when checks fail).
- Test unusual conditions and partial failures.
- Don't expose internal errors to users.

---

# 3. API Security

## Cross-Site Scripting (XSS)

XSS is one of the most important web security vulnerabilities for frontend developers.

**Simple meaning:** XSS happens when an attacker manages to inject malicious JavaScript into a website, and that JavaScript executes in another user's browser.

---

## 4.1 Normal Application Without XSS

Imagine you build a comments application.

A user enters:

```text
Hello everyone!
```

Your application displays:

```text
Hello everyone!
```

Everything is fine.

But what if someone enters malicious HTML?

```html
<script>alert("Your account is hacked!")</script>
```

If your application executes this as HTML instead of displaying it as text, the browser may run the JavaScript.

This is an example of Cross-Site Scripting (XSS).

---

## 4.2 How Can XSS Happen in React?

React protects you automatically when rendering values through JSX.

However, some features can bypass this protection.

### Safe: React Escapes User Input

```jsx
function Comment({ comment }) {
  return <p>{comment}</p>;
}
```

If someone writes:

```html
<script>alert("hacked")</script>
```

React displays it as plain text on the screen.

**Result:** JavaScript does not execute.

### Unsafe: Using dangerouslySetInnerHTML

```jsx
function Comment({ comment }) {
  return (
    <p dangerouslySetInnerHTML={{ __html: comment }} />
  );
}
```

Now React treats the comment as HTML.

If the HTML contains malicious elements or event handlers, the browser may execute JavaScript.

**Result:** XSS vulnerability.

### How to Fix It

If you need to render user-provided HTML, sanitize it first using DOMPurify.

Install:

```bash
npm install dompurify
```

Secure implementation:

```jsx
import DOMPurify from "dompurify";

function Comment({ comment }) {
  return (
    <p
      dangerouslySetInnerHTML={{
        __html: DOMPurify.sanitize(comment)
      }}
    />
  );
}
```

**Remember:**
- Use `{comment}` for normal text rendering.
- Avoid `dangerouslySetInnerHTML` with raw user input.
- If HTML rendering is required, sanitize it using DOMPurify.

---

## 4.3 XSS Through User-Supplied Links

React renders link text safely, but it does not automatically block dangerous URL protocols such as `javascript:`.

If a user submits a URL like:

```text
javascript:alert("hacked")
```

Clicking the link can execute JavaScript.

### Vulnerable Code

```jsx
function ProfileLink({ link }) {
  return <a href={link}>Visit website</a>;
}
```

### Secure Code

Validate the URL before using it.

```jsx
function ProfileLink({ link }) {
  function getSafeUrl(value) {
    try {
      const url = new URL(value);

      if (
        url.protocol === "https:" ||
        url.protocol === "http:"
      ) {
        return url.href;
      }

      return "#";
    } catch {
      return "#";
    }
  }

  const safeUrl = getSafeUrl(link);

  return (
    <a href={safeUrl}>
      Visit website
    </a>
  );
}
```

**Rule:** Never blindly trust user-supplied URLs. Allow only the protocols your application actually needs.

---

## 4.4 Practical React Example: Vulnerable vs Secure XSS

This example demonstrates three approaches:

1. Insecure: Raw HTML rendering.
2. Secure: Normal React JSX rendering.
3. Secure: Sanitized HTML rendering using DOMPurify.

### Complete React Code

```jsx
import { useState } from "react";
import DOMPurify from "dompurify";

// ❌ INSECURE: Raw user input is rendered as HTML
function InsecureComment({ comment }) {
  return (
    <div
      dangerouslySetInnerHTML={{
        __html: comment
      }}
    />
  );
}

// ✅ SECURE OPTION 1: React escapes input automatically
function SecureComment({ comment }) {
  return <div>{comment}</div>;
}

// ✅ SECURE OPTION 2: Sanitize HTML before rendering
function SanitizedComment({ comment }) {
  return (
    <div
      dangerouslySetInnerHTML={{
        __html: DOMPurify.sanitize(comment)
      }}
    />
  );
}

export default function App() {
  // Pretend this came from a user
  const [comment, setComment] = useState(
    `Nice post! <img src="x" onerror="alert('hacked')">`
  );

  return (
    <div style={{ padding: 20 }}>
      <input
        style={{ width: "100%" }}
        value={comment}
        onChange={(e) => setComment(e.target.value)}
      />

      <h3>❌ Insecure: Raw HTML</h3>
      <InsecureComment comment={comment} />

      <h3>✅ Secure: Plain Text</h3>
      <SecureComment comment={comment} />

      <h3>✅ Secure: Sanitized HTML</h3>
      <SanitizedComment comment={comment} />
    </div>
  );
}
```

### Expected Behaviour

| Implementation | Behaviour |
|---|---|
| InsecureComment | Malicious HTML can execute |
| SecureComment | Displays input as plain text |
| SanitizedComment | Removes unsafe HTML while preserving allowed formatting |

**Note:** Test only in a local development environment. The vulnerable example is intentionally unsafe and should never be used with real user input.

---

## 4.5 How to Prevent XSS in React

1. Prefer normal JSX rendering: `{userInput}`.
2. Avoid using `dangerouslySetInnerHTML` with untrusted input.
3. Use DOMPurify when HTML rendering is required.
4. Validate user-supplied URLs and allow only safe protocols.
5. Avoid unsafe direct DOM manipulation using `innerHTML`.
6. Implement Content Security Policy (CSP) as an additional security layer.
7. Keep React and third-party dependencies updated.

---

## 4.6 Important Interview Points

**Q1. Does React prevent XSS automatically?**

Yes. React escapes values rendered through JSX by default. However, unsafe HTML rendering and other unsafe browser APIs can introduce XSS.

**Q2. What is dangerouslySetInnerHTML?**

It is a React property that allows developers to insert raw HTML into the DOM. Using untrusted HTML without sanitization can cause XSS.

**Q3. What is DOMPurify?**

DOMPurify is a library that sanitizes HTML by removing dangerous elements and attributes before rendering.

**Q4. What is CSP?**

Content Security Policy is a browser security mechanism that restricts which resources and scripts a page is allowed to load or execute.

**Q5. What is the safest way to display user input in React?**

Use normal JSX rendering:

```jsx
<div>{userInput}</div>
```

React automatically escapes the input instead of treating it as executable HTML.

---

## SQL Injection

**SQL Injection** happens when an attacker enters malicious SQL code into an input field to manipulate a database query.

### 1. Normal Login (Without Attack)
Imagine you have a login page.

Username: vishal

Password: 12345

Your application creates this SQL query: 
```jsx
SELECT * FROM users
WHERE username = 'vishal'
AND password = '12345';
```

The database checks the username and password and allows login if they match.


### 2. SQL Injection Attack
An attacker enters this instead of a normal username:

```jsx
' OR '1'='1
```

If your application directly joins user input into SQL, the resulting query might be:

```jsx
SELECT * FROM users
WHERE username = '' OR '1'='1'
AND password = 'anything';
```

'1'='1' is always TRUE.

This can manipulate the login query and potentially allow unauthorised access.


### 3. How to Prevent SQL Injection
Use Parameterized Queries instead of directly joining user input into SQL.

```jsx
const username = req.body.username;

db.query(
  "SELECT * FROM users WHERE username = ?",
  [username]
);
```

Now the database treats user input as data, not SQL commands.

***Remember:*** Never directly insert user input into SQL queries. Always use parameterized queries.


## CSRF


---

# Beginner-Friendly Study Notes

The detailed beginner notes are now organized into separate Markdown files. Each topic uses four parts: simple explanation, vulnerable example, secure example, and instructions to test the fix.

**[Open the Study Notes](notes/README.md)**

- [01 — Cybersecurity Fundamentals](notes/01-fundamentals.md)
- [02 — Web Application Security](notes/02-web-application-security.md)
- [03 — Authentication and Authorization](notes/03-authentication-and-authorization.md)
- [04 — API Security](notes/04-api-security.md)
- [05 — Backend and Infrastructure Security](notes/05-backend-and-infrastructure-security.md)
- [06 — Secure SDLC and DevSecOps](notes/06-secure-sdlc-and-devsecops.md)
- [07 — Application Security Tools](notes/07-application-security-tools.md)
- [08 — Azure Cloud Security](notes/08-azure-cloud-security.md)
- [09 — AI Security Fundamentals](notes/09-ai-security-fundamentals.md)
- [10 — Hands-on Security Projects](notes/10-hands-on-projects.md)
- [11 — Security Interview Preparation](notes/11-security-interview-preparation.md)
- [12 — Certifications and Career Development](notes/12-career-development.md)
- [OWASP Top 10 — 2025 Edition](notes/owasp-top-10-2025.md)
