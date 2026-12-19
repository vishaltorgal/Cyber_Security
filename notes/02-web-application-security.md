# 02 — Web Application Security

This section explains common vulnerabilities in web applications. The examples are designed for local learning and use fake data only.

## Table of Contents

- [1. Cross-Site Scripting (XSS)](#1-cross-site-scripting-xss)
- [2. Cross-Site Request Forgery (CSRF)](#2-cross-site-request-forgery-csrf)
- [3. SQL and NoSQL injection](#3-sql-and-nosql-injection)
- [4. Server-Side Request Forgery (SSRF)](#4-server-side-request-forgery-ssrf)
- [5. File upload security](#5-file-upload-security)
- [6. Path traversal](#6-path-traversal)
- [7. Open redirect](#7-open-redirect)
- [8. Clickjacking](#8-clickjacking)
- [9. Security headers and Content Security Policy (CSP)](#9-security-headers-and-content-security-policy-csp)
- [Beginner self-check](#beginner-self-check)

---

## 1. Cross-Site Scripting (XSS)

### 1. Simple explanation

XSS happens when untrusted content is treated as executable content in another user's browser. An attacker may be able to run JavaScript with the privileges of the vulnerable website.

A comment should be displayed as text. If the application treats it as HTML containing an event handler, the browser may execute it.

### 2. Vulnerable code

Run only in a local HTML page:

```html
<div id="comment"></div>
<script>
  const comment = '<img src=x onerror="alert(\'XSS\')">';
  // Vulnerable: parses the input as HTML.
  document.querySelector("#comment").innerHTML = comment;
</script>
```

### 3. Secure code

For plain text:

```javascript
const comment = '<img src=x onerror="alert(\'XSS\')">';
document.querySelector("#comment").textContent = comment;
```

For React, use normal JSX:

```jsx
function Comment({ text }) {
  return <p>{text}</p>;
}
```

When rich HTML is required, sanitize it with DOMPurify before using `dangerouslySetInnerHTML`. Validate URL protocols separately. CSP is useful defence in depth, not a replacement for safe rendering.

### 4. How to test the fix

1. Create a local test page.
2. Enter the harmless event-handler payload shown above.
3. Test the vulnerable version and observe the alert.
4. Replace `innerHTML` with `textContent`.
5. Reload and enter the same test string.
6. Confirm it is displayed as text and no alert appears.

**Interview point:** React escapes normal JSX text values, but unsafe HTML sinks and unsafe URL handling can still cause XSS.

---

## 2. Cross-Site Request Forgery (CSRF)

### 1. Simple explanation

CSRF tricks a user's browser into sending an unwanted request to a website where the user is already logged in.

Example: the victim is signed in to a banking site. They visit an attacker's page. That page tries to make the victim's browser submit a transfer request to the bank.

The attacker may not need to read the session cookie. The browser can automatically attach eligible cookies.

### 2. Vulnerable code

```javascript
// Vulnerable pattern: a cookie-authenticated state-changing route
// checks login but has no CSRF protection.
app.post("/transfer", requireLogin, async (req, res) => {
  await transferMoney(req.user.id, req.body.to, req.body.amount);
  res.sendStatus(200);
});
```

### 3. Secure code

For cookie-based authentication, use a maintained CSRF protection library appropriate to your framework, plus suitable SameSite cookie settings and Origin/Referer validation where applicable.

Illustrative route using a CSRF middleware that has already been correctly configured:

```javascript
app.post(
  "/transfer",
  requireLogin,
  verifyCsrfToken,
  validateTransfer,
  async (req, res) => {
    await transferMoney(
      req.user.id,
      req.body.to,
      req.body.amount
    );
    res.sendStatus(200);
  }
);
```

The `verifyCsrfToken` middleware must use a real, securely configured token mechanism. It is a placeholder name here, not a built-in Express function.

A CSRF token can be bound to the user's session or implemented with a carefully designed signed double-submit cookie pattern. The frontend usually sends the token in a custom header. Do not assume that merely storing a random string in a cookie makes a complete CSRF defence.

### 4. How to test the fix

1. Run your application locally with cookie-based login.
2. Sign in with a fake test account.
3. Submit a valid transfer request with the expected CSRF token; expect success.
4. Repeat without the token; expect HTTP 403.
5. Repeat with an incorrect token; expect HTTP 403.
6. Test a request from an untrusted local origin.
7. Confirm GET routes do not perform state-changing actions.

**Remember:** SOP restricts cross-origin reading; it does not prevent every cross-origin request from being sent. CORS is not a substitute for CSRF protection.

---

## 3. SQL and NoSQL injection

### 1. Simple explanation

Injection happens when an application mixes untrusted data into a command or query. The data is then interpreted as part of the command.

- SQL injection targets SQL statements.
- NoSQL injection targets query structures or operators in NoSQL databases.

### 2. Vulnerable code

SQL string concatenation:

```javascript
// Intentionally vulnerable example. Do not use with real data.
const sql = `SELECT * FROM users WHERE email = '${email}'`;
db.query(sql);
```

Unsafe MongoDB query construction:

```javascript
// Intentionally vulnerable: accepts an object where a string is expected.
const user = await User.findOne({
  email: req.body.email,
  password: req.body.password
});
```

This second example also illustrates a separate design error: passwords must not be compared as plain text.

### 3. Secure code

For PostgreSQL, use parameterized placeholders:

```javascript
const result = await pool.query(
  "SELECT id, email, password_hash FROM users WHERE email = $1",
  [email]
);
```

For MongoDB, validate the type and construct the query yourself:

```javascript
if (typeof req.body.email !== "string") {
  return res.status(400).json({ error: "Invalid email" });
}

const user = await User.findOne({
  email: req.body.email
});
```

Then verify the submitted password against a stored password hash using a password-hashing library such as Argon2id or bcrypt. Do not store or query a plain-text password.

### 4. How to test the fix

1. Use a local test database with fake records.
2. Submit a normal email; expect the matching record.
3. Submit a quote and SQL-like text as the email; expect it to be treated as data, not query syntax.
4. For a JSON API, submit an object where a string is expected; expect HTTP 400.
5. Confirm the secure query returns only the intended records.
6. Check database logs to confirm the query structure remains parameterized.

**Note:** Placeholder syntax depends on the database driver. PostgreSQL commonly uses `$1`; MySQL drivers commonly use `?`.

---

## 4. Server-Side Request Forgery (SSRF)

### 1. Simple explanation

SSRF happens when an attacker tricks your server into making a network request to a location the attacker chooses.

This matters because a server may be able to reach internal services that public users cannot reach directly.

Example: a URL preview feature accepts any URL and fetches it from the backend. An attacker may try to make the backend contact an internal service.

### 2. Vulnerable code

```javascript
// Intentionally vulnerable pattern.
// Never fetch an arbitrary user-provided URL in a real service.
app.get("/preview", async (req, res) => {
  const response = await fetch(req.query.url);
  res.send(await response.text());
});
```

### 3. Secure code

The safest design is to avoid arbitrary server-side fetching. If the feature only needs known public hosts, use a strict allowlist and a dedicated fetch service.

A basic URL policy example:

```javascript
const allowedHosts = new Set(["docs.example.test"]);

function validatePreviewUrl(input) {
  const url = new URL(input);

  if (url.protocol !== "https:") {
    throw new Error("Only HTTPS URLs are allowed");
  }

  if (!allowedHosts.has(url.hostname.toLowerCase())) {
    throw new Error("Host is not allowed");
  }

  if (url.username || url.password) {
    throw new Error("URL credentials are not allowed");
  }

  return url;
}
```

This is only an initial allowlist check, not a complete SSRF defence. A real fetcher must also control DNS resolution, reject loopback/private/link-local IP addresses, re-check every redirect, prevent DNS rebinding, set timeouts and response-size limits, and enforce network-level egress restrictions.

### 4. How to test the fix

1. Use a local mock service and fake hostnames in a controlled lab.
2. Submit an allowed HTTPS hostname; expect the URL policy to accept it.
3. Submit an unapproved hostname; expect rejection before a network request.
4. Try HTTP instead of HTTPS; expect rejection.
5. Test redirect handling with a local mock redirect server.
6. Confirm private and loopback destinations are blocked by the complete fetch service.

Do not test SSRF using real cloud metadata endpoints or systems you do not own.

---

## 5. File upload security

### 1. Simple explanation

File upload vulnerabilities happen when an application trusts uploaded files too much.

A file name or browser-provided MIME type is not proof that the file is safe. An attacker may upload a file with a misleading extension, huge size or malicious content.

### 2. Vulnerable code

```javascript
app.post("/upload", upload.single("file"), (req, res) => {
  // Vulnerable: trusts the original filename and makes no checks.
  fs.renameSync(req.file.path, "./public/uploads/" + req.file.originalname);
  res.send("Uploaded");
});
```

This can lead to path traversal, unsafe public hosting or storage of unexpected file types.

### 3. Secure code

Use several layers:
- Allow only required file types.
- Limit file size.
- Check file content/signature, not only its claimed MIME type.
- Generate a random server-side filename.
- Store files outside the public web root or in private object storage.
- Scan files where appropriate.
- Serve downloads with safe content headers and authorization.

Illustrative Express/Multer setup with a conservative size cap and server-generated name:

```javascript
import multer from "multer";
import crypto from "node:crypto";

const upload = multer({
  storage: multer.diskStorage({
    destination: "./private-uploads",
    filename: (_req, _file, callback) => {
      callback(null, crypto.randomUUID());
    }
  }),
  limits: {
    fileSize: 2 * 1024 * 1024,
    files: 1
  }
});

app.post("/upload", requireLogin, upload.single("file"), async (req, res) => {
  if (!req.file) {
    return res.status(400).json({ error: "File is required" });
  }

  // Add content-signature validation and malware scanning here
  // before the file is made available to other users.
  await validateFileContent(req.file.path);

  return res.status(201).json({ message: "Upload received" });
});
```

`validateFileContent` is an application function to implement using a maintained file-signature library. Do not assume Multer's file filter or the browser MIME type proves the content is safe.

### 4. How to test the fix

1. Upload an allowed small test file; expect success after content validation.
2. Upload a file larger than 2 MB; expect rejection.
3. Upload a renamed executable or HTML file; expect rejection by content validation.
4. Try a filename containing path separators; confirm the server-generated filename is used.
5. Confirm files are not directly executable or publicly accessible.
6. Confirm one user cannot download another user's private file without authorization.

---

## 6. Path traversal

### 1. Simple explanation

Path traversal happens when an attacker manipulates a file path to make an application read or write outside its intended folder.

A common path component used in traversal attempts is `..`, which means “parent directory”.

### 2. Vulnerable code

```javascript
// Intentionally vulnerable: joins an untrusted path to a directory.
app.get("/download", (req, res) => {
  const filePath = path.join("./public/files", req.query.name);
  res.sendFile(path.resolve(filePath));
});
```

### 3. Secure code

Map a user-facing ID to a known server-side file record rather than accepting a path:

```javascript
app.get("/download/:id", requireLogin, async (req, res) => {
  const file = await findFileRecord(req.params.id, req.user.id);

  if (!file) {
    return res.sendStatus(404);
  }

  // The stored path is server-controlled and access was checked.
  return res.download(file.storagePath, file.downloadName);
});
```

If accepting a name is unavoidable, resolve the final path and verify it remains inside the intended directory. Also enforce authorization and avoid following attacker-controlled symlinks.

### 4. How to test the fix

1. Create a test file inside the allowed download folder.
2. Download it using its authorized record ID; expect success.
3. Use a fake ID belonging to another test user; expect denial.
4. Submit traversal-like input such as `../secret.txt`; expect rejection or not found.
5. Confirm no file outside the intended storage directory is returned.

---

## 7. Open redirect

### 1. Simple explanation

An open redirect happens when a trusted website redirects a user to a destination supplied by an attacker.

Attackers may use a trusted-looking link to send people to a fake login page.

### 2. Vulnerable code

```javascript
app.get("/redirect", (req, res) => {
  // Vulnerable: redirects to any user-supplied destination.
  res.redirect(req.query.next);
});
```

### 3. Secure code

Prefer named internal destinations instead of accepting arbitrary URLs:

```javascript
const destinations = {
  dashboard: "/dashboard",
  help: "/help"
};

app.get("/redirect", (req, res) => {
  const destination = destinations[req.query.next] ?? "/";

  res.redirect(destination);
});
```

This keeps redirects on known application paths. If external redirects are necessary, validate against a strict allowlist of complete trusted origins.

### 4. How to test the fix

1. Request `/redirect?next=dashboard`; expect `/dashboard`.
2. Request `/redirect?next=help`; expect `/help`.
3. Request `/redirect?next=https://attacker.example`; expect the safe default.
4. Try a protocol-relative URL such as `//attacker.example`; expect the safe default.

---

## 8. Clickjacking

### 1. Simple explanation

Clickjacking tricks a user into clicking something on a website without realizing what they are clicking. A common technique is to load the target site inside a hidden or disguised frame.

### 2. Vulnerable configuration

A sensitive application that permits any site to frame it may be exposed:

```http
Content-Security-Policy: frame-ancestors *
```

### 3. Secure configuration

For a page that should not be embedded:

```http
Content-Security-Policy: frame-ancestors 'none'
```

If the application must be framed by its own origin:

```http
Content-Security-Policy: frame-ancestors 'self'
```

Configure this as an HTTP response header. `X-Frame-Options: DENY` can provide legacy browser support, but CSP `frame-ancestors` is the modern control. Do not rely on JavaScript frame-busting alone.

### 4. How to test the fix

1. Run the app locally.
2. Create a separate local HTML page that tries to embed it in an iframe.
3. Load the embedding page.
4. Inspect the browser console and response headers.
5. Confirm the browser refuses to display the page in the frame when `frame-ancestors 'none'` is set.

---

## 9. Security headers and Content Security Policy (CSP)

### 1. Simple explanation

Security headers let a server tell the browser how to handle content and features.

Examples include:
- Content-Security-Policy (CSP): limits where scripts and other resources can load from.
- Strict-Transport-Security (HSTS): tells browsers to use HTTPS for a site for a configured period.
- X-Content-Type-Options: `nosniff`: prevents MIME sniffing in supported contexts.
- Referrer-Policy: controls how much referrer information is sent.
- Permissions-Policy: controls access to selected browser features.

CSP is a defence-in-depth control. It does not make unsafe HTML rendering safe by itself.

### 2. Vulnerable configuration

A weak CSP that allows scripts from anywhere provides little protection:

```http
Content-Security-Policy: script-src *
```

Avoid broad script allowances and avoid `unsafe-inline` unless you understand the trade-offs and have a migration plan.

### 3. Secure configuration

A possible starting point for a simple site with no inline scripts:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
```

This is not a universal copy-and-paste policy. Real applications may need nonces or hashes for scripts, and explicit image, font, style, API and worker sources. Test in report-only mode first where possible, then tune the policy for the app.

### 4. How to test the fix

1. Add the headers in your local development server.
2. Inspect the page response in browser developer tools.
3. Load normal application pages and verify required assets still work.
4. Test a local page with a script source not permitted by the policy.
5. Confirm the browser blocks it and reports a CSP violation.
6. Check that no required application features are accidentally broken.

---

## Beginner self-check

1. Why can XSS run JavaScript in a victim's browser?
2. Does SOP stop all cross-origin requests?
3. Why does a cookie-authenticated application need CSRF protection?
4. Why is string concatenation dangerous in SQL?
5. What makes SSRF different from a browser-side request?
6. Why is a filename extension not enough to validate an upload?
7. Why should redirects use an allowlist?
8. What does CSP add, and why is it not a replacement for safe coding?
