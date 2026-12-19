# 07 — Application Security Tools

## Table of Contents

- [1. Burp Suite](#1-burp-suite)
- [2. OWASP ZAP](#2-owasp-zap)
- [3. Postman](#3-postman)
- [4. Semgrep](#4-semgrep)
- [5. SonarQube](#5-sonarqube)
- [6. Nmap](#6-nmap)
- [7. GitHub Advanced Security](#7-github-advanced-security)
- [Beginner self-check](#beginner-self-check)

Tools help you find issues. They do not decide by themselves whether an application is secure. Always confirm findings, understand the impact and retest after fixes.

## 1. Burp Suite

### 1. Simple explanation

Burp Suite is a web security testing toolkit. Its proxy lets you inspect and modify HTTP requests and responses between your browser and an application you are authorized to test.

### 2. Vulnerable testing approach

A risky approach is intercepting traffic to a public website you do not own and changing requests without permission.

### 3. Secure testing approach

Use Burp against a local lab or written-authorized test target. Configure your browser to use Burp's proxy, install its test CA only in a dedicated lab browser profile, and keep the scope limited to the lab host.

### 4. How to test the fix

1. Start a local test app.
2. Configure Burp Proxy for that local app only.
3. Browse to the app and inspect a request.
4. Send a request to Repeater and change a harmless test field.
5. Confirm server-side validation rejects invalid data.
6. Save a short report with endpoint, evidence, impact and remediation.

---

## 2. OWASP ZAP

### 1. Simple explanation

OWASP ZAP is an open-source web application security testing tool. It can proxy traffic, spider application pages and run passive or active scans.

### 2. Vulnerable testing approach

Running an aggressive active scan against a production site without permission may cause load, trigger real actions or disrupt service.

### 3. Secure testing approach

Use ZAP against a local or authorized staging app. Start with passive scanning. If active scanning is approved, use a test account and define the exact target scope.

### 4. How to test the fix

1. Start your local app.
2. Open ZAP and use its browser or configure your test browser.
3. Browse the app to populate the Sites tree.
4. Review passive alerts.
5. Fix one issue, such as a missing security header.
6. Re-scan and confirm the alert is resolved.

---

## 3. Postman

### 1. Simple explanation

Postman helps you send API requests and inspect responses. It is useful for checking authentication, validation, authorization and error handling.

### 2. Vulnerable testing approach

Testing only the happy path is incomplete:

```text
GET /api/profile
Authorization: Bearer valid-test-token
Expected: 200
```

This does not test what happens when the token is missing or the user lacks permission.

### 3. Secure testing approach

Create a collection with positive and negative cases. Use fake test tokens and environment variables. Do not store production secrets in shared collections.

### 4. How to test the fix

1. Test without an Authorization header; expect 401.
2. Test with an invalid token; expect 401.
3. Test with a valid but unauthorized user; expect 403 or the documented denial response.
4. Test valid input; expect success.
5. Test invalid input and unexpected fields; expect 400.
6. Keep sensitive values out of exported collection files.

---

## 4. Semgrep

### 1. Simple explanation

Semgrep scans source code for patterns that may be unsafe. It can help find risky patterns in JavaScript, TypeScript and many other languages.

### 2. Vulnerable code

```javascript
function showMessage(message) {
  element.innerHTML = message;
}
```

### 3. Secure code

```javascript
function showMessage(message) {
  element.textContent = message;
}
```

Run Semgrep with maintained rulesets appropriate to your stack. Review findings; a match is a clue that needs analysis, not always a confirmed exploit.

### 4. How to test the fix

1. Save the vulnerable example in a test file.
2. Run Semgrep with a relevant JavaScript security ruleset.
3. Confirm the unsafe sink is reported when a matching rule exists.
4. Change to `textContent`.
5. Run the scan again and review the updated result.

---

## 5. SonarQube

### 1. Simple explanation

SonarQube analyzes code quality and security-related patterns. It can report bugs, code smells and security hotspots.

A security hotspot is code that should be reviewed; it is not necessarily a confirmed vulnerability.

### 2. Vulnerable code

```javascript
const sql = "SELECT * FROM accounts WHERE id = " + req.query.id;
db.query(sql);
```

### 3. Secure code

```javascript
db.query(
  "SELECT * FROM accounts WHERE id = ?",
  [req.query.id]
);
```

Use the syntax supported by your database driver. Add SonarQube analysis to the CI pipeline and set a clear quality gate.

### 4. How to test the fix

1. Run analysis against a local branch containing the unsafe query.
2. Review the reported issue or hotspot.
3. Replace concatenation with a parameterized query.
4. Run analysis again.
5. Confirm the finding is resolved or documented with a reasoned review.

---

## 6. Nmap

### 1. Simple explanation

Nmap discovers hosts and services on a network. Security teams use it to understand what is exposed.

### 2. Vulnerable testing approach

Scanning public IP ranges or networks without authorization can violate policy or disrupt services.

### 3. Secure testing approach

Scan only localhost, a private lab subnet you own, or a target for which you have explicit permission. Start with a simple, low-impact scan.

```bash
nmap -sV 127.0.0.1
```

### 4. How to test the fix

1. Start a test service locally on a known port.
2. Run the scan against 127.0.0.1 only.
3. Confirm Nmap identifies the test service.
4. Stop the service and run the scan again.
5. Confirm the port is no longer reported as open.

---

## 7. GitHub Advanced Security

### 1. Simple explanation

GitHub Advanced Security capabilities can help identify vulnerable dependencies, leaked secrets and code security issues. Availability depends on repository visibility, plan and organization configuration.

### 2. Vulnerable practice

A repository may contain a credential in source code:

```javascript
const serviceToken = "fake-example-token-for-training";
```

Never put real credentials in this example or in Git.

### 3. Secure practice

```javascript
const serviceToken = process.env.SERVICE_TOKEN;
if (!serviceToken) throw new Error("Missing SERVICE_TOKEN");
```

Enable the relevant code scanning, secret scanning and dependency review features available to your repository. Protect default branches and require review for changes that affect workflows or security configuration.

### 4. How to test the fix

1. Enable the relevant repository security features if available.
2. Use a clearly fake training string to confirm the scanner configuration; do not commit a real key.
3. Review dependency alerts and code scanning results.
4. Move runtime secrets to secure configuration and rotate any real exposed credential.
5. Confirm branch protections and security checks run on a test pull request.

---

## Beginner self-check

1. What is the difference between a proxy and a code scanner?
2. Why should active scans be run only against an authorized target?
3. What is the difference between a finding and a confirmed vulnerability?
4. Why is a Postman happy-path test not enough?
5. What can secret scanning detect?
