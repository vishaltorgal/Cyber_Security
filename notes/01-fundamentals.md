# 01 — Cybersecurity Fundamentals

These notes start with how a browser and server communicate. Read the topics in order. The examples are intentionally small.

> **Lab rule:** Run examples only on your own machine or in a lab where you have permission. Use sample data only.

## Table of Contents

- [1. Networking basics: client, server, IP address and port](#1-networking-basics-client-server-ip-address-and-port)
- [2. HTTP requests, responses, headers and methods](#2-http-requests-responses-headers-and-methods)
- [3. HTTPS and TLS](#3-https-and-tls)
- [4. DNS](#4-dns)
- [5. TCP/IP](#5-tcpip)
- [6. Cookies and sessions](#6-cookies-and-sessions)
- [7. HttpOnly, Secure and SameSite cookie attributes](#7-httponly-secure-and-samesite-cookie-attributes)
- [8. Same-Origin Policy (SOP)](#8-same-origin-policy-sop)
- [9. CORS and preflight requests](#9-cors-and-preflight-requests)
- [10. Input validation](#10-input-validation)
- [11. Output encoding](#11-output-encoding)
- [Beginner self-check](#beginner-self-check)
- [Quick revision](#quick-revision)

---

## 1. Networking basics: client, server, IP address and port

### 1. Simple explanation

A **client** asks for something. A **server** receives the request and sends a response. Your browser is usually the client; a website's computer is the server.

An IP address identifies a device on a network. A port identifies a service running on that device. For example, HTTPS commonly uses port 443.

Analogy: an IP address is a building address; a port is the apartment or office number.

### 2. Vulnerable code or configuration

A common mistake is exposing a development service to every network interface when it only needs to be available on your own computer.

```javascript
// Development server listens on every network interface.
// Do not do this unless you intentionally need network access.
server.listen(3000, "0.0.0.0");
```

### 3. Secure code or configuration

For a local-only exercise, bind to the loopback interface:

```javascript
server.listen(3000, "127.0.0.1", () => {
  console.log("Local server: http://127.0.0.1:3000");
});
```

In production, use an intentional network design, firewall rules and a reverse proxy. Binding to localhost is not a general production deployment recipe.

### 4. How to test the fix

1. Start the server with the secure example.
2. Open `http://127.0.0.1:3000` on the same computer.
3. Confirm it responds locally.
4. Check the server's listening address with your operating system's network tools.
5. Confirm it is not listening on all interfaces.

**Expected result:** the exercise server is reachable from the local computer only.

---

## 2. HTTP requests, responses, headers and methods

### 1. Simple explanation

HTTP is the set of rules browsers and servers use to exchange messages.

A request commonly contains:
- A method, such as GET or POST.
- A path, such as `/api/profile`.
- Headers, which describe the request.
- Sometimes a body, which carries data.

The server returns a status code, headers and sometimes a response body.

Common methods:
- GET: read data.
- POST: create or submit data.
- PUT/PATCH: update data.
- DELETE: delete data.

A status code is not a security control by itself. The server must still authenticate and authorize the request.

### 2. Vulnerable code

This example returns private data without checking who is asking:

```javascript
app.get("/api/profile", (req, res) => {
  // Vulnerable: no authentication or authorization check.
  res.json({ email: "person@example.test", plan: "premium" });
});
```

### 3. Secure code

Use authentication middleware and check that the user is allowed to access the requested resource:

```javascript
app.get("/api/profile", requireLogin, async (req, res) => {
  // The user ID comes from the verified server-side identity,
  // not from a user-controlled query parameter.
  const profile = await findProfileByUserId(req.user.id);

  if (!profile) {
    return res.sendStatus(404);
  }

  res.json(profile);
});
```

`requireLogin` and `findProfileByUserId` represent application functions that must be implemented correctly. Authentication alone does not replace authorization.

### 4. How to test the fix

1. Start the API locally.
2. Send GET `/api/profile` without a login.
3. Expect `401 Unauthorized` (or your documented unauthenticated response).
4. Sign in as a test user and send the request again.
5. Expect only that test user's profile.
6. Try another user's identifier if the route accepts one; expect access to be denied.

---

## 3. HTTPS and TLS

### 1. Simple explanation

HTTP sends messages between a browser and a server. HTTPS is HTTP protected by TLS.

TLS helps provide:
- **Confidentiality:** network observers cannot normally read the encrypted traffic.
- **Integrity:** changes to traffic in transit can be detected.
- **Server authentication:** the browser checks the server's certificate and hostname.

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

For an Express server behind a trusted HTTPS reverse proxy, configure HTTPS at the proxy and configure Express proxy trust narrowly for the actual deployment. Do not blindly trust arbitrary forwarded headers.

### 4. How to test the fix

1. Run the app using a local HTTPS development certificate or a trusted test environment.
2. Open the HTTPS address in the browser.
3. Inspect the browser security panel or network panel.
4. Confirm the connection uses TLS and the certificate matches the hostname.
5. Confirm HTTP is redirected to HTTPS in the deployed environment.
6. Confirm cookies containing session identifiers use the Secure attribute.

**Expected result:** the browser shows a valid HTTPS connection. Do not treat a browser warning or a self-signed untrusted certificate as a successful production test.

---

## 4. DNS

### 1. Simple explanation

DNS translates a human-friendly name such as `example.com` into an IP address that computers can use.

Think of DNS like a contacts list: you remember a name, and the contacts list helps find the number.

DNS is important for security because a user must reach the intended service, not an impostor.

### 2. Vulnerable code or configuration

A dangerous application pattern is trusting a hostname supplied by a user without checking where it resolves. This becomes especially important when the server fetches URLs; see the SSRF notes in [Web Application Security](02-web-application-security.md#server-side-request-forgery-ssrf).

```javascript
// Unsafe design: blindly trusting a user-provided hostname.
const hostname = req.query.host;
const result = await lookup(hostname);
```

### 3. Secure code or configuration

For an application feature that only needs to contact known services, use a fixed allowlist rather than accepting arbitrary hostnames:

```javascript
const ALLOWED_HOSTS = new Set([
  "status.example.test",
  "docs.example.test"
]);

function isAllowedHost(hostname) {
  return ALLOWED_HOSTS.has(hostname.toLowerCase());
}
```

This is a hostname policy example, not a complete SSRF defence. A server-side fetcher must also validate resolved IP addresses, block private and link-local ranges, handle redirects safely and defend against DNS rebinding.

### 4. How to test the fix

1. Test with `status.example.test`; expect it to pass the allowlist check.
2. Test with `attacker.example`; expect it to be rejected.
3. Test uppercase letters and a trailing dot to confirm your normalization policy is intentional.
4. For an actual server-side fetch feature, test redirects and DNS resolution in a controlled lab.

---

## 5. TCP/IP

### 1. Simple explanation

TCP/IP is a family of network protocols that helps data travel between devices.

- IP helps route packets to a destination.
- TCP provides an ordered, reliable byte stream between endpoints.
- Applications such as HTTP use these network services.

You do not need to memorize every packet field at the beginning. Understand what each layer is responsible for.

### 2. Vulnerable code or configuration

A common mistake is assuming that a service is safe just because it is reachable only through a network connection or a non-standard port.

```javascript
// Insecure assumption:
// "The admin service uses port 9000, so it is protected."
server.listen(9000);
```

A port number is not authentication.

### 3. Secure code or configuration

Protect the service with authentication, authorization and network restrictions. For a local exercise:

```javascript
server.listen(9000, "127.0.0.1");
```

For deployed systems, use firewall/security-group rules and application-level access checks. Never rely on an obscure port as the only protection.

### 4. How to test the fix

1. Confirm the service works from the intended host.
2. Check the listening interface and firewall rules.
3. Try accessing the service from a machine or network that should not have access.
4. Confirm the connection is blocked.
5. Test that an allowed user still has to authenticate.

---

## 6. Cookies and sessions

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

The `__Host-` prefix requires Secure, Path=/ and no Domain attribute in supporting browsers. Use HTTPS. Rotate the session ID after login or privilege changes, expire sessions, and invalidate them on logout. Configure your session library to use a secure server-side store; do not use Express's default MemoryStore in production.

### 4. How to test the fix

1. Sign in to a local HTTPS test application.
2. Open browser developer tools and inspect the session cookie.
3. Confirm HttpOnly, Secure, SameSite and Path attributes.
4. Run `document.cookie` in the page console; the HttpOnly session cookie should not appear.
5. Make an authenticated request; the browser should still send the cookie automatically.
6. Log out and retry the request; the old session should no longer work.

---

## 7. HttpOnly, Secure and SameSite cookie attributes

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

## 8. Same-Origin Policy (SOP)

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
