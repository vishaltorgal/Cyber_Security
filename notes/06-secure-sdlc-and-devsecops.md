# 06 — Secure SDLC and DevSecOps

## Table of Contents

- [1. Secure Software Development Lifecycle (SSDLC)](#1-secure-software-development-lifecycle-ssdlc)
- [2. Threat modelling](#2-threat-modelling)
- [3. Security requirements](#3-security-requirements)
- [4. Secure code review](#4-secure-code-review)
- [5. CI/CD pipeline security](#5-cicd-pipeline-security)
- [6. SAST — Static Application Security Testing](#6-sast-—-static-application-security-testing)
- [7. DAST — Dynamic Application Security Testing](#7-dast-—-dynamic-application-security-testing)
- [8. SCA — Software Composition Analysis](#8-sca-—-software-composition-analysis)
- [9. Dependency scanning](#9-dependency-scanning)
- [10. Secret scanning](#10-secret-scanning)
- [11. Software supply chain security](#11-software-supply-chain-security)
- [12. Container security](#12-container-security)
- [13. Infrastructure as Code (IaC) security](#13-infrastructure-as-code-iac-security)
- [Beginner self-check](#beginner-self-check)

Secure SDLC means building security into the whole software lifecycle: planning, design, coding, testing, deployment and maintenance.

## 1. Secure Software Development Lifecycle (SSDLC)

### 1. Simple explanation

A normal development process asks, “Does the feature work?” A secure development process also asks, “How could this feature be misused, and how will we prevent that?”

Security is not only a final penetration test. It starts during planning and continues after release.

### 2. Vulnerable process

A team releases a new payment feature without:
- Defining who can initiate or approve a payment.
- Setting transaction limits.
- Considering abuse cases.
- Testing unauthorized requests.

### 3. Secure process

Add security activities to each stage:

```text
Plan      -> identify sensitive data and abuse cases
Design    -> threat model and define security controls
Develop   -> secure coding and peer review
Test      -> unit, integration, SAST, DAST and dependency checks
Deploy    -> protect secrets and deployment permissions
Operate   -> monitor, patch and respond to incidents
```

### 4. How to test the fix

1. Choose one feature, such as profile update.
2. Check that security requirements are documented before coding.
3. Confirm code review includes security questions.
4. Run automated tests and scanners.
5. Verify deployment secrets and permissions.
6. Confirm monitoring and an owner exist after release.

---

## 2. Threat modelling

### 1. Simple explanation

Threat modelling is a structured way to think about what can go wrong before or during design.

Ask:
- What are we building?
- What data and assets need protection?
- Who might attack it, and how?
- What controls reduce the risk?
- How will we test those controls?

A useful beginner method is STRIDE: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service and Elevation of Privilege.

### 2. Vulnerable design

A file-sharing feature lets every logged-in user fetch any file by changing its numeric ID. The design assumes a random-looking ID is enough protection.

### 3. Secure design

Draw the data flow and identify trust boundaries. Define controls:
- Authenticate every request.
- Check file ownership or sharing permission on every read.
- Keep the storage bucket private.
- Log downloads without recording secrets.
- Rate-limit bulk downloads.

### 4. How to test the fix

1. Draw a simple diagram of browser, API and storage.
2. Mark where user input enters and where sensitive data is stored.
3. List at least one STRIDE threat for each trust boundary.
4. Map each threat to a control and a test.
5. Ask a second person to review the assumptions.

---

## 3. Security requirements

### 1. Simple explanation

Security requirements describe what the application must do to protect users and data. They should be testable, not vague.

### 2. Vulnerable requirement

“Only authorized users should access invoices.”

This is too vague. It does not say who is authorized or how access is checked.

### 3. Secure requirement

Write a testable requirement:

```text
An authenticated user may read an invoice only when the user
belongs to the invoice's tenant and has the invoice:read permission.
The API must return 403 or 404 for all other requests.
```

Add requirements for logging, rate limits, data retention, secret handling and encryption based on the feature's risk.

### 4. How to test the fix

1. Turn each security requirement into positive and negative test cases.
2. Check that every test has a measurable expected result.
3. Run the tests against the API.
4. Confirm failed requirements block release or create a tracked risk.

---

## 4. Secure code review

### 1. Simple explanation

Secure code review means checking code for security mistakes before it is merged.

Look for trust boundaries: user input, authorization decisions, database queries, file paths, redirects, external requests and secret handling.

### 2. Vulnerable code

```javascript
app.patch("/users/:id", requireLogin, async (req, res) => {
  await User.updateOne({ _id: req.params.id }, req.body);
  res.sendStatus(204);
});
```

Review questions reveal two problems: no object ownership check and unrestricted update fields.

### 3. Secure code

```javascript
app.patch("/me", requireLogin, async (req, res) => {
  const displayName = req.body.displayName;

  if (typeof displayName !== "string" ||
      displayName.length < 1 ||
      displayName.length > 40) {
    return res.status(400).json({ error: "Invalid display name" });
  }

  await User.updateOne(
    { _id: req.user.id },
    { $set: { displayName } }
  );

  return res.sendStatus(204);
});
```

### 4. How to test the fix

1. Review the route and identify every user-controlled value.
2. Try changing another user's ID; expect denial.
3. Try to set a privileged field; expect no change.
4. Try invalid input; expect 400.
5. Review tests and confirm each security requirement has coverage.

---

## 5. CI/CD pipeline security

### 1. Simple explanation

CI/CD automatically builds, tests and deploys code. If an attacker can change the pipeline or steal its credentials, they may alter software or deploy malicious code.

### 2. Vulnerable workflow

```yaml
# Risky example: broad write permissions for every workflow job.
permissions: write-all
```

### 3. Secure workflow

Start with no permissions, then grant only what a job needs:

```yaml
name: CI

on:
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npm test
```

For production:
- Pin third-party actions to verified full commit SHAs.
- Avoid running untrusted pull-request code with secrets.
- Use protected environments and approvals for deployment.
- Use short-lived cloud credentials with OIDC where possible.
- Keep runner permissions minimal and patch runners.

The action versions above are readable examples; for a hardened workflow, pin each action to a reviewed full commit SHA.

### 4. How to test the fix

1. Open the workflow file and inspect its permissions.
2. Confirm a pull-request workflow has read-only access unless more is required.
3. Create a test pull request and run the workflow.
4. Confirm tests run but the job cannot publish or modify repository content.
5. Confirm deployment secrets are available only to the protected deployment job/environment.

---

## 6. SAST — Static Application Security Testing

### 1. Simple explanation

SAST examines source code without running the application. It looks for patterns that may indicate vulnerabilities, such as unsafe HTML sinks or hardcoded secrets.

SAST can produce false positives and cannot prove an application is secure.

### 2. Vulnerable code

```javascript
function renderComment(comment) {
  element.innerHTML = comment;
}
```

### 3. Secure code

```javascript
function renderComment(comment) {
  element.textContent = comment;
}
```

Use a SAST tool with rules for your languages and frameworks, then review findings rather than blindly suppressing them.

### 4. How to test the fix

1. Run a SAST scan against a local branch containing the unsafe example.
2. Confirm the tool flags the risky sink if a matching rule is enabled.
3. Replace it with the safe implementation.
4. Run the scan again.
5. Review the report and confirm the relevant finding is resolved.

---

## 7. DAST — Dynamic Application Security Testing

### 1. Simple explanation

DAST tests a running application from the outside. It sends requests and checks how the app responds.

DAST can find runtime issues such as missing headers, injection indicators and insecure configurations. It does not see every internal code path.

### 2. Vulnerable test setup

Scanning a live production website without permission or scope is unsafe and may disrupt service.

### 3. Secure test setup

Run DAST against a local or authorized test deployment. Define scan scope and use a non-production account with fake data. Start with passive scanning; enable active tests only when you understand their impact.

### 4. How to test the fix

1. Start your own test application.
2. Configure the scanner to target only the local test host.
3. Run a passive scan and review headers/cookies.
4. Fix a finding in the test app.
5. Run the same scan again and compare the report.
6. Do not scan third-party systems without explicit permission.

---

## 8. SCA — Software Composition Analysis

### 1. Simple explanation

SCA checks the third-party libraries your project uses. It identifies known vulnerable versions and may provide license or dependency information.

### 2. Vulnerable dependency

```json
{
  "dependencies": {
    "some-library": "1.0.0"
  }
}
```

This is only an illustration: a version is vulnerable only if a trustworthy advisory says so.

### 3. Secure approach

Use supported versions, lock dependencies, monitor advisories and update deliberately:

```bash
npm ci
npm audit
npm audit fix
```

Review changes before merging. Do not use `npm audit fix --force` without understanding potentially breaking major-version upgrades.

### 4. How to test the fix

1. Run SCA against a test branch.
2. Review the package, advisory, affected version and fixed version.
3. Update the dependency and regenerate the lockfile using the package manager.
4. Run unit and integration tests.
5. Re-run SCA and confirm the known issue is no longer reported.

---

## 9. Dependency scanning

### 1. Simple explanation

Dependency scanning checks direct and transitive packages. A dependency can introduce risk even if you did not write or directly install it yourself.

### 2. Vulnerable practice

```bash
# Risky habit: install unreviewed packages by guessing package names.
npm install a-random-package-name
```

### 3. Secure practice

```bash
# Install from the reviewed project manifest and lockfile.
npm ci

# Review dependency tree.
npm ls --all

# Check known advisories.
npm audit
```

Use trusted registries, lockfiles, update review and automated alerts. Verify package names and maintainers before adding dependencies.

### 4. How to test the fix

1. Run the scanner on the project.
2. Inspect direct and transitive findings.
3. Update or remove affected dependencies.
4. Run automated tests.
5. Confirm the scanner report changes as expected.

---

## 10. Secret scanning

### 1. Simple explanation

Secret scanning looks for credentials accidentally committed to a repository, such as API keys, passwords, private keys or tokens.

A leaked secret must be treated as compromised even if the commit is later deleted.

### 2. Vulnerable code

```javascript
// Do not commit real credentials.
const apiKey = "example-real-looking-key";
```

### 3. Secure code

```javascript
const apiKey = process.env.PAYMENT_API_KEY;

if (!apiKey) {
  throw new Error("Missing PAYMENT_API_KEY");
}
```

Use secret scanning in the hosting platform and/or a local tool. Add a pre-commit check where useful, but do not rely on it as the only protection.

### 4. How to test the fix

1. Create a harmless fake test key with a recognizable dummy pattern.
2. Put it in a disposable test branch.
3. Run your secret scanner and confirm the test pattern is detected if supported.
4. Move configuration to a safe local variable or secret store.
5. Re-scan.
6. If a real key was ever pushed, revoke and rotate it immediately.

---

## 11. Software supply chain security

### 1. Simple explanation

The software supply chain includes source code, developers, dependencies, build systems, artifacts and release processes. A weakness in any part can affect the software delivered to users.

### 2. Vulnerable process

- Download build scripts from an unknown location.
- Use unpinned third-party actions.
- Allow anyone to publish releases.
- Skip artifact integrity and provenance checks.

### 3. Secure process

- Review and pin dependencies and build actions.
- Protect branches and require review.
- Restrict publishing credentials.
- Generate and verify artifact provenance/attestations where supported.
- Sign releases and protect signing keys.
- Keep build environments isolated.

### 4. How to test the fix

1. Review the dependency and build-action list.
2. Confirm third-party actions are pinned to reviewed immutable references.
3. Confirm only approved workflows can publish releases.
4. Verify the release artifact's signature or attestation using the documented process.
5. Attempt a release from an unapproved branch; expect it to be blocked.

---

## 12. Container security

### 1. Simple explanation

A container packages an application and its dependencies. Containers are not automatically secure; a vulnerable image or excessive runtime permission can expose the host or application.

### 2. Vulnerable Dockerfile

```dockerfile
FROM node:latest
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "server.js"]
```

This uses a moving base tag, copies everything (possibly secrets) and does not define a non-root runtime user.

### 3. Secure Dockerfile

```dockerfile
FROM node:22-bookworm-slim

WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev

COPY --chown=node:node . .
USER node

ENV NODE_ENV=production
CMD ["node", "server.js"]
```

Also use a reviewed base image digest, a `.dockerignore` file, vulnerability scanning, read-only filesystem where possible, dropped Linux capabilities and resource limits. Pinning a digest requires updating it intentionally.

### 4. How to test the fix

1. Build the image.
2. Inspect the configured user; confirm the app does not run as root.
3. Scan the image for known vulnerabilities.
4. Confirm secret files are not included in the image.
5. Run with least privileges and test normal app behavior.
6. Verify the container has memory and CPU limits in deployment.

---

## 13. Infrastructure as Code (IaC) security

### 1. Simple explanation

Infrastructure as Code defines cloud resources using files. A configuration mistake can create a public database, an overly permissive role or an exposed storage account.

### 2. Vulnerable configuration

```hcl
resource "example_storage" "uploads" {
  public_access = true
}
```

This is illustrative provider-neutral pseudocode.

### 3. Secure configuration

```hcl
resource "example_storage" "uploads" {
  public_access = false
}
```

Use the actual cloud provider's private-access settings, encryption, identity permissions and network controls. Scan IaC before deployment and use policy-as-code to block risky configurations.

### 4. How to test the fix

1. Run an IaC scanner on the intentionally unsafe test file.
2. Confirm public access is detected.
3. Change the configuration to private access.
4. Re-run the scanner.
5. Inspect the planned changes before applying.
6. Verify the deployed resource is private using the cloud console or CLI.

---

## Beginner self-check

1. Why should security requirements be written before coding?
2. What does threat modelling help a team discover?
3. What is the difference between SAST and DAST?
4. What does SCA inspect?
5. What should you do if a real secret is committed?
6. Why should CI jobs use least-privilege permissions?
7. Why should containers avoid running as root?
8. What can an IaC scanner find?
