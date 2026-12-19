# 10 — Hands-on Security Projects

## Table of Contents

- [1. Secure React application](#1-secure-react-application)
- [2. JWT authentication system](#2-jwt-authentication-system)
- [3. CSRF protection implementation](#3-csrf-protection-implementation)
- [4. API security testing lab](#4-api-security-testing-lab)
- [5. SSRF prevention lab](#5-ssrf-prevention-lab)
- [6. Secure file upload system](#6-secure-file-upload-system)
- [7. Threat modelling exercise](#7-threat-modelling-exercise)
- [8. CI/CD security pipeline](#8-cicd-security-pipeline)
- [9. Azure security implementation](#9-azure-security-implementation)
- [10. AI agent security lab](#10-ai-agent-security-lab)

Build these projects in your own local environment. Use fake users, fake records and test credentials. Do not deploy intentionally vulnerable versions publicly.

Each project has a learning goal, a deliberately weak starting pattern, a secure target and a test checklist.

## 1. Secure React application

### 1. Simple explanation

Build a small React app where users can add comments and profile links. Learn to render untrusted text safely and validate URLs.

### 2. Vulnerable code

```jsx
function Comment({ text }) {
  return <div dangerouslySetInnerHTML={{ __html: text }} />;
}
```

### 3. Secure code

```jsx
function Comment({ text }) {
  return <div>{text}</div>;
}
```

For rich text, sanitize HTML with DOMPurify before rendering. Validate user-supplied links to allow only the protocols and destinations your app needs.

### 4. How to test the fix

1. Enter `<img src=x onerror=alert(1)>` in a local test comment.
2. Confirm the vulnerable version can execute the event handler.
3. Switch to normal JSX text rendering.
4. Repeat the same input; it should display as text.
5. Test `javascript:` as a profile URL; it must be rejected.
6. Add a regression test so the behavior stays fixed.

**Portfolio evidence:** README, before/after screenshots, tests and a short explanation of the trust boundary.

---

## 2. JWT authentication system

### 1. Simple explanation

Build a Node.js API with registration, login and a protected profile route. Learn password hashing and token verification.

### 2. Vulnerable code

```javascript
// Vulnerable: decoded token claims are trusted without verification.
const claims = jwt.decode(token);
req.user = claims;
```

### 3. Secure code

Use a maintained library to verify signature and claims:

```javascript
const claims = jwt.verify(token, publicKey, {
  algorithms: ["RS256"],
  issuer: "https://identity.example.test/",
  audience: "learning-api"
});
req.user = claims;
```

Hash passwords using Argon2id or bcrypt. Keep signing keys outside source control and rotate them safely. Use an identity library for real OAuth/OIDC flows.

### 4. How to test the fix

1. Register a fake account and inspect the database; only a password hash should be stored.
2. Log in with the correct password; expect a valid test token.
3. Change one character in the token; expect 401.
4. Test an expired or wrong-audience token; expect 401.
5. Call the protected endpoint without a token; expect 401.
6. Test a valid but unauthorized user; expect 403.

**Portfolio evidence:** API collection, automated tests, architecture diagram and explanation of authentication vs authorization.

---

## 3. CSRF protection implementation

### 1. Simple explanation

Build a cookie-authenticated application with a state-changing form. Understand that browsers may attach session cookies automatically and why an anti-CSRF check is needed.

### 2. Vulnerable code

```javascript
app.post("/api/email", requireLogin, async (req, res) => {
  await updateEmail(req.user.id, req.body.email);
  res.sendStatus(204);
});
```

### 3. Secure code

Use a maintained CSRF protection library appropriate to your session setup. Apply its validation middleware to state-changing cookie-authenticated routes. Use secure SameSite cookies and validate Origin where suitable.

```javascript
app.post(
  "/api/email",
  requireLogin,
  csrfProtection,
  validateEmail,
  async (req, res) => {
    await updateEmail(req.user.id, req.body.email);
    res.sendStatus(204);
  }
);
```

Here `csrfProtection` represents a configured middleware from a suitable library; it is not an Express built-in function.

### 4. How to test the fix

1. Sign in to the local app using a test account.
2. Submit a valid email change with the expected CSRF token; expect success.
3. Repeat without the token; expect 403.
4. Repeat with an invalid token; expect 403.
5. Try a cross-origin form submission from a second local origin.
6. Confirm GET requests do not change account state.

**Portfolio evidence:** explain session cookie, CSRF token, SameSite, SOP and why CORS is not a CSRF replacement.

---

## 4. API security testing lab

### 1. Simple explanation

Build a small orders API with list, read, update and delete endpoints. Create two test users and test object-level and function-level authorization.

### 2. Vulnerable code

```javascript
app.get("/api/orders/:id", requireLogin, async (req, res) => {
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
  return res.json(order);
});
```

Add permission checks for admin-only functions, schema validation, rate limits and safe error handling.

### 4. How to test the fix

1. Create users Alice and Bob with separate orders.
2. Sign in as Alice and read Alice's order; expect success.
3. Change the ID to Bob's order; expect denial.
4. Try an admin endpoint as Alice; expect 403.
5. Send malformed input; expect 400.
6. Exceed a test rate limit; expect 429.
7. Automate these cases with Jest and Supertest.

**Portfolio evidence:** API test collection, test report and a table mapping each OWASP API risk to a control.

---

## 5. SSRF prevention lab

### 1. Simple explanation

Create a URL-preview feature that fetches information from a small allowlist of test hosts. Learn why arbitrary server-side URL fetching is dangerous.

### 2. Vulnerable code

```javascript
app.get("/preview", async (req, res) => {
  const response = await fetch(req.query.url);
  res.send(await response.text());
});
```

### 3. Secure code

Accept a known identifier and map it to a server-controlled URL:

```javascript
const previews = {
  docs: "https://docs.example.test",
  status: "https://status.example.test"
};

app.get("/preview/:name", async (req, res) => {
  const target = previews[req.params.name];
  if (!target) return res.sendStatus(404);

  const response = await fetch(target, {
    redirect: "manual",
    signal: AbortSignal.timeout(3000)
  });

  return res.json({ status: response.status });
});
```

A real implementation also needs DNS/IP checks, redirect validation, network egress restrictions, response-size limits and safe content handling.

### 4. How to test the fix

1. Request the approved `docs` preview; expect the controlled response.
2. Request an unknown name; expect 404.
3. Confirm users cannot provide an arbitrary URL.
4. Test redirect behavior with a local mock server.
5. Test network egress restrictions in a disposable lab.
6. Confirm no private, loopback or link-local destination can be reached.

**Portfolio evidence:** threat model showing the server as a network client and a test table of allowed and denied destinations.

---

## 6. Secure file upload system

### 1. Simple explanation

Build an upload feature for a small set of harmless file types. Learn to limit size, verify content, store files privately and enforce ownership.

### 2. Vulnerable code

```javascript
app.post("/upload", upload.single("file"), (req, res) => {
  fs.renameSync(req.file.path, "./public/" + req.file.originalname);
  res.sendStatus(200);
});
```

### 3. Secure code

Use a random server-generated storage key, private storage, size limits, content-signature checks and authorization. Do not trust the supplied filename or MIME type.

### 4. How to test the fix

1. Upload a permitted test image within the size limit; expect success after content validation.
2. Upload an oversized file; expect rejection.
3. Rename a non-image file to `.png`; expect content validation to reject it.
4. Try a path-like filename; confirm it is not used as a filesystem path.
5. Download as the owner; expect success.
6. Download as another user; expect denial.

**Portfolio evidence:** file validation flow, storage design and tests for invalid files and unauthorized download.

---

## 7. Threat modelling exercise

### 1. Simple explanation

Create a threat model for a simple job-board application. Identify data, actors, entry points, trust boundaries, threats and controls.

### 2. Vulnerable design

A job-board API lets employers update any job by ID, without checking who owns the job. The frontend hides edit buttons but the API does not enforce the rule.

### 3. Secure design

Document:
- Assets: accounts, job records, contact details and admin functions.
- Actors: candidate, employer, administrator and unauthenticated visitor.
- Trust boundaries: browser/API, API/database and API/third-party service.
- Threats: BOLA, account takeover, injection, SSRF and data leakage.
- Controls: server authorization, validation, safe queries, rate limits and monitoring.

### 4. How to test the fix

1. Draw a data-flow diagram.
2. Write at least five abuse cases.
3. Map each abuse case to a code or configuration control.
4. Write one negative test per control.
5. Ask another developer to review missing trust boundaries.

**Portfolio evidence:** data-flow diagram, STRIDE table, prioritized risks and test cases.

---

## 8. CI/CD security pipeline

### 1. Simple explanation

Build a GitHub Actions workflow that runs tests and basic security checks whenever code changes.

### 2. Vulnerable workflow

```yaml
permissions: write-all
```

This grants much more permission than most test jobs need.

### 3. Secure workflow

```yaml
name: Security checks

on:
  pull_request:

permissions:
  contents: read

jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npm test
      - run: npm audit
```

For hardened production workflows, pin third-party actions to reviewed full commit SHAs and configure each job with only the permissions it needs.

### 4. How to test the fix

1. Open a pull request in your test repository.
2. Confirm the workflow starts.
3. Confirm unit tests and dependency checks run.
4. Inspect the job token permissions; confirm they are read-only.
5. Add a harmless known vulnerable dependency in a disposable branch and confirm the scanner reports it.
6. Restore the safe dependency and confirm the report is clear.

**Portfolio evidence:** workflow YAML, successful run, sample finding and remediation.

---

## 9. Azure security implementation

### 1. Simple explanation

Deploy a small API to a development Azure environment. Use a managed identity to read a test secret from Key Vault and restrict access with Azure RBAC.

### 2. Vulnerable code

```javascript
const databasePassword = "hardcoded-password";
```

### 3. Secure code

Use a managed identity and Key Vault SDK:

```javascript
import { DefaultAzureCredential } from "@azure/identity";
import { SecretClient } from "@azure/keyvault-secrets";

const credential = new DefaultAzureCredential();
const client = new SecretClient(process.env.KEY_VAULT_URL, credential);
const secret = await client.getSecret("DemoDatabasePassword");
```

Assign the identity only the required permission. Do not expose the secret to the browser or logs.

### 4. How to test the fix

1. Create a test vault and fake secret in a development subscription.
2. Enable the app's managed identity.
3. Grant read access to the test secret only.
4. Confirm the app retrieves it.
5. Remove the permission and confirm the request fails.
6. Confirm the secret is absent from Git, build output and logs.
7. Delete lab resources and check the subscription for remaining charges.

**Portfolio evidence:** architecture diagram, role assignment scope and a permission-denied test.

---

## 10. AI agent security lab

### 1. Simple explanation

Build a small AI assistant with one read-only tool that can search public help articles. Learn why an agent must not have unrestricted access to data or actions.

### 2. Vulnerable code

```javascript
// Vulnerable concept: unrestricted tool execution.
await runAnyTool(modelToolName, modelArguments);
```

### 3. Secure code

Expose a small allowlist and validate arguments:

```javascript
const approvedTools = {
  searchHelp: async ({ query }) => {
    if (typeof query !== "string" || query.length > 200) {
      throw new Error("Invalid query");
    }
    return searchPublicHelpArticles(query);
  }
};

if (!Object.hasOwn(approvedTools, toolName)) {
  throw new Error("Tool not permitted");
}

const args = validateToolArguments(toolName, modelArguments);
const result = await approvedTools[toolName](args);
```

Do not expose secrets or private records in this lab. For real systems, tool code must also enforce the authenticated user's permissions and resource limits.

### 4. How to test the fix

1. Ask a normal help question; expect the read-only tool to work.
2. Ask the model to call an unapproved tool; expect no tool execution.
3. Send invalid tool arguments; expect rejection.
4. Add a fake prompt-injection sentence to a public test article; confirm it cannot grant new permissions.
5. Confirm no private data or credentials appear in model context or logs.

**Portfolio evidence:** tool allowlist, threat model, adversarial test cases and remediation report.
