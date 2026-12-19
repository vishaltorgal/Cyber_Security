# 11 — Security Interview Preparation

## Table of Contents

- [1. Application security questions](#1-application-security-questions)
- [2. Web security scenarios](#2-web-security-scenarios)
- [3. API security questions](#3-api-security-questions)
- [4. Cloud security questions](#4-cloud-security-questions)
- [5. Secure code review exercises](#5-secure-code-review-exercises)
- [6. Practical security assessments](#6-practical-security-assessments)
- [Beginner interview practice](#beginner-interview-practice)
- [Answer framework](#answer-framework)

Use these notes to practise explaining a vulnerability in plain language, finding the unsafe code, showing the fix and describing how you would prove the fix works.

## 1. Application security questions

### 1. Simple explanation

AppSec interviews check whether you can identify security risks during design, code review and testing.

### 2. Vulnerable code

```javascript
app.get("/profile/:id", async (req, res) => {
  const profile = await User.findById(req.params.id);
  res.json(profile);
});
```

Question: what if one user requests another user's profile?

### 3. Secure code

```javascript
app.get("/profile/:id", requireLogin, async (req, res) => {
  const profile = await User.findOne({
    _id: req.params.id,
    ownerId: req.user.id
  });

  if (!profile) return res.sendStatus(404);
  return res.json(profile);
});
```

An interview answer should mention object-level authorization on the server, not just hiding links in the UI.

### 4. How to test the fix

Explain the Alice/Bob test: Alice can access her own profile but cannot access Bob's profile by changing the ID.

---

## 2. Web security scenarios

### 1. Simple explanation

You may be asked to review frontend or browser behavior for XSS, CSRF, cookies, SOP, CORS, redirects and security headers.

### 2. Vulnerable code

```javascript
element.innerHTML = userInput;
```

### 3. Secure code

```javascript
element.textContent = userInput;
```

For rich HTML, use a maintained sanitizer. For cookie-based state-changing requests, use an appropriate CSRF defence. Configure cookies with HttpOnly, Secure and deliberate SameSite settings.

### 4. How to test the fix

Describe the exact input, browser behavior, server response and expected result. For XSS, repeat a harmless test payload. For CSRF, submit a state-changing request without a valid token and expect rejection.

---

## 3. API security questions

### 1. Simple explanation

Expect questions about authentication, authorization, BOLA, BFLA, validation, mass assignment, rate limiting and API inventory.

### 2. Vulnerable code

```javascript
await Order.updateOne({ _id: req.params.id }, req.body);
```

### 3. Secure code

```javascript
await Order.updateOne(
  { _id: req.params.id, ownerId: req.user.id },
  { $set: { deliveryNote: validatedDeliveryNote } }
);
```

### 4. How to test the fix

Explain how you would test an unauthenticated request, a valid user, a different user's object ID, an unexpected property and a request rate above the configured limit.

---

## 4. Cloud security questions

### 1. Simple explanation

Cloud interviews often focus on identity, least privilege, network exposure, secrets, encryption, monitoring and incident response.

### 2. Vulnerable configuration

Giving a web application broad subscription Owner permissions when it only needs to read one secret.

### 3. Secure configuration

Use a managed identity with the minimum Key Vault permission at the narrowest practical scope. Restrict network access and monitor access events.

### 4. How to test the fix

Show that the application can read the approved test secret but cannot read another vault or modify unrelated resources.

---

## 5. Secure code review exercises

### 1. Simple explanation

A code review exercise gives you a small piece of code and asks you to find security weaknesses.

### 2. Vulnerable code

```javascript
app.patch("/users/:id", requireLogin, async (req, res) => {
  await User.updateOne({ _id: req.params.id }, req.body);
  res.sendStatus(204);
});
```

### 3. Secure code

```javascript
app.patch("/me", requireLogin, async (req, res) => {
  const displayName = validateDisplayName(req.body.displayName);

  await User.updateOne(
    { _id: req.user.id },
    { $set: { displayName } }
  );

  res.sendStatus(204);
});
```

### 4. How to test the fix

Identify the vulnerable trust assumptions, propose the change, and test:
- Another user's ID.
- An unexpected admin field.
- Invalid input.
- Missing authentication.

---

## 6. Practical security assessments

### 1. Simple explanation

A practical assessment asks you to investigate an application, identify risks, demonstrate impact safely and recommend fixes.

### 2. Vulnerable approach

Reporting every scanner finding as a confirmed critical vulnerability without verifying it or explaining the business impact.

### 3. Secure approach

For each finding, document:
- Affected asset and endpoint.
- Preconditions and required privileges.
- Safe reproduction steps.
- Actual impact and realistic severity.
- Evidence with secrets and personal data removed.
- Recommended fix and retest result.

### 4. How to test the fix

Reproduce the issue in an authorized test environment, apply the fix, repeat the same steps, run regression tests and document whether the risk is resolved or remains.

---

## Beginner interview practice

Answer these aloud in your own words:

1. Explain XSS to a frontend developer.
2. Why does HttpOnly not stop CSRF?
3. Does SOP stop every cross-origin request?
4. What is the difference between CORS and CSRF protection?
5. Explain BOLA with an orders API.
6. Why is JWT decoding not the same as JWT verification?
7. What is the difference between SAST, DAST and SCA?
8. How would you investigate an SSRF risk?
9. Why should an AI agent not decide its own permissions?
10. How do you prove that a security fix works?

## Answer framework

Use this structure in interviews:

1. **Definition:** explain the issue in one or two sentences.
2. **Example:** show where it can happen.
3. **Impact:** explain what an attacker may achieve.
4. **Fix:** describe the correct control.
5. **Verification:** explain the test that proves the control works.
