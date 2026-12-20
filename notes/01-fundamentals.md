# 01 — Cybersecurity Fundamentals

## Table of Contents

- [1. HTTPS and TLS](#1-https-and-tls)
- [2. Sessions, HttpOnly, Secure and SameSite cookie attributes](#2-sessions-httponly-secure-and-samesite-cookie-attributes)
- [3. Same-Origin Policy (SOP)](#3-same-origin-policy-sop)
- [4. CORS and preflight requests](#4-cors-and-preflight-requests)
- [5. Input validation](#5-input-validation)
- [6. Output encoding](#6-output-encoding)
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

## 2. Sessions, HttpOnly, Secure and SameSite cookie attributes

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

**Remember**
- ***HttpOnly*** → Protects cookies from JavaScript access.
- ***Secure*** → Protects cookies from being sent over HTTP.
- ***SameSite*** → Helps prevent CSRF attacks.
  
---

## 3. Same-Origin Policy (SOP)

### 1. Simple explanation

**Same-Origin Policy (SOP)** is a browser security rule that prevents one website from accessing sensitive data belonging to another website.

An origin consists of three things:
1. **Protocol** – http or https
2. **Domain** – example.com
3. **Port** – 3000, 443, etc.

***All three must match for two URLs to have the same origin.***

<img width="808" height="309" alt="image" src="https://github.com/user-attachments/assets/909d5608-c48e-47da-a216-645103b2a578" />

**Real-world example:**

Imagine you are logged in to your banking website. You visit a malicious website in another tab.

SOP helps prevent that malicious website's JavaScript from reading sensitive information from your banking website

### 2. Vulnerable assumption

Imagine your Express backend allows every website to access its API responses.

```javascript
const cors = require("cors");

app.use(cors({
  origin: "*"
}));
```

**Why is this risky?**
- Any website can make cross-origin requests to your API.
- Browser JavaScript can read responses that the server allows through CORS.
- Sensitive API data could be exposed if the API also lacks proper authorization.
  
**Important**: CORS is related to SOP. Allowing * does not automatically expose authenticated user data through cookies, because browsers restrict credentialed wildcard CORS responses.

### 3. Secure approach

Allow only your trusted frontend origin.

```javascript
const cors = require("cors");

app.use(cors({
  origin: "https://mywebsite.com",
  credentials: true
}));
```

**Why is this safer?**
- Only your trusted frontend origin is allowed to read cross-origin responses.
- Other websites are not granted access through CORS.
- Credentials are allowed only with a specific origin, not *.
  
**Also implement:**
- Authentication.
- Authorization.
- Input validation.
- Proper CSRF protection when using cookie-based authentication.
  
### 4. How to test the fix

**Test 1:** Send request from your trusted origin
```javascript
curl -I \
  -H "Origin: https://mywebsite.com" \
  https://api.example.com/users
```

Expected response header:
```javascript
Access-Control-Allow-Origin: https://mywebsite.com
```

**Test 2:** Send request from an untrusted origin
```javascript
curl -I \
  -H "Origin: https://evil.com" \
  https://api.example.com/users
```

Expected: The response should not contain:
```javascript
Access-Control-Allow-Origin: https://evil.com
```

**Note:** curl does not enforce browser SOP or CORS. It only helps inspect server headers.

**Test 3:** Test in your browser
1. Open your frontend.
2. Open Developer Tools → Console.
3. Try making a request to your API from an untrusted origin.
4. Check whether the browser blocks JavaScript from reading the response.

**Remember**
- SOP: Browser security rule that restricts cross-origin access.
- CORS: Mechanism that allows servers to relax certain SOP restrictions.
- Same Origin: Same protocol + domain + port.

**Important:** SOP does not prevent all cross-origin requests. It primarily restricts how one origin can access another origin's resources and responses.

---

## 4. CORS and preflight requests

### 1. Simple explanation

**CORS** (Cross-Origin Resource Sharing) is a browser security mechanism that allows a website to access resources from another website when the server explicitly permits it.

***Example***:
- **Frontend**: https://mywebsite.com
- **Backend API**: https://api.example.com
These are different origins. CORS controls whether the frontend's JavaScript can read the API response.

### What is a preflight request?

A preflight request is a browser's permission check sent before certain cross-origin requests.

It uses the HTTP OPTIONS method.

***Example flow:***
1. Browser wants to send a PUT request.
2. Browser first sends an OPTIONS request.
3. Server responds with allowed origins, methods and headers.
4. If permission is granted, browser sends the actual PUT request.

### 2. Vulnerable configuration

This allows any website to read responses from the API:

```javascript
// Unsafe for a private API.
const cors = require("cors");

app.use(cors({
  origin: "*",
  methods: ["GET", "POST", "PUT", "DELETE"],
  allowedHeaders: ["*"]
}));
```

**Why is this risky?**
- Any website is allowed to read responses through CORS.
- Sensitive API responses could be exposed if authorization is weak.
- Unnecessary HTTP methods increase the allowed attack surface.

**Remember**: CORS is not authentication. It does not stop attackers from calling your API using tools like Postman or curl.


### 3. Secure code

Allow only your trusted frontend.

```javascript
const cors = require("cors");

const corsOptions = {
  origin: "https://mywebsite.com",
  methods: ["GET", "POST"],
  allowedHeaders: ["Content-Type", "Authorization"],
  credentials: true
};

app.use(cors(corsOptions));
```

**Why is this safer?**
- Only the trusted frontend origin is allowed.
- Only required HTTP methods are permitted.
- Only necessary request headers are allowed.
- Credentials are allowed with a specific origin instead of *.

### 4. How to test the fix

**Test 1:** Check preflight request

Run this command:
```javascript
curl -i -X OPTIONS https://api.example.com/users \
  -H "Origin: https://mywebsite.com" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: content-type,authorization"
```
Expected response should contain headers similar to:
```javascript
Access-Control-Allow-Origin: https://mywebsite.com
Access-Control-Allow-Methods: GET,POST
Access-Control-Allow-Headers: Content-Type,Authorization
Access-Control-Allow-Credentials: true
```

**Test 2:** Try an untrusted origin


```javascript
curl -i -X OPTIONS https://api.example.com/users \
  -H "Origin: https://evil.com" \
  -H "Access-Control-Request-Method: POST"
```

**Expected:** The response should not grant https://evil.com permission through Access-Control-Allow-Origin.

**Test 3:** Browser testing
1. Open your frontend.
2. Press F12 → Network.
3. Trigger a cross-origin API request.
4. Look for an OPTIONS request.
5. Check the response headers.
6. Confirm the actual request proceeds only when the preflight check succeeds.
   
**Note:** curl does not enforce CORS. It lets you inspect the server's response. Browser testing confirms actual CORS enforcement.


**Remember**

- **CORS** Controls cross-origin browser access
- **Preflight**	Browser permission check
- **OPTIONS**	HTTP method used for preflight
- **Origin**	Protocol + domain + port
- **Access-Control-Allow-Origin**	Server header specifying permitted origin

---

## 5. Input validation

### 1. Simple explanation

Input validation means checking user input before accepting or processing it.

It ensures users provide data in the expected format, type, length, and range.

**Example:**

Imagine a registration form asking for age.
- Valid input: 25
- Invalid input: -10
- Invalid input: hello
- Invalid input: 9999

**Why is it important?**

Without input validation, attackers may submit unexpected or malicious data to exploit your application.

### 2. Vulnerable code

```javascript
app.post("/api/age", (req, res) => {
  // Unsafe: trusts input without checking it.
  const age = req.body.age;
  saveAge(age);
  res.sendStatus(200);
});
```

**Why is this risky?**
- Accepts unexpected input.
- Does not check whether age is a number.
- Does not check whether age is within a reasonable range.
- Can cause unexpected application behavior.
  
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

**Why is this safer?**
- Accepts only numbers.
- Allows only whole numbers.
- Rejects ages below 1 or above 120.
- Rejects invalid input before processing.

### 4. How to test the fix

1. Send `{ "age": 25 }`; expect success.
2. Send `{ "age": -5 }`; expect HTTP 400.
3. Send `{ "age": 999 }`; expect HTTP 400.
4. Send `{ "age": "twenty" }`; expect HTTP 400.
5. Send a missing age or an unexpected object; expect rejection.

**Test 1:** Valid input
```javascript
curl -X POST http://localhost:3000/register \
-H "Content-Type: application/json" \
-d '{"age":25}'
```

**Expected:** 200 OK and registration successful.

**Test 2:** Invalid negative age
```javascript
-d '{"age":-10}'
```
**Expected:** 400 Bad Request.

**Test 3:** String instead of number
```javascript
-d '{"age":"hello"}'
```

**Expected:** 400 Bad Request.

**Test 4:** Age outside allowed range
```javascript
-d '{"age":999}'
```

**Expected:** 400 Bad Request.

---

## 6. Output encoding

### 1. Simple explanation

**Output encoding** means converting special characters into a safe format before displaying user input on a webpage.

It helps prevent Cross-Site Scripting (XSS) attacks.

### 2. Vulnerable code

```javascript
const comment = "<script>alert('Hacked!')</script>";
document.getElementById("comment").innerHTML = comment;
```
**Why is this risky?**
- innerHTML treats the input as HTML.
- The browser may execute injected JavaScript.
- An attacker could exploit this to perform XSS attacks.
  
### 3. Secure code

For plain text, use `textContent`:

```javascript
const comment = "<script>alert('Hacked!')</script>";
document.getElementById("comment").textContent = comment;
```

**Why is this safer?**
- textContent treats the input as plain text.
- HTML tags are displayed instead of executed.
- JavaScript is not executed.

### 4. How to test the fix

**Test 1:** Create a test comment

```javascript
const comment = "<script>alert('XSS')</script>";
```

**Test 2: **Test vulnerable code

```javascript
element.innerHTML = comment;
```
**Expected:** The JavaScript alert executes in a vulnerable test page.

**Test 3:** Test secure code

```javascript
element.textContent = comment;
```
**Expected:** The browser displays:

```javascript
<script>alert('XSS')</script>
```
No alert should appear.

**Test 4:** Inspect the browser
1. Open Developer Tools.
2. Inspect the comment element.
3. Check whether the input appears as text or as an actual HTML element.
   
---

## Difference Between SameSite, SOP and CORS

| Feature | SameSite | Same-Origin Policy (SOP) | CORS |
|---|---|---|---|
| Full form | SameSite Cookie Attribute | Same-Origin Policy | Cross-Origin Resource Sharing |
| Purpose | Controls when cookies are sent | Restricts cross-origin access | Allows selected cross-origin access |
| Protects | Cookies and user sessions | Browser data access | Cross-origin API communication |
| Main security benefit | Helps prevent CSRF | Prevents unauthorized cross-origin reading | Controls which origins can read responses |
| Where it works | Cookie settings | Browser security policy | Server response headers and browser |
| Who enforces it? | Browser | Browser | Browser |
| Configuration | SameSite=Strict/Lax/None | Browser-enforced rule | Access-Control-Allow-Origin |
| Example | Controls cookie sending in cross-site requests | Prevents malicious sites from freely reading bank data | Allows trusted frontend to access an API |
| Related attack | CSRF | Cross-origin data theft | Unauthorized cross-origin data access |

### Easy Way to Remember

- **SameSite:** Controls cookie sending.
- **SOP:** Restricts cross-origin reading.
- **CORS:** Allows selected cross-origin reading.

### Important Note

SOP is the browser's default security policy, while CORS is a mechanism that allows servers to relax certain SOP restrictions.

---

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
