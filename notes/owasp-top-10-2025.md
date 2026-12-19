# OWASP Top 10 — 2025 Edition

## Table of Contents

- [A01:2025 — Broken Access Control](#a012025-—-broken-access-control)
- [A02:2025 — Security Misconfiguration](#a022025-—-security-misconfiguration)
- [A03:2025 — Software Supply Chain Failures](#a032025-—-software-supply-chain-failures)
- [A04:2025 — Cryptographic Failures](#a042025-—-cryptographic-failures)
- [A05:2025 — Injection](#a052025-—-injection)
- [A06:2025 — Insecure Design](#a062025-—-insecure-design)
- [A07:2025 — Authentication Failures](#a072025-—-authentication-failures)
- [A08:2025 — Software or Data Integrity Failures](#a082025-—-software-or-data-integrity-failures)
- [A09:2025 — Security Logging and Alerting Failures](#a092025-—-security-logging-and-alerting-failures)
- [A10:2025 — Mishandling of Exceptional Conditions](#a102025-—-mishandling-of-exceptional-conditions)
- [Revision checklist](#revision-checklist)
- [Reference](#reference)

This file follows the official OWASP **Top 10:2025** release. The Top 10 is an awareness document, not a complete security standard. A risk outside the list can still be important.

Official source: https://top10.owasp.org/

## A01:2025 — Broken Access Control

### 1. Simple explanation
A user can access data or perform an action they are not allowed to access.

### 2. Vulnerable code
```javascript
app.get("/orders/:id", requireLogin, async (req, res) => {
  const order = await Order.findById(req.params.id); // no ownership check
  res.json(order);
});
```

### 3. Secure code
```javascript
app.get("/orders/:id", requireLogin, async (req, res) => {
  const order = await Order.findOne({
    _id: req.params.id,
    ownerId: req.user.id
  });
  if (!order) return res.sendStatus(404);
  return res.json(order);
});
```

### 4. How to test the fix
Create Alice and Bob test accounts. Alice can read her order but cannot read Bob's by changing the ID. Repeat for update and delete routes.

---

## A02:2025 — Security Misconfiguration

### 1. Simple explanation
A setting is missing, weak or left at an unsafe default. Examples include debug mode in production, public storage or overly permissive CORS.

### 2. Vulnerable code
```javascript
app.use((error, req, res, next) => {
  res.status(500).send(error.stack); // leaks internal details
});
```

### 3. Secure code
```javascript
app.use((error, req, res, next) => {
  logger.error({ requestId: req.id, error });
  res.status(500).json({ error: "Something went wrong", requestId: req.id });
});
```

Keep detailed diagnostics in protected logs. Review production configuration, headers, CORS, cloud permissions and unnecessary services.

### 4. How to test the fix
Trigger a controlled test error. Confirm the client sees a generic message and request ID, while protected logs contain useful diagnostics without secrets.

---

## A03:2025 — Software Supply Chain Failures

### 1. Simple explanation
Packages, build tools, source repositories and release systems can introduce risk even when your own code is safe.

### 2. Vulnerable practice
```bash
# Risky habit: install unreviewed dependencies and ignore the lockfile.
npm install some-unreviewed-package
```

### 3. Secure practice
```bash
npm ci
npm audit
npm ls --all
```

Review package names and maintainers, scan dependencies, pin CI actions to reviewed immutable references, protect publishing credentials and verify release provenance where supported.

### 4. How to test the fix
Run a dependency scan on a test branch. Review a vulnerable dependency, update or remove it, run tests and rerun the scan. Confirm untrusted pull requests cannot publish releases.

---

## A04:2025 — Cryptographic Failures

### 1. Simple explanation
Sensitive data is not protected properly. Examples include plain-text passwords, weak algorithms, exposed keys or unencrypted network traffic.

### 2. Vulnerable code
```javascript
await users.insert({ email, password: req.body.password });
```

### 3. Secure code
```javascript
import argon2 from "argon2";

const passwordHash = await argon2.hash(req.body.password, {
  type: argon2.argon2id
});
await users.insert({ email, passwordHash });
```

Use TLS for network traffic, password hashing for passwords, authenticated encryption for data that must be decrypted, and a managed key store for keys.

### 4. How to test the fix
Inspect a fake test account in the database; confirm the original password is not stored. Verify good and bad passwords. Tamper with test ciphertext and confirm authentication fails.

---

## A05:2025 — Injection

### 1. Simple explanation
Untrusted data is treated as part of a command or query. Examples include SQL injection, command injection and XSS.

### 2. Vulnerable code
```javascript
const sql = `SELECT * FROM users WHERE email = '${email}'`;
db.query(sql);
```

### 3. Secure code
```javascript
db.query("SELECT * FROM users WHERE email = ?", [email]);
```

Use placeholders supported by your database driver. Avoid shell commands with untrusted input. Render browser text safely and sanitize rich HTML when required.

### 4. How to test the fix
Use a local test database. Submit normal text and SQL metacharacters. Confirm input is treated as data and cannot change query structure. For XSS, confirm test HTML is not executed.

---

## A06:2025 — Insecure Design

### 1. Simple explanation
The design does not include the security controls required for its purpose. The weakness may exist before code is written.

### 2. Vulnerable design
A payment system allows unlimited transfers and has no duplicate-request protection, approval rules or transaction limits.

### 3. Secure design
Define security requirements before coding: transaction limits, user authorization, idempotency, approval for high-risk actions, audit events and abuse monitoring.

### 4. How to test the fix
Test transfer limits, duplicate requests, unauthorized recipients and interrupted transactions. Confirm every design requirement has a test.

---

## A07:2025 — Authentication Failures

### 1. Simple explanation
The application does not reliably verify identity or protect sessions. Examples include weak password reset, missing rate limits and insecure session handling.

### 2. Vulnerable code
```javascript
if (user.password === req.body.password) {
  res.cookie("session", user.id);
  res.sendStatus(200);
}
```

### 3. Secure code
Use password-hash verification and a maintained session library. Rotate the session ID after login, use HttpOnly/Secure/SameSite cookies, rate-limit login and add MFA where appropriate.

```javascript
const valid = await argon2.verify(user.passwordHash, req.body.password);
if (!valid) return res.sendStatus(401);

req.session.regenerate((err) => {
  if (err) return next(err);
  req.session.userId = user.id;
  res.sendStatus(200);
});
```

Configure session middleware and a production session store correctly before using this route.

### 4. How to test the fix
Test correct/incorrect passwords, expired sessions, logout, rate limits and MFA. Confirm the old session ID is invalid after logout and rotation.

---

## A08:2025 — Software or Data Integrity Failures

### 1. Simple explanation
Software, updates, code or data are trusted without checking whether they are genuine and unchanged.

### 2. Vulnerable practice
A deployment pipeline deploys an artifact from an untrusted build without checking its origin or integrity.

### 3. Secure practice
Protect source branches and CI credentials, restrict release permissions, verify artifact signatures or attestations where supported, and review build/deployment changes.

### 4. How to test the fix
Verify a test artifact's signature or attestation. Alter a copy and confirm verification fails. Confirm an unapproved branch cannot publish a release.

---

## A09:2025 — Security Logging and Alerting Failures

### 1. Simple explanation
Important security events are not recorded or monitored, so attacks may go unnoticed. Logs must not expose passwords, tokens or unnecessary personal data.

### 2. Vulnerable code
```javascript
app.post("/login", (req, res) => {
  console.log(req.body); // may log the password
  res.sendStatus(200);
});
```

### 3. Secure code
```javascript
logger.info({
  event: "login_attempt",
  accountId: user?.id ?? "unknown",
  outcome: "failure",
  requestId: req.id
});
```

Centralize security events, restrict log access, define retention and alert on suspicious patterns.

### 4. How to test the fix
Perform successful and failed test logins. Confirm useful events are logged but the fake password and session token are not. Trigger a test alert and confirm it reaches its owner.

---

## A10:2025 — Mishandling of Exceptional Conditions

### 1. Simple explanation
The application responds unsafely to unexpected errors or partial failures. It may expose internal details, leave data inconsistent or accidentally allow access.

### 2. Vulnerable code
```javascript
app.get("/admin", async (req, res) => {
  try {
    if (await checkAdmin(req.user)) return res.send("Admin");
  } catch {
    return res.send("Admin"); // fails open
  }
  res.sendStatus(403);
});
```

### 3. Secure code
```javascript
app.get("/admin", async (req, res) => {
  try {
    if (!req.user || !(await checkAdmin(req.user))) {
      return res.sendStatus(403);
    }
    return res.send("Admin");
  } catch (error) {
    logger.error({ error, requestId: req.id });
    return res.sendStatus(503);
  }
});
```

If a required permission check fails, do not grant access. Use database transactions for multi-step updates that must remain consistent.

### 4. How to test the fix
Mock the authorization service to return false and then to throw an error. Both cases must deny access. Simulate a transaction failure and confirm partial changes are rolled back.

---

## Revision checklist

- [ ] I can explain each 2025 category in my own words.
- [ ] I can identify a JavaScript or design example.
- [ ] I can describe a prevention control.
- [ ] I can describe positive and negative tests.

## Reference

Official OWASP Top 10:2025: https://top10.owasp.org/
