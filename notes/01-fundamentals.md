# 01 — Cybersecurity Fundamentals

## Table of Contents

- [1. HTTPS and TLS](#1-https-and-tls)
- [2. Sessions](#2-sessions)
- [3. HttpOnly, Secure and SameSite cookie attributes](#3-httponly-secure-and-samesite-cookie-attributes)
- [4. Same-Origin Policy (SOP)](#4-same-origin-policy-sop)
- [5. CORS and preflight requests](#5-cors-and-preflight-requests)
- [6. Input validation](#6-input-validation)
- [7. Output encoding](#7-output-encoding)
- [Beginner self-check](#beginner-self-check)
- [Quick revision](#quick-revision)


## 1. HTTPS and TLS

### 1. Simple explanation

HTTPS is the secure version of HTTP. It protects communication between your browser and a server.

TLS provides three important protections:
- **Encryption:** Prevents attackers from reading data.
- **Integrity:** Prevents attackers from secretly modifying data.
- **Authentication:** Helps verify that you are communicating with the correct server.

TLS does not fix insecure application logic, XSS, weak passwords or broken permissions.

### 2. Vulnerable code or configuration

This sends a request without TLS:

```javascript
// Insecure for sending credentials or private information.
fetch("http://example.test/api/login", {
  method: "POST",
  body: JSON.stringify({ username, password })
});
```

### 3. Secure code or configuration

Use HTTPS and configure the server with a valid certificate. In browser code:

```javascript
await fetch("https://example.test/api/login", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ username, password })
});
```

### 4. How to test the fix

1. Run the app using a local HTTPS development certificate or a trusted test environment.
2. Confirm the connection uses TLS and the certificate matches the hostname.
3. Confirm HTTP is redirected to HTTPS in the deployed environment.
4. Confirm cookies containing session identifiers use the Secure attribute.

**Expected result:** the browser shows a valid HTTPS connection. Do not treat a browser warning or a self-signed untrusted certificate as a successful production test.

---

## 2. Sessions

### 1. Simple explanation

HTTP requests are independent. A session lets a server remember that a user has logged in.

After successful login:
1. The server creates a session.
2. The server sends a session identifier in a cookie.
3. The browser sends the cookie with eligible requests.
4. The server uses the identifier to find the session.
5. Logout or expiry invalidates the session.

The session ID is like a temporary wristband. Whoever possesses a valid session ID may be able to act as that user, so protect it like a password.

### 2. Vulnerable code

This example sets a session cookie without protective attributes:

```javascript
// Intentionally incomplete/unsafe cookie example.
res.cookie("session_id", sessionId);
```

Without suitable attributes, the cookie may be exposed to risks such as JavaScript access or transmission over an unencrypted connection.

```javascript
res.cookie("sessionId", "abc123", {
  httpOnly: false,
  secure: false,
  sameSite: "none"
});
```

**Why is this risky?**
- ***httpOnly:*** false – JavaScript can read the cookie.
- ***secure:*** false – Cookie can be sent over HTTP.
- ***sameSite:*** "none" – Allows cross-site cookie sending. Without Secure, modern browsers may reject it.
  
### 3. Secure code

A typical production cookie configuration is:

```javascript
res.cookie("__Host-session", sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  path: "/",
  maxAge: 30 * 60 * 1000
});
```

**Why is this safer?**
- ***httpOnly:*** true – JavaScript cannot access the cookie.
- ***secure:*** true – Cookie is sent only over HTTPS.
- ***sameSite:*** strict – Cookie is generally not sent with cross-site requests.

### 4. How to test the fix

**Test 1:**
1. Open browser developer tools
2. Open your website.
3. Press F12.
4. Go to Application → Storage → Cookies.
5. Select your website.

<img width="982" height="309" alt="image" src="https://github.com/user-attachments/assets/650069d2-22b3-4623-8716-b335caf32dbc" />

**Test 2:** Check HttpOnly using JavaScript

Open browser Console:

```javascript
document.cookie
```

Expected: sessionId should not appear in the result.

**Test 3:** Check Secure and SameSite

In the browser's Application → Cookies section, verify:
- Secure is enabled.
- SameSite is Strict or Lax, according to your application requirements.

**Test 4:** Check server response

```javascript
curl -I https://example.com
```

```javascript
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Strict
```
---

## 3. HttpOnly, Secure and SameSite cookie attributes

### 1. Simple explanation

These are cookie attributes. They do different jobs:

- **HttpOnly:** prevents JavaScript from reading the cookie through `document.cookie`.
- **Secure:** tells the browser to send the cookie only over HTTPS.
- **SameSite:** controls when the browser sends the cookie in cross-site contexts.

HttpOnly is not encryption. The browser can still attach an HttpOnly cookie to an eligible request.

### 2. Vulnerable code

```javascript
// Intentionally weak: JavaScript can read this cookie,
// and it lacks Secure and SameSite settings.
res.cookie("session_id", sessionId);
```

### 3. Secure code

```javascript
res.cookie("__Host-session", sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  path: "/"
});
```

Choose SameSite deliberately. `Strict`, `Lax` and `None` have different effects. Cross-site cookie use with `SameSite=None` requires `Secure` and may still be restricted by browser privacy settings. SameSite is defence in depth, not a replacement for a CSRF strategy.

### 4. How to test the fix

1. Inspect the cookie in browser developer tools.
2. Confirm the attributes are present.
3. Check that JavaScript cannot read the HttpOnly cookie.
4. Confirm an eligible same-site API request still includes it.
5. Test your actual cross-site login/SSO flow before choosing Strict or Lax.

---

## 4. Same-Origin Policy (SOP)

### 1. Simple explanation

An **origin** is the combination of:
- Protocol (http or https)
- Hostname
- Port

For example, `https://shop.example.test` and `https://api.example.test` are different origins.

The browser's Same-Origin Policy limits how JavaScript from one origin can read data from another origin.

Important: SOP does **not** block every cross-origin request from being sent. A form or image can often cause a request to another site even though the page cannot read the response.

### 2. Vulnerable assumption

```javascript
// Incorrect security assumption:
// "The browser has SOP, so this bank transfer request is safe."
fetch("https://bank.example.test/api/transfer", {
  method: "POST",
  credentials: "include",
  body: JSON.stringify({ amount: 100 })
});
```

SOP is not an authorization check and does not stop every kind of cross-site request.

### 3. Secure approach

Protect sensitive server actions with authentication, authorization, CSRF defences where cookie authentication is used, and appropriate cookie settings. Use CORS only when a different origin genuinely needs browser access to the API.

### 4. How to test the fix

1. Run two local sites on different ports, for example `http://localhost:3000` and `http://localhost:4000`.
2. From the first site, use JavaScript to fetch a resource from the second.
3. Observe that the browser may send a request but JavaScript cannot read the response unless the second server permits it through CORS.
4. Compare with a same-origin request.
5. Do not conclude that SOP alone prevents CSRF.

---

## 9. CORS and preflight requests

### 1. Simple explanation

CORS means Cross-Origin Resource Sharing. It is a browser-enforced mechanism that lets an API say which other origins may read its responses.

For certain cross-origin requests, the browser first sends an **OPTIONS preflight** request. It asks the server whether the real method and headers are allowed.

A preflight is commonly triggered by methods such as PUT or DELETE, or by non-simple headers such as `Authorization` or `X-CSRF-Token`.

CORS is not authentication, authorization or a complete CSRF defence.

### 2. Vulnerable configuration

This allows any website to read responses from the API:

```javascript
// Unsafe for a private API.
app.use(cors({
  origin: "*",
  credentials: true
}));
```

Also, browsers reject wildcard origin when credentialed CORS access is used. Do not solve this by reflecting every Origin header.

### 3. Secure code

For an API that should be read by one known frontend origin:

```javascript
import cors from "cors";

const allowedOrigins = new Set([
  "https://app.example.test"
]);

app.use(cors({
  origin(origin, callback) {
    // Requests without an Origin header are not browser CORS requests.
    // Decide separately whether non-browser clients are allowed.
    if (!origin || allowedOrigins.has(origin)) {
      return callback(null, true);
    }

    return callback(new Error("Origin not allowed"));
  },
  credentials: true,
  methods: ["GET", "POST", "PUT", "PATCH", "DELETE"],
  allowedHeaders: ["Content-Type", "X-CSRF-Token", "Authorization"]
}));
```

Use exact trusted origins. Configure credentials only when cookie-based cross-origin requests are required. The server must still authenticate and authorize every sensitive operation.

### 4. How to test the fix

1. Start the API and frontend on different local ports.
2. Send a request from the allowed frontend origin; confirm the response has the expected CORS headers.
3. Send a request from an untrusted test origin; confirm browser JavaScript cannot read the response.
4. Send a request that uses `X-CSRF-Token`; inspect the OPTIONS preflight in developer tools.
5. Confirm the server allows only the required origin, method and headers.
6. Test API authentication and authorization separately.

---

## 10. Input validation

### 1. Simple explanation

Input validation checks that data has the type, format, size and range the application expects.

For example, an age field should contain a reasonable number, not an entire paragraph.

Client-side validation improves user experience. Server-side validation is essential because an attacker can bypass the frontend and call the API directly.

### 2. Vulnerable code

```javascript
app.post("/api/age", (req, res) => {
  // Unsafe: trusts input without checking it.
  const age = req.body.age;
  saveAge(age);
  res.sendStatus(200);
});
```

### 3. Secure code

A simple JavaScript check:

```javascript
function isValidAge(value) {
  return Number.isInteger(value) && value >= 0 && value <= 120;
}

app.post("/api/age", (req, res) => {
  const { age } = req.body;

  if (!isValidAge(age)) {
    return res.status(400).json({ error: "Invalid age" });
  }

  saveAge(age);
  return res.sendStatus(200);
});
```

For larger applications, use a schema validation library such as Zod or Joi. Validate on the server, allow only expected fields, set request size limits and reject unexpected data.

### 4. How to test the fix

1. Send `{ "age": 25 }`; expect success.
2. Send `{ "age": -5 }`; expect HTTP 400.
3. Send `{ "age": 999 }`; expect HTTP 400.
4. Send `{ "age": "twenty" }`; expect HTTP 400.
5. Send a missing age or an unexpected object; expect rejection.

---

## 11. Output encoding

### 1. Simple explanation

Output encoding makes data safe for the place where it will be displayed.

For example, a comment should normally appear as text. It should not become HTML or JavaScript that the browser executes.

The correct encoding depends on the context: HTML text, HTML attribute, JavaScript, CSS and URL contexts are different. Do not try to solve every context with one generic escape function.

### 2. Vulnerable code

```javascript
// Unsafe: inserts untrusted text as HTML.
document.querySelector("#message").innerHTML = userComment;
```

### 3. Secure code

For plain text, use `textContent`:

```javascript
document.querySelector("#message").textContent = userComment;
```

In React, normal JSX text rendering also escapes values:

```jsx
function Message({ userComment }) {
  return <p>{userComment}</p>;
}
```

If rich HTML is a real requirement, sanitize it with a maintained HTML sanitizer such as DOMPurify and use a suitable Content Security Policy as an additional layer.

### 4. How to test the fix

1. Set the test comment to `<img src=x onerror=alert(1)>`.
2. Render it using the vulnerable `innerHTML` example in an isolated local page.
3. Observe that the unsafe example can execute the event handler.
4. Render the same text using `textContent` or normal React JSX.
5. Confirm the input appears literally as text and no alert runs.

---

## Beginner self-check

Try to answer these without looking:

1. What is the difference between an IP address and a port?
2. What does TLS protect, and what does it not protect?
3. What does HttpOnly do? Is it encryption?
4. Can a browser send an HttpOnly cookie without JavaScript reading it?
5. Does SOP block every cross-origin request?
6. What is the purpose of a CORS preflight?
7. Why must input validation happen on the server?
8. Why is `textContent` safer than assigning untrusted input to `innerHTML`?

## Quick revision

- HTTPS uses TLS to protect data in transit.
- A session ID identifies a logged-in session and must be protected.
- HttpOnly blocks JavaScript access to a cookie; the browser can still send it.
- Secure restricts cookie transmission to HTTPS.
- SameSite affects cross-site cookie sending.
- SOP restricts cross-origin reading; it does not block every cross-origin request.
- CORS controls which origins can read certain cross-origin responses.
- Validate untrusted input on the server.
- Encode output for the context in which it is displayed.
