# 02 — Web Application Security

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

## 1. Cross-Site Scripting (XSS)

### 1. Simple explanation

XSS happens when an attacker manages to inject malicious JavaScript into a website, and that JavaScript executes in another user's browser.

A comment should be displayed as text. If the application treats it as HTML containing an event handler, the browser may execute it.


## Normal Application Without XSS

Imagine you build a comments application.

A user enters:

```js
Hello everyone!
```

Your application displays:

```javascript
Hello everyone!
```

Everything is fine.

But what if someone enters malicious HTML?

```html
<script>alert("Your account is hacked!")</script>
```

If your application executes this as HTML instead of displaying it as text, the browser may run the JavaScript.

This is an example of Cross-Site Scripting (XSS).



## How Can XSS Happen in React?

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

## XSS Through User-Supplied Links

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


### Secure code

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

CSRF is an attack where an attacker tricks a logged-in user into performing an unwanted action on another website.

The attacker takes advantage of the user's existing login session (usually cookies).

**Real-world example:**
1. You log in to your banking website.
2. Your browser stores the session cookie.
3. You visit a malicious website.
4. That website secretly sends a request to your banking website.
5. Your browser may automatically include the bank's session cookie.
6. If the bank doesn't have proper CSRF protection, the unwanted action may succeed.


### Vulnerable code or configuration
Example: Express application allowing money transfers without CSRF protection.

```javascript
app.post("/transfer", (req, res) => {
  const { amount, account } = req.body;

  // Transfer money without checking CSRF token
  transferMoney(amount, account);

  res.send("Transfer successful");
});
```

**Why is this risky?**
- The browser may automatically attach the user's session cookie.
- The server does not verify whether the request came from a legitimate form.
- An attacker may trick the user into submitting an unwanted request.

### Secure code or configuration
Use CSRF protection with a token.

```javascript
fetch("/transfer", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "X-CSRF-Token": csrfToken
  },
  body: JSON.stringify({
    amount: 1000,
    account: "12345"
  })
});
```

**Why is this safer?**
- The server generates a CSRF token.
- The frontend sends that token with the request.
- The server validates the token before processing the request.
- Requests without a valid token are rejected.

### How to test the fix
Use Postman or browser Developer Tools.

**Test 1**: Send request without CSRF token

  ```javascript
curl -X POST http://localhost:3000/transfer \
-H "Content-Type: application/json" \
-d '{"amount":1000,"account":"12345"}'
```
Expected: 403 Forbidden or another configured rejection response.

**Test 2:** Send request with an invalid token

```javascript
X-CSRF-Token: invalid-token
```

**Expected**: Request rejected.

**Test 3:** Send request with a valid token

Use the token received from /csrf-token.

**Expected:** Request accepted if the session and token are valid.

**Test 4:** Check browser Network tab
1. Open Developer Tools.
2. Go to Network.
3. Perform a legitimate transfer request.
4. Check whether X-CSRF-Token is included.
5. Try without the token and confirm rejection.

**Remember**
**CSRF** = Attacker tricks a logged-in user into performing an unwanted action.

**Example**: An attacker tricks you into transferring money from your logged-in bank account.

**Important**: CSRF and XSS are different:
- **CSRF**: Tricks a browser into sending an unwanted authenticated request.
- **XSS**: Injects malicious JavaScript into a website.


## 3. SQL and NoSQL injection

Both are security attacks where an attacker manipulates user input to change how a database query behaves.

The main difference is the type of database.
- **SQL Injection:** Targets SQL databases such as MySQL and PostgreSQL.
- **NoSQL Injection:** Targets NoSQL databases such as MongoDB.

## SQL Injection
**Simple explanation**
SQL Injection happens when an application directly inserts user input into an SQL query without proper protection.

**Example:**

Imagine a login form asking for a username and password.

**Vulnerable code:**

```sql
const query = `
  SELECT * FROM users
  WHERE username = '${username}'
  AND password = '${password}'
`;

db.query(query);
```
An attacker enters this as the username:
```sql
' OR '1'='1' --
```

This can manipulate the SQL query so its condition becomes true, potentially bypassing login checks.


### Secure code
Use parameterized queries instead of directly inserting user input.
```sql
const query = `
  SELECT * FROM users
  WHERE username = ?
  AND password = ?
`;

db.query(query, [username, password]);
```

**Why is this safer?**
- User input is treated as data, not SQL commands.
- Attackers cannot easily change the query structure.
- It helps prevent SQL injection.

For real login systems, also store passwords using secure password hashing and verify the submitted password against the hash.

## NoSQL Injection

NoSQL Injection happens when an attacker manipulates input to change a NoSQL database query.

**Example**: MongoDB login application.

Vulnerable code:
```javascript
app.post("/login", async (req, res) => {
  const user = await db.collection("users").findOne({
    username: req.body.username,
    password: req.body.password
  });

  res.send(user ? "Login successful" : "Invalid login");
});
```
An attacker may send this JSON instead of a normal password:

```javascript
{
  "username": "admin",
  "password": {
    "$ne": null
  }
}
```

$ne means not equal in MongoDB.

If the application accepts this object as a query condition, it may match a user whose password is not null.
Secure code
Validate input types and accept only expected values.

```javascript
app.post("/login", async (req, res) => {
  const { username, password } = req.body;

  if (
    typeof username !== "string" ||
    typeof password !== "string"
  ) {
    return res.status(400).send("Invalid input");
  }

  const user = await db.collection("users").findOne({
    username: username,
    password: password
  });

  res.send(user ? "Login successful" : "Invalid login");
});
```

**Why is this safer?**
- Rejects objects where a string is expected.
- Prevents users from injecting MongoDB operators such as $ne.
- Accepts only expected input types.
  
For production, use password hashing and compare passwords securely rather than storing plain-text passwords.


## SQL Injection vs NoSQL Injection

| Feature | SQL Injection | NoSQL Injection |
|---|---|---|
| Database | MySQL, PostgreSQL | MongoDB |
| Query language | SQL | Database-specific query format |
| Attack method | Manipulating SQL statements | Manipulating query objects or operators |
| Example | `' OR '1'='1' --` | `{"$ne":null}` |
| Common vulnerability | String concatenation in SQL queries | Unvalidated query objects |
| Prevention | Parameterized queries | Input validation and safe query construction |
| Testing | Try SQL injection payloads | Try NoSQL operator injection payloads |

### Easy Way to Remember

- SQL Injection → Attacks SQL queries.
- NoSQL Injection → Attacks NoSQL queries.
- SQL Prevention → Parameterized queries.
- NoSQL Prevention → Validate input types and construct safe queries.
