# 05 — Backend and Infrastructure Security

## Table of Contents

- [1. Node.js security](#1-nodejs-security)
- [2. Express.js security](#2-expressjs-security)
- [3. Database security](#3-database-security)
- [4. Secrets management](#4-secrets-management)
- [5. Encryption and hashing](#5-encryption-and-hashing)
- [6. File and storage security](#6-file-and-storage-security)
- [7. Logging and monitoring](#7-logging-and-monitoring)
- [Beginner self-check](#beginner-self-check)

Backend security focuses on the code and services that process requests, store data and communicate with other systems. These examples use Node.js and Express.

## 1. Node.js security

### 1. Simple explanation

Node.js runs JavaScript outside the browser. A backend can access databases, files, network services and secrets, so a backend vulnerability can have a larger impact than a browser-only bug.

### 2. Vulnerable code

```javascript
import { exec } from "node:child_process";

app.get("/ping", (req, res) => {
  // Vulnerable: untrusted text is inserted into a shell command.
  exec("ping -c 1 " + req.query.host, (error, stdout) => {
    res.send(stdout);
  });
});
```

### 3. Secure code

Avoid shell execution for user input. If the requirement is to resolve a known hostname, use a purpose-built API and allowlist:

```javascript
import dns from "node:dns/promises";

const allowedHosts = new Set(["status.example.test"]);

app.get("/resolve-status-host", async (req, res) => {
  const host = req.query.host;

  if (typeof host !== "string" || !allowedHosts.has(host)) {
    return res.sendStatus(400);
  }

  const addresses = await dns.lookup(host, { all: true });
  return res.json({ addresses });
});
```

Do not turn this into a general-purpose network scanner. For process execution that is genuinely needed, avoid a shell, use a fixed executable and pass validated arguments as an array.

### 4. How to test the fix

1. Start the service locally.
2. Request the approved hostname; expect the intended DNS result.
3. Request an unapproved hostname; expect HTTP 400.
4. Submit shell metacharacters in the hostname; expect rejection.
5. Review the code and confirm untrusted input is never concatenated into a shell command.

---

## 2. Express.js security

### 1. Simple explanation

Express is a Node.js web framework. Security depends on how routes, middleware, cookies, headers, request bodies and errors are configured.

### 2. Vulnerable code

```javascript
app.use(express.json()); // no request size limit
app.get("/debug", (req, res) => {
  res.json({ env: process.env }); // exposes secrets
});
```

### 3. Secure code

```javascript
import helmet from "helmet";

app.disable("x-powered-by");
app.use(helmet());
app.use(express.json({ limit: "100kb" }));

app.get("/health", (_req, res) => {
  res.json({ status: "ok" });
});

// Keep internal configuration and environment variables private.
```

Add authentication, authorization, rate limits, schema validation, secure cookies and safe error handling as required. Helmet defaults may need to be tuned for your application; test your CSP and other headers.

### 4. How to test the fix

1. Inspect response headers; confirm the expected Helmet headers.
2. Send an oversized JSON body; expect a controlled 413 or validation error.
3. Request the health route; confirm it returns only non-sensitive status.
4. Search responses and logs for environment variables and secrets; none should appear.
5. Test all protected routes without and with credentials.

---

## 3. Database security

### 1. Simple explanation

The database stores important application information. Protect it with least privilege, safe query patterns, network restrictions, backups and encryption where appropriate.

### 2. Vulnerable configuration

```javascript
// Risky: application connects as a database superuser.
const connection = connect({
  user: "root",
  password: process.env.DB_PASSWORD
});
```

### 3. Secure configuration

Create a dedicated database identity with only the permissions the application needs:

```javascript
const connection = connect({
  user: process.env.APP_DB_USER,
  password: process.env.APP_DB_PASSWORD,
  database: process.env.APP_DB_NAME,
  host: process.env.APP_DB_HOST,
  ssl: { rejectUnauthorized: true }
});
```

The database account should not be a superuser. Use parameterized queries, private networking, managed credentials, encrypted backups and regular restore tests. The exact TLS options depend on the database driver and certificate setup.

### 4. How to test the fix

1. Connect using the application's database account.
2. Run the queries the application needs; confirm they succeed.
3. Attempt an administrative operation the application does not need; expect permission denied.
4. Verify database connections use TLS in the deployed environment.
5. Restore a backup into a separate test database and verify the data.

---

## 4. Secrets management

### 1. Simple explanation

A secret is a value that should not be public, such as a database password, API key, private key or signing secret.

Secrets must not be committed to Git, sent to the browser or written to logs.

### 2. Vulnerable code

```javascript
// Vulnerable: secret is hardcoded in source code.
const paymentApiKey = "sk_live_example_secret";
```

### 3. Secure code

Read secrets from an approved secret store or protected runtime configuration:

```javascript
const paymentApiKey = process.env.PAYMENT_API_KEY;

if (!paymentApiKey) {
  throw new Error("PAYMENT_API_KEY is not configured");
}
```

Environment variables are a delivery mechanism, not automatically a full secret manager. In production, prefer a platform secret store with access control, rotation, audit logs and short-lived credentials where supported. Never prefix a secret with a frontend-exposed variable prefix.

### 4. How to test the fix

1. Search the repository for test secret strings and accidental credentials.
2. Confirm the secret is not present in the built frontend bundle.
3. Start the service without the variable; expect a safe startup failure.
4. Configure a fake test secret in the local environment; expect the integration to work.
5. Rotate the test secret and confirm the application uses the new value.
6. If a real secret was committed, revoke/rotate it; deleting the line alone is not enough.

---

## 5. Encryption and hashing

### 1. Simple explanation

**Encryption** is reversible with the right key and is used to protect confidentiality. **Hashing** is designed to be one-way and is used for integrity checks or password verification.

Passwords need password hashing, not reversible encryption. Data encryption needs key management and an authenticated encryption mode.

### 2. Vulnerable code

```javascript
// Vulnerable: stores a password as reversible/plain text.
await saveUser({ email, password });
```

### 3. Secure code

For passwords, use a password-hashing library such as Argon2id:

```javascript
import argon2 from "argon2";

const passwordHash = await argon2.hash(password, {
  type: argon2.argon2id
});

await saveUser({ email, passwordHash });
```

For sensitive application data, use a vetted cryptography library and authenticated encryption such as AES-256-GCM with a unique nonce per encryption under a key. Keep encryption keys in a key-management service, not next to the ciphertext. Do not invent cryptographic formats.

### 4. How to test the fix

1. Register a fake account; inspect the database and confirm the password is not stored directly.
2. Verify the correct password; expect true.
3. Verify an incorrect password; expect false.
4. For encrypted data, encrypt and decrypt a test value; expect the original value.
5. Modify the ciphertext or authentication tag; decryption must fail.
6. Confirm keys are not committed or logged.

---

## 6. File and storage security

### 1. Simple explanation

Files may contain private information. Storage must enforce who can upload, read, change and delete each file.

A hard-to-guess URL is not an authorization mechanism.

### 2. Vulnerable code

```javascript
app.get("/files/:name", (req, res) => {
  // Vulnerable: public path and no owner check.
  res.sendFile(path.join(publicFolder, req.params.name));
});
```

### 3. Secure code

Use a file record, verify ownership, then stream from private storage:

```javascript
app.get("/files/:id", requireLogin, async (req, res) => {
  const file = await FileRecord.findOne({
    _id: req.params.id,
    ownerId: req.user.id
  });

  if (!file) return res.sendStatus(404);

  return streamPrivateObject(file.storageKey, res, {
    contentType: file.verifiedContentType,
    downloadName: file.safeDownloadName
  });
});
```

`streamPrivateObject` is a placeholder for your storage SDK. Store objects privately, use random keys, enforce ownership on every request and set safe download headers.

### 4. How to test the fix

1. Upload a fake private file as Alice.
2. Download it as Alice; expect success.
3. Request it as Bob; expect denial or not found.
4. Try a guessed or altered storage key; expect denial.
5. Confirm the bucket/container is not public.
6. Confirm deleted files cannot still be fetched through an old application URL.

---

## 7. Logging and monitoring

### 1. Simple explanation

Logs help teams understand what happened. Monitoring and alerts help detect suspicious behavior.

Logs should record useful security events without recording passwords, session IDs, bearer tokens or unnecessary personal information.

### 2. Vulnerable code

```javascript
app.post("/login", (req, res) => {
  console.log("Login request", req.body); // may log password
  res.sendStatus(200);
});
```

### 3. Secure code

Log an event and safe metadata, not the credentials:

```javascript
logger.info({
  event: "login_attempt",
  accountId: user?.id ?? "unknown",
  outcome: user ? "success" : "failure",
  requestId: req.id
});
```

Use structured logs, access controls, retention rules, time synchronization and alerting for unusual activity. Avoid logging full request bodies by default.

### 4. How to test the fix

1. Perform a successful and failed test login.
2. Inspect logs; confirm the event and outcome are recorded.
3. Search logs for the fake password, session cookie and access token; none should appear.
4. Confirm logs are accessible only to authorized operators.
5. Trigger a test alert and confirm it reaches the configured monitoring channel.

---

## Beginner self-check

1. Why should a Node.js app avoid passing untrusted input to a shell?
2. Why should a database user not be a superuser?
3. What is the difference between a secret and ordinary configuration?
4. Why do passwords need hashing rather than encryption?
5. Why is a hard-to-guess file URL not enough?
6. What should never appear in application logs?
