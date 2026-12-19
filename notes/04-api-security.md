# 04 — API Security

## Table of Contents

- [1. OWASP API Security Top 10](#1-owasp-api-security-top-10)
- [2. API authentication](#2-api-authentication)
- [3. API authorization](#3-api-authorization)
- [4. Broken Object Level Authorization (BOLA)](#4-broken-object-level-authorization-bola)
- [5. Broken Function Level Authorization (BFLA)](#5-broken-function-level-authorization-bfla)
- [6. Rate limiting and resource consumption](#6-rate-limiting-and-resource-consumption)
- [7. API input validation](#7-api-input-validation)
- [8. Mass assignment / object property authorization](#8-mass-assignment-object-property-authorization)
- [9. GraphQL security](#9-graphql-security)
- [10. API gateway security](#10-api-gateway-security)
- [11. API security testing](#11-api-security-testing)
- [Beginner self-check](#beginner-self-check)

An API is a doorway to application data and business actions. A secure API must check identity, permissions, input, resource usage and the safety of connected services.

## 1. OWASP API Security Top 10

### 1. Simple explanation

The OWASP API Security Top 10 is an awareness list of common API risks. The OWASP project page currently documents the **2023 edition**. Learn the list as a way to organize testing, not as a replacement for threat modelling.

The 2023 categories are:
1. Broken Object Level Authorization (BOLA)
2. Broken Authentication
3. Broken Object Property Level Authorization
4. Unrestricted Resource Consumption
5. Broken Function Level Authorization
6. Unrestricted Access to Sensitive Business Flows
7. Server-Side Request Forgery
8. Security Misconfiguration
9. Improper Inventory Management
10. Unsafe Consumption of APIs

Official project: https://owasp.org/projects/api-security-project

### 2. Vulnerable code

```javascript
app.get("/api/orders/:id", async (req, res) => {
  // Vulnerable: finds an order by ID but does not check ownership.
  const order = await Order.findById(req.params.id);
  res.json(order);
});
```

### 3. Secure code

```javascript
app.get("/api/orders/:id", requireLogin, async (req, res) => {
  const order = await Order.findOne({
    _id: req.params.id,
    ownerId: req.user.id
  });

  if (!order) return res.sendStatus(404);

  return res.json({
    id: order.id,
    status: order.status,
    total: order.total
  });
});
```

The example addresses object ownership and limits returned properties. The complete API needs controls for all relevant categories, not just this route.

### 4. How to test the fix

1. Create two test users and one order for each.
2. Sign in as Alice; request Alice's order; expect success.
3. Request Bob's order ID; expect 404 or 403 according to your API policy.
4. Try to modify fields Alice should not control; expect rejection.
5. Review rate limits, API inventory, error handling and third-party API calls as separate tests.

---

## 2. API authentication

### 1. Simple explanation

API authentication verifies who or what is calling an endpoint. Common approaches include secure sessions, OAuth access tokens and signed service credentials.

An API key usually identifies an application or client; it does not necessarily identify the end user.

### 2. Vulnerable code

```javascript
app.get("/api/private", (req, res) => {
  // Vulnerable: endpoint does not authenticate the caller.
  res.json({ confidential: "sample data" });
});
```

### 3. Secure code

Use middleware that validates a session or token before entering the route:

```javascript
app.get("/api/private", requireVerifiedAccessToken, (req, res) => {
  res.json({ message: "Access granted to an authenticated caller" });
});
```

The middleware must validate the token's signature, issuer, audience, expiry and required claims. Never accept a token merely because it can be decoded.

### 4. How to test the fix

1. Call the endpoint without credentials; expect 401.
2. Send a malformed token; expect 401.
3. Send an expired or wrong-audience token; expect 401.
4. Send a valid test token; expect success.
5. Confirm tokens are not written to logs.

---

## 3. API authorization

### 1. Simple explanation

Authentication tells the API who is calling. Authorization checks whether that caller may perform the requested action on the requested data.

Every sensitive endpoint must make an authorization decision on the server.

### 2. Vulnerable code

```javascript
app.delete("/api/reports/:id", requireLogin, async (req, res) => {
  // Vulnerable: login is checked, permission is not.
  await Report.deleteOne({ _id: req.params.id });
  res.sendStatus(204);
});
```

### 3. Secure code

```javascript
app.delete("/api/reports/:id", requireLogin, async (req, res) => {
  const report = await Report.findOne({
    _id: req.params.id,
    ownerId: req.user.id
  });

  if (!report) return res.sendStatus(404);

  await report.deleteOne();
  return res.sendStatus(204);
});
```

If admins or collaborators need access, encode those rules in one well-tested authorization policy. Do not depend on the frontend hiding a button.

### 4. How to test the fix

1. Create two test users and separate reports.
2. Owner deletes their report; expect success.
3. Other user tries to delete it; expect denial.
4. Remove the delete permission from a role and repeat; expect denial.
5. Test direct API calls, not only the user interface.

---

## 4. Broken Object Level Authorization (BOLA)

### 1. Simple explanation

BOLA occurs when an API uses an object ID supplied by the caller but does not check whether that caller is allowed to access that object.

It is sometimes called IDOR in web application discussions.

### 2. Vulnerable code

```javascript
app.get("/api/invoices/:id", requireLogin, async (req, res) => {
  const invoice = await Invoice.findById(req.params.id);
  res.json(invoice);
});
```

### 3. Secure code

Include the authenticated user or tenant in the database lookup:

```javascript
app.get("/api/invoices/:id", requireLogin, async (req, res) => {
  const invoice = await Invoice.findOne({
    _id: req.params.id,
    tenantId: req.user.tenantId,
    ownerId: req.user.id
  });

  if (!invoice) return res.sendStatus(404);
  return res.json(invoice);
});
```

The ownership rule depends on the application's data model. Multi-tenant systems must check tenant boundaries on every relevant read and write.

### 4. How to test the fix

1. Create Alice's and Bob's invoices in a local database.
2. Authenticate as Alice.
3. Request Alice's invoice ID; expect success.
4. Replace the ID with Bob's invoice ID; expect denial or not found.
5. Repeat for GET, PUT, PATCH and DELETE routes.

---

## 5. Broken Function Level Authorization (BFLA)

### 1. Simple explanation

BFLA occurs when a user can call a function or endpoint that should be restricted to another role.

Example: a normal user calls an admin-only endpoint directly instead of using the admin screen.

### 2. Vulnerable code

```javascript
app.post("/api/admin/disable-user/:id", requireLogin, disableUser);
```

The route checks login, but it does not check the caller's role or permission.

### 3. Secure code

```javascript
app.post(
  "/api/admin/disable-user/:id",
  requireLogin,
  requirePermission("users:disable"),
  disableUser
);
```

Implement `requirePermission` using roles or an authorization policy derived from the authenticated identity. Deny by default.

### 4. How to test the fix

1. Sign in as a normal user and call the admin endpoint directly; expect 403.
2. Sign in as an admin with the permission; expect success.
3. Remove the permission from the admin test role; expect 403.
4. Test alternate HTTP methods and related routes.

---

## 6. Rate limiting and resource consumption

### 1. Simple explanation

Rate limiting restricts how often a caller can use an endpoint. It helps reduce brute-force attempts, automated abuse and excessive resource use.

Different routes need different limits. Login, password reset, search and expensive reports should not all use the same rule.

### 2. Vulnerable code

```javascript
app.post("/login", async (req, res) => {
  // Vulnerable: unlimited login attempts.
  const result = await verifyPassword(req.body.email, req.body.password);
  res.json(result);
});
```

### 3. Secure code

Use a maintained rate-limiting middleware with a shared store in multi-instance production environments:

```javascript
import rateLimit from "express-rate-limit";

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 10,
  standardHeaders: "draft-8",
  legacyHeaders: false,
  message: { error: "Too many attempts. Try again later." }
});

app.post("/login", loginLimiter, loginHandler);
```

This is an example threshold, not a universal value. Consider account-based limits as well as IP-based controls, distributed stores, bot detection and user-friendly recovery.

### 4. How to test the fix

1. Send fewer requests than the configured limit; expect normal responses.
2. Exceed the limit in the test window; expect HTTP 429.
3. Wait for the window to reset; confirm requests can proceed again.
4. Test from different test IPs and accounts.
5. In a multi-instance deployment, confirm the shared store enforces a consistent limit.

---

## 7. API input validation

### 1. Simple explanation

API clients can send any data they like. Never assume the frontend validation is enough. The API must validate types, allowed fields, lengths, formats and numeric ranges.

### 2. Vulnerable code

```javascript
app.post("/api/profile", requireLogin, async (req, res) => {
  // Vulnerable: accepts arbitrary client data.
  await User.updateOne({ _id: req.user.id }, req.body);
  res.sendStatus(200);
});
```

### 3. Secure code

Validate a strict schema and build the update from allowed fields only:

```javascript
function isValidDisplayName(value) {
  return typeof value === "string" &&
    value.length >= 1 &&
    value.length <= 40;
}

app.patch("/api/profile", requireLogin, async (req, res) => {
  const { displayName } = req.body;

  if (!isValidDisplayName(displayName)) {
    return res.status(400).json({ error: "Invalid display name" });
  }

  await User.updateOne(
    { _id: req.user.id },
    { $set: { displayName } }
  );

  return res.sendStatus(204);
});
```

For real APIs, use a schema library such as Zod or Joi and reject unknown properties.

### 4. How to test the fix

1. Send a valid display name; expect success.
2. Send a number, empty string or overly long value; expect 400.
3. Add an unexpected field such as `isAdmin`; confirm it is rejected or ignored by explicit policy.
4. Confirm stored data contains only allowed fields.

---

## 8. Mass assignment / object property authorization

### 1. Simple explanation

Mass assignment happens when an API copies client-supplied fields directly into a database object. A user may try to change a field they should not control, such as `role`, `ownerId` or `isVerified`.

OWASP API Security groups this with object property-level authorization concerns.

### 2. Vulnerable code

```javascript
app.patch("/api/me", requireLogin, async (req, res) => {
  // Vulnerable: a client could include privileged fields.
  await User.updateOne({ _id: req.user.id }, { $set: req.body });
  res.sendStatus(204);
});
```

### 3. Secure code

Allow-list the fields that a user may update:

```javascript
app.patch("/api/me", requireLogin, async (req, res) => {
  const allowed = {
    displayName: req.body.displayName,
    timezone: req.body.timezone
  };

  if (typeof allowed.displayName !== "string" ||
      allowed.displayName.length > 40) {
    return res.status(400).json({ error: "Invalid profile" });
  }

  await User.updateOne(
    { _id: req.user.id },
    { $set: allowed }
  );

  return res.sendStatus(204);
});
```

Privileged fields such as roles must be changed through a separate, explicitly authorized administrative workflow.

### 4. How to test the fix

1. Update an allowed field; expect success.
2. Include `role: "admin"` in the same request; expect rejection or no change.
3. Read the record from the test database.
4. Confirm the user's role and owner ID did not change.

---

## 9. GraphQL security

### 1. Simple explanation

GraphQL lets clients ask for the data fields they need. This flexibility means an API must control which fields and objects each user may access.

Common risks include missing resolver authorization, overly deep queries, expensive nested queries and exposing sensitive fields.

### 2. Vulnerable code

```javascript
const resolvers = {
  Query: {
    user: async (_parent, { id }) => {
      // Vulnerable: no authorization or field-level control.
      return User.findById(id);
    }
  }
};
```

### 3. Secure code

Check object ownership in resolvers and enforce query complexity/depth limits at the GraphQL server:

```javascript
const resolvers = {
  Query: {
    user: async (_parent, { id }, context) => {
      if (!context.user) throw new Error("Unauthenticated");

      const user = await User.findOne({
        _id: id,
        tenantId: context.user.tenantId
      });

      if (!user) throw new Error("Not found");

      return user;
    }
  }
};
```

Also expose only safe schema fields, apply field-level authorization, limit query depth/complexity, paginate lists, and rate-limit costly operations. Use the controls supported by your GraphQL server/framework.

### 4. How to test the fix

1. Query your own test user's allowed fields; expect success.
2. Query another tenant's user; expect denial or not found.
3. Try requesting an admin-only field as an ordinary user; expect denial.
4. Send an excessively deep or expensive test query; expect it to be rejected or limited.
5. Confirm list queries require pagination.

---

## 10. API gateway security

### 1. Simple explanation

An API gateway is a controlled entry point in front of backend services. It can route requests and provide shared controls such as authentication integration, rate limits, TLS termination and logging.

A gateway does not remove the need for authorization inside each service.

### 2. Vulnerable configuration

```javascript
// Risky architecture: public clients can reach an internal service
// directly and bypass the gateway's shared controls.
app.listen(4000, "0.0.0.0");
```

### 3. Secure configuration

Keep internal services on private networks or bind local-only services to loopback where appropriate. Expose only the gateway publicly. Require each service to validate identity and permission rather than trusting arbitrary client-supplied headers.

### 4. How to test the fix

1. Confirm the public endpoint reaches the gateway.
2. Attempt to reach an internal service from an untrusted network; expect it to be blocked.
3. Call the gateway without required credentials; expect denial.
4. Confirm the backend still performs its own authorization.
5. Review gateway logs without recording tokens or sensitive payloads.

---

## 11. API security testing

### 1. Simple explanation

API security testing checks whether endpoints reject unauthorized, malformed, excessive or unexpected requests.

Test the API directly. A hidden frontend button does not protect an endpoint.

### 2. Vulnerable test approach

A weak test suite checks only that a normal request succeeds:

```javascript
test("profile API responds", async () => {
  const response = await request(app).get("/api/profile");
  expect(response.status).not.toBe(500);
});
```

It does not prove access control works.

### 3. Secure test approach

Test both allowed and denied behavior:

```javascript
test("profile API requires authentication", async () => {
  const response = await request(app).get("/api/profile");
  expect(response.status).toBe(401);
});

test("user cannot read another user's record", async () => {
  const response = await request(app)
    .get("/api/invoices/invoice-owned-by-bob")
    .set("Authorization", `Bearer ${aliceTestToken}`);

  expect([403, 404]).toContain(response.status);
});
```

These are illustrative Jest/Supertest examples; configure the test app, test identities and expected response policy for your project.

### 4. How to test the fix

1. Run the API test suite.
2. Check unauthenticated, unauthorized and invalid-input cases.
3. Check boundary values for pagination, file size and request size.
4. Check rate-limit behavior.
5. Run an authorized security scanner against your own test deployment.
6. Record findings and retest after fixes.

---

## Beginner self-check

1. What is the difference between authentication and authorization?
2. What does BOLA mean?
3. Why is a valid JWT not enough to prove a user can access every record?
4. Why should an API allow-list update fields?
5. What does HTTP 429 mean?
6. Why do GraphQL APIs need query depth or complexity limits?
7. What controls should exist at the gateway and inside backend services?
