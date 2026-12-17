
# Cyber Security Learning Roadmap (2026–2027)

A practical cybersecurity learning journey covering fundamentals, web security, API security, and common vulnerabilities with hands-on examples.

---

## 📚 Table of Contents

1. [Road Map](#1-road-map)
2. [Cybersecurity Fundamentals](#2-cybersecurity-fundamentals)
   - [HTTPS and TLS](#https-and-tls)
   - [Sessions](#sessions)
   - [OWASP Top 10](#owasp-top-10)
     - [1. Broken Access Control](#1-broken-access-control)
     - [2. Security Misconfiguration](#2-security-misconfiguration)
     - [3. Software Supply Chain Failures](#3-software-supply-chain-failures)
     - [4. Cryptographic Failures](#4-cryptographic-failures)
     - [5. Injection](#5-injection)
     - [6. Insecure Design](#6-insecure-design)
     - [7. Authentication Failures](#7-authentication-failures)
     - [8. Software or Data Integrity Failures](#8-software-or-data-integrity-failures)
     - [9. Logging and Alerting Failures](#9-logging-and-alerting-failures)
     - [10. Mishandling of Exceptional Conditions](#10-mishandling-of-exceptional-conditions)
3. [API Security](#api-security)
4. [XSS Attacks](#xss-attacks)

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

*Content to be added.*

---

# 4. XSS Attacks

*Content to be added.*

---

## Learning Notes

- Understand how each vulnerability works.
- Practise both vulnerable and secure implementations.
- Use React, JavaScript and Python for practical exercises.
- Focus on understanding attacks and prevention techniques.
