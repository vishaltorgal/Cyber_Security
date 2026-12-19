# 03 — Authentication and Authorization

## Table of Contents

- [1. Authentication vs authorization](#1-authentication-vs-authorization)
- [2. Session-based authentication](#2-session-based-authentication)
- [3. JSON Web Tokens (JWT)](#3-json-web-tokens-jwt)
- [4. OAuth 2.0](#4-oauth-20)
- [5. OpenID Connect (OIDC)](#5-openid-connect-oidc)
- [6. Multi-Factor Authentication (MFA)](#6-multi-factor-authentication-mfa)
- [7. Password hashing](#7-password-hashing)
- [8. RBAC and ABAC](#8-rbac-and-abac)
- [9. Session hijacking](#9-session-hijacking)
- [10. Account takeover prevention](#10-account-takeover-prevention)

## 1. Authentication vs authorization

### 1. Simple explanation

**Authentication** answers: “Who are you?” It verifies identity, usually through a password, passkey, or another factor.

**Authorization** answers: “What are you allowed to do?” It checks permissions after identity is known.

A successful login does not automatically mean a user can read every account or perform every action.

### 2. Vulnerable code

```javascript
app.delete("/api/users/:id", requireLogin, async (req, res) => {
  // Vulnerable: any logged-in user can delete any user.
  await User.deleteOne({ _id: req.params.id });
  res.sendStatus(204);
});
```

### 3. Secure code

```javascript
app.delete("/api/users/:id", requireLogin, async (req, res) => {
  const isSelf = req.user.id === req.params.id;
  const isAdmin = req.user.role === "admin";

  if (!isSelf && !isAdmin) {
    return res.sendStatus(403);
  }

  await User.deleteOne({ _id: req.params.id });
  return res.sendStatus(204);
});
```

For high-impact actions, enforce the permission in the service/data-access layer too. Never trust a role or user ID sent in the request body.

### 4. How to test the fix

1. Create two ordinary test accounts, Alice and Bob.
2. Sign in as Alice and delete Alice's own test account; expect the permitted result.
3. Sign in as Alice and try deleting Bob; expect HTTP 403.
4. Repeat as an authorized administrator; expect success.
5. Confirm the server derives the identity from verified authentication, not from user-supplied JSON.

---

## 2. Session-based authentication

### 1. Simple explanation

After a user logs in, the server creates a session and sends the browser an opaque session ID in a cookie. The server stores the session data, and the browser sends the cookie with eligible requests.

The session ID is a secret credential. Protect it, rotate it after login and privilege changes, expire it, and invalidate it at logout.

### 2. Vulnerable code

```javascript
app.post("/login", async (req, res) => {
  const user = await findUser(req.body.email);
  if (user && user.password === req.body.password) {
    // Vulnerable: simplistic session handling and plain-text password comparison.
    res.cookie("session", user.id);
    return res.send("Logged in");
  }
  res.sendStatus(401);
});
```

### 3. Secure code

Use a maintained session library and a production session store. Illustrative Express configuration:

```javascript
app.use(session({
  name: "__Host-session",
  secret: process.env.SESSION_SECRET,
  store: productionSessionStore,
  resave: false,
  saveUninitialized: false,
  cookie: {
    httpOnly: true,
    secure: true,
    sameSite: "lax",
    path: "/",
    maxAge: 30 * 60 * 1000
  }
}));
```

After verifying the password, regenerate the session ID to reduce session-fixation risk:

```javascript
req.session.regenerate((error) => {
  if (error) return next(error);

  req.session.userId = user.id;
  req.session.save((saveError) => {
    if (saveError) return next(saveError);
    res.sendStatus(200);
  });
});
```

`productionSessionStore` is a placeholder for a properly configured Redis/database session store. Keep the secret in a secret manager or environment configuration, not in source control. Configure secure proxy handling correctly when TLS terminates at a trusted proxy.

### 4. How to test the fix

1. Sign in using a fake account over HTTPS.
2. Inspect the session cookie; confirm HttpOnly, Secure, SameSite and Path.
3. Confirm a new session ID is issued after login.
4. Call a protected route; expect success while logged in.
5. Log out and try the same request; expect HTTP 401.
6. Wait for or simulate expiry; confirm the old session no longer works.

---

## 3. JSON Web Tokens (JWT)

### 1. Simple explanation

A JWT is a compact token that carries claims, such as a subject (user ID), issuer, audience and expiry time. A signed JWT can be checked to detect tampering.

A signed JWT is usually **not encrypted**. Do not put passwords, secrets or private data in its payload.

### 2. Vulnerable code

```javascript
import jwt from "jsonwebtoken";

// Vulnerable: decode reads claims but does not verify the signature.
const claims = jwt.decode(token);

if (claims?.role === "admin") {
  allowAdminAction();
}
```

### 3. Secure code

Verify the signature and expected claims using a trusted key and explicit algorithm:

```javascript
import jwt from "jsonwebtoken";

function verifyAccessToken(token) {
  return jwt.verify(token, process.env.JWT_PUBLIC_KEY, {
    algorithms: ["RS256"],
    issuer: "https://identity.example.test/",
    audience: "orders-api"
  });
}

function requireAdmin(req, res, next) {
  try {
    const header = req.headers.authorization || "";
    const [scheme, token] = header.split(" ");

    if (scheme !== "Bearer" || !token) {
      return res.sendStatus(401);
    }

    const claims = verifyAccessToken(token);

    if (claims.role !== "admin") {
      return res.sendStatus(403);
    }

    req.user = claims;
    return next();
  } catch {
    return res.sendStatus(401);
  }
}
```

Use the issuer's published keys and key-rotation process. The exact claims and authorization model must match your identity provider. A valid token does not automatically authorize every object or action.

### 4. How to test the fix

1. Sign a test token using your local test key and expected issuer/audience.
2. Send it to the protected endpoint; expect success for an authorized test identity.
3. Change one character in the token; expect HTTP 401.
4. Test an expired token; expect HTTP 401.
5. Test a token with the wrong audience or issuer; expect HTTP 401.
6. Test a valid token without the required role; expect HTTP 403.

---

## 4. OAuth 2.0

### 1. Simple explanation

OAuth 2.0 is an authorization framework. It lets an application obtain limited access to a resource on behalf of a user without asking for the user's password.

Example: a calendar application asks permission to read your calendar.

OAuth access tokens are for accessing APIs. OAuth itself is not a login protocol; OpenID Connect adds an identity layer.

### 2. Vulnerable code or flow

A risky pattern is putting a confidential client secret inside a browser application:

```javascript
// Never put a client secret in React/browser code.
const clientSecret = "super-secret-value";
```

Anything shipped to a browser can be inspected by the user.

### 3. Secure code or flow

For browser-based public clients, use Authorization Code Flow with PKCE through a reputable identity SDK. The browser app uses a public client ID, a random per-request verifier and its challenge; it does not contain a client secret.

High-level example using an identity SDK:

```javascript
// Pseudocode: use your identity provider's maintained SDK.
const loginRequest = {
  scopes: ["openid", "profile", "api://orders/read"]
};

await identityClient.loginRedirect(loginRequest);
```

The SDK should manage state, nonce and PKCE details. Do not implement an OAuth protocol by manually assembling URLs unless you are building a learning-only protocol lab.

### 4. How to test the fix

1. Register a development client with your identity provider.
2. Sign in using Authorization Code with PKCE.
3. Confirm a PKCE challenge is sent in the authorization request.
4. Confirm the browser bundle does not contain a client secret.
5. Try a mismatched redirect URI; the provider should reject it.
6. Confirm the access token grants only the requested API permissions.

---

## 5. OpenID Connect (OIDC)

### 1. Simple explanation

OpenID Connect is an identity layer built on OAuth 2.0. It lets an application verify who the user is.

- **ID token:** communicates authentication information to the client.
- **Access token:** allows access to a protected API.
- **UserInfo endpoint:** can return profile claims when authorized.

Do not use an access token as if it were an ID token.

### 2. Vulnerable code

```javascript
// Vulnerable: accepts decoded claims without validating the ID token.
const claims = jwt.decode(idToken);
createLocalSession(claims.sub);
```

### 3. Secure code

Use a maintained OIDC client library to validate issuer, signature, audience, expiry, nonce and the flow-specific state. Conceptually:

```javascript
// Pseudocode: use an OIDC library's validated callback result.
const user = await oidcClient.completeLogin(callbackParameters);

if (!user || !user.subject) {
  throw new Error("Authentication failed");
}

await createLocalSessionFromVerifiedIdentity(user);
```

The library must validate the token against trusted issuer metadata and keys. Do not trust a user ID or email merely because it appears in a decoded token.

### 4. How to test the fix

1. Complete a normal OIDC login; expect a session for the correct test user.
2. Change the ID token or use an invalid signature; expect rejection.
3. Test the wrong audience and issuer; expect rejection.
4. Test a mismatched nonce or state; expect rejection.
5. Confirm the API receives an access token, not an ID token, when calling a protected API.

---

## 6. Multi-Factor Authentication (MFA)

### 1. Simple explanation

MFA asks for more than one kind of proof. For example, something you know (password) plus something you have (security key or authenticator).

MFA makes a stolen password less useful to an attacker. It does not make phishing or account recovery risks disappear.

### 2. Vulnerable code or flow

```javascript
// Weak design: password is the only requirement for a sensitive action.
if (passwordIsCorrect) {
  approveHighRiskChange();
}
```

### 3. Secure code or flow

For high-risk actions, require a recent MFA verification through a trusted identity provider:

```javascript
function requireRecentMfa(req, res, next) {
  const verifiedAt = req.user?.mfaVerifiedAt;

  if (!verifiedAt || Date.now() - verifiedAt > 5 * 60 * 1000) {
    return res.status(403).json({ error: "Fresh MFA required" });
  }

  next();
}

app.post(
  "/api/change-payout-account",
  requireLogin,
  requireRecentMfa,
  changePayoutAccount
);
```

The timestamp must come from a verified server-side identity/session claim, not from request JSON. Prefer phishing-resistant authenticators such as WebAuthn/passkeys for suitable use cases.

### 4. How to test the fix

1. Sign in without completing MFA; try the protected action and expect denial.
2. Complete MFA; retry and expect success.
3. Wait beyond the configured freshness window; expect MFA to be required again.
4. Change the request body to claim MFA was completed; confirm it has no effect.
5. Test account recovery and backup-factor flows separately.

---

## 7. Password hashing

### 1. Simple explanation

Hashing turns a password into a one-way value for verification. Passwords should not be stored in plain text or encrypted with a reversible key.

Use a password-hashing algorithm designed to resist guessing, such as Argon2id. bcrypt is also widely used when configured appropriately.

### 2. Vulnerable code

```javascript
// Vulnerable: plain-text password storage.
await db.users.insert({
  email,
  password: req.body.password
});
```

### 3. Secure code

Using the Argon2 package:

```javascript
import argon2 from "argon2";

const passwordHash = await argon2.hash(password, {
  type: argon2.argon2id
});

await db.users.insert({
  email,
  passwordHash
});

// During login:
const valid = await argon2.verify(user.passwordHash, submittedPassword);

if (!valid) {
  return res.sendStatus(401);
}
```

Use safe password reset, rate limiting and breached-password checks where appropriate. Do not invent your own hashing algorithm.

### 4. How to test the fix

1. Register a fake test account.
2. Inspect the database; confirm the original password is not stored.
3. Log in with the correct password; expect success.
4. Log in with a wrong password; expect HTTP 401.
5. Confirm the stored hash is different for separate accounts using the same password because each hash uses a unique salt.
6. Confirm secrets and passwords are absent from application logs.

---

## 8. RBAC and ABAC

### 1. Simple explanation

**RBAC (Role-Based Access Control):** permissions are assigned to roles such as admin, editor and viewer.

**ABAC (Attribute-Based Access Control):** access depends on attributes, such as user department, resource owner, location or time.

Both must be enforced on the server for every protected action.

### 2. Vulnerable code

```javascript
app.get("/admin", (req, res) => {
  // Vulnerable: trusts a role supplied by the client.
  if (req.query.role === "admin") {
    return res.send("Admin page");
  }
  res.sendStatus(403);
});
```

### 3. Secure code

Read the role from a verified identity and check permission:

```javascript
function requireRole(role) {
  return (req, res, next) => {
    if (!req.user?.roles?.includes(role)) {
      return res.sendStatus(403);
    }
    next();
  };
}

app.get("/admin", requireLogin, requireRole("admin"), adminPage);
```

For ABAC, make the policy explicit, for example: a manager can view records only for their own department. Deny by default when attributes are missing.

### 4. How to test the fix

1. Sign in as a viewer; attempt the admin route; expect HTTP 403.
2. Change the query string to `?role=admin`; expect no privilege change.
3. Sign in as an admin; expect access.
4. Test missing or unknown roles; expect denial.
5. Test object-level rules separately from route-level roles.

---

## 9. Session hijacking

### 1. Simple explanation

Session hijacking occurs when an attacker obtains or reuses another person's valid session identifier. The attacker may then act as that user.

Possible causes include malware, phishing, exposed tokens, insecure transport, XSS or leaked logs.

### 2. Vulnerable code or configuration

```javascript
// Weak practice: placing a session ID in a URL.
// URLs may be recorded in browser history, logs or referrer data.
const profileUrl = "/profile?session=" + sessionId;
```

### 3. Secure code or configuration

Keep session identifiers in appropriately protected cookies, transmit only over HTTPS, use HttpOnly/Secure/SameSite, rotate IDs after authentication or privilege changes, and invalidate sessions on logout.

```javascript
res.cookie("__Host-session", sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  path: "/"
});
```

Do not log session IDs. Add session expiration and account-level session revocation.

### 4. How to test the fix

1. Inspect application URLs and logs; confirm session IDs do not appear.
2. Inspect the cookie flags.
3. Log in and record the test session ID.
4. Log out and retry with the old ID in the test environment; expect denial.
5. Rotate the session after a privilege change and confirm the previous ID no longer works.

---

## 10. Account takeover prevention

### 1. Simple explanation

Account takeover (ATO) means an attacker gains control of a real user's account. It can happen through password reuse, phishing, weak reset flows, stolen sessions or missing MFA.

### 2. Vulnerable code

```javascript
app.post("/reset-password", async (req, res) => {
  // Vulnerable: trusts a user ID and new password without
  // verifying a one-time reset token.
  await updatePassword(req.body.userId, req.body.newPassword);
  res.sendStatus(200);
});
```

### 3. Secure code

Use a cryptographically random, single-use, short-lived password-reset token. Store only its hash, bind it to one account, consume it once, and send the reset link through a verified channel.

```javascript
import crypto from "node:crypto";

function createResetToken() {
  return crypto.randomBytes(32).toString("base64url");
}

function hashResetToken(token) {
  return crypto.createHash("sha256").update(token).digest("hex");
}
```

The server should store the token hash with an expiry and user ID, then atomically consume it on use. Hash the new password with Argon2id. Revoke active sessions after a successful reset and notify the account owner.

### 4. How to test the fix

1. Request a reset for a fake test account.
2. Use the valid token before expiry; expect success.
3. Reuse the same token; expect rejection.
4. Use an expired or modified token; expect rejection.
5. Try to reset another account with the first user's token; expect rejection.
6. Confirm old sessions are revoked after the password changes.
