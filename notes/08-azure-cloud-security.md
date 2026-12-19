# 08 — Azure Cloud Security

## Table of Contents

- [1. Microsoft Entra ID](#1-microsoft-entra-id)
- [2. Azure RBAC](#2-azure-rbac)
- [3. Managed identities](#3-managed-identities)
- [4. Azure Key Vault](#4-azure-key-vault)
- [5. Private Endpoints](#5-private-endpoints)
- [6. Azure API Management](#6-azure-api-management)
- [7. Microsoft Defender for Cloud](#7-microsoft-defender-for-cloud)
- [8. Azure networking security](#8-azure-networking-security)
- [9. Logging and monitoring in Azure](#9-logging-and-monitoring-in-azure)
- [Beginner self-check](#beginner-self-check)

These notes introduce Microsoft Azure security concepts. Use a separate development subscription where possible, set spending alerts and delete test resources when finished.

## 1. Microsoft Entra ID

### 1. Simple explanation

Microsoft Entra ID is Microsoft's cloud identity and access management service. It helps users and applications sign in and obtain identities that can be used to access resources.

### 2. Vulnerable practice

A backend application may accept a user ID or role directly from a request body:

```javascript
// Vulnerable: trusts client-supplied identity information.
app.get("/admin", (req, res) => {
  if (req.query.role === "admin") return res.send("Welcome");
  res.sendStatus(403);
});
```

### 3. Secure practice

Authenticate through a trusted identity provider and validate tokens on the backend. Use verified claims to establish identity, then apply application authorization:

```javascript
app.get("/admin", requireVerifiedIdentity, requirePermission("admin:read"), adminHandler);
```

For Microsoft identity, use Microsoft's supported identity libraries and validate the access token for the API's audience, issuer, signature, expiry and required scopes/roles.

### 4. How to test the fix

1. Create test users with different roles in a development tenant.
2. Sign in as a basic user; call an admin endpoint; expect denial.
3. Sign in as an authorized admin; expect access.
4. Try an expired or wrong-audience token; expect rejection.
5. Confirm the API does not trust a role supplied in the URL or body.

---

## 2. Azure RBAC

### 1. Simple explanation

Azure Role-Based Access Control (Azure RBAC) decides who can perform which actions on Azure resources and at what scope.

Assign only the permissions needed. Scope can be a management group, subscription, resource group or individual resource.

### 2. Vulnerable configuration

Giving every developer Owner access to an entire subscription is usually excessive.

### 3. Secure configuration

Use the least-privilege built-in role at the narrowest practical scope. Example command (review the subscription, resource group, principal and role before running):

```bash
az role assignment create \
  --assignee "<test-user-or-managed-identity-id>" \
  --role "Reader" \
  --scope "/subscriptions/<subscription-id>/resourceGroups/<test-rg>"
```

Do not paste real tenant, subscription or user identifiers into a public repository.

### 4. How to test the fix

1. Create a disposable resource group in a development subscription.
2. Assign a test identity Reader at that resource-group scope.
3. Sign in as that identity and list/view resources; expect success.
4. Try to create or delete a resource; expect authorization failure.
5. Confirm the identity cannot access unrelated resource groups.

---

## 3. Managed identities

### 1. Simple explanation

A managed identity gives an Azure-hosted service an identity without requiring you to store a password or client secret in your code.

Azure manages the identity credential lifecycle. You still need to assign the identity the correct resource permissions.

### 2. Vulnerable code

```javascript
// Vulnerable practice: hardcode a service principal secret.
const clientSecret = "do-not-put-real-secrets-here";
```

### 3. Secure code

Use Azure Identity's DefaultAzureCredential so the app can use a managed identity in Azure and a supported developer login locally:

```javascript
import { DefaultAzureCredential } from "@azure/identity";
import { SecretClient } from "@azure/keyvault-secrets";

const credential = new DefaultAzureCredential();
const vaultUrl = process.env.KEY_VAULT_URL;

const client = new SecretClient(vaultUrl, credential);
const secret = await client.getSecret("DemoApiKey");
```

Assign the managed identity only the required Key Vault data-plane permissions. The secret value should not be logged or returned to the browser.

### 4. How to test the fix

1. Run locally with your approved developer identity.
2. Confirm the app can retrieve a test secret.
3. Deploy to a development Azure host with a managed identity enabled.
4. Grant the identity narrowly scoped access.
5. Confirm it can read the approved test secret and cannot access another vault.
6. Search the code and configuration for client secrets; none should be needed for this identity flow.

---

## 4. Azure Key Vault

### 1. Simple explanation

Azure Key Vault stores and controls access to secrets, keys and certificates. It helps keep sensitive values out of source code and ordinary configuration files.

### 2. Vulnerable code

```javascript
const apiKey = "real-api-key-would-be-a-secret";
```

### 3. Secure code

Retrieve a secret at runtime using a managed identity and the Azure SDK:

```javascript
import { DefaultAzureCredential } from "@azure/identity";
import { SecretClient } from "@azure/keyvault-secrets";

const credential = new DefaultAzureCredential();
const client = new SecretClient(
  process.env.KEY_VAULT_URL,
  credential
);

const { value } = await client.getSecret("PartnerApiKey");
if (!value) throw new Error("Required secret is unavailable");
```

Use Key Vault RBAC or access policies according to your organization's design. Enable logging, rotation and recovery protections appropriate to the data's risk.

### 4. How to test the fix

1. Create a test vault and fake secret.
2. Give the development identity only the necessary read permission.
3. Run the app; expect it to retrieve the test secret.
4. Remove the permission; expect access to fail.
5. Confirm secret values do not appear in logs, responses or repository files.
6. Test rotation with a new test value.

---

## 5. Private Endpoints

### 1. Simple explanation

A Private Endpoint gives an Azure service a private IP address in your virtual network. It helps clients reach supported services through private connectivity instead of relying only on public exposure.

A private endpoint does not automatically secure the whole network. DNS, routing, network rules and identity permissions must also be configured.

### 2. Vulnerable configuration

A storage or database service may allow public network access when the design requires private-only access.

### 3. Secure configuration

Use a Private Endpoint, configure the correct private DNS zone and restrict public network access according to your service design. The exact settings differ by Azure resource type.

### 4. How to test the fix

1. Deploy a test service and private endpoint in a development virtual network.
2. From a connected test VM, resolve the service hostname; confirm it resolves to the private address as designed.
3. Connect from the approved network; expect access.
4. Try connecting from an untrusted external network; expect the public path to be blocked if public access is disabled.
5. Confirm identity permissions are still required.

---

## 6. Azure API Management

### 1. Simple explanation

Azure API Management (APIM) acts as a managed gateway for APIs. It can help publish APIs, apply policies, manage subscriptions, transform requests and monitor usage.

APIM does not replace authorization inside the backend service.

### 2. Vulnerable configuration

A public API gateway may expose every backend route without authentication, quotas or appropriate policy.

### 3. Secure configuration

Apply an authentication policy, appropriate rate/quota controls, TLS and route restrictions. Validate tokens using APIM policies where appropriate, and keep backend authorization in place.

Illustrative policy shape (the exact issuer, audience and key configuration must match your identity provider):

```xml
<policies>
  <inbound>
    <base />
    <validate-jwt header-name="Authorization"
                  failed-validation-httpcode="401">
      <openid-config url="https://login.microsoftonline.com/<tenant-id>/v2.0/.well-known/openid-configuration" />
      <audiences>
        <audience>api://your-api-application-id</audience>
      </audiences>
    </validate-jwt>
  </inbound>
  <backend><base /></backend>
  <outbound><base /></outbound>
  <on-error><base /></on-error>
</policies>
```

Do not deploy placeholder IDs. Configure allowed issuers, audiences, required claims and rate limits for your service.

### 4. How to test the fix

1. Call the test API without a token; expect 401.
2. Call it with an invalid or wrong-audience token; expect 401.
3. Call it with a valid test token; expect the request to reach the backend.
4. Exceed the configured rate limit; expect throttling.
5. Confirm backend authorization still blocks users without object permissions.

---

## 7. Microsoft Defender for Cloud

### 1. Simple explanation

Microsoft Defender for Cloud helps assess cloud security posture and detect threats across supported workloads. It provides recommendations and security alerts.

It is not a substitute for secure architecture, patching and incident response.

### 2. Vulnerable practice

Ignoring security recommendations and leaving exposed resources or unpatched workloads in place.

### 3. Secure practice

Enable the plans and assessments appropriate to the workload and budget. Review recommendations, prioritize by risk and assign owners. Configure alert routing and investigate alerts using your incident process.

### 4. How to test the fix

1. Open Defender for Cloud in a development subscription.
2. Review secure score and recommendations.
3. Create a harmless test misconfiguration only in a disposable lab if you need to observe detection.
4. Confirm the recommendation or alert appears.
5. Fix the test misconfiguration and verify the status changes.

---

## 8. Azure networking security

### 1. Simple explanation

Azure networking controls how workloads communicate. Important building blocks include virtual networks, subnets, network security groups, firewalls, route tables and private DNS.

### 2. Vulnerable configuration

An NSG rule that allows inbound traffic from any source to every port may expose services unnecessarily.

### 3. Secure configuration

Allow only required source ranges, destination ports and protocols. Put services in appropriate subnets, use private connectivity for internal services and review outbound access too.

### 4. How to test the fix

1. Create a disposable test VM and service.
2. Confirm the required port is reachable from the approved test network.
3. Try from a source network that should be blocked; expect failure.
4. Review effective NSG rules and routes.
5. Confirm management ports are not exposed to the public internet.

---

## 9. Logging and monitoring in Azure

### 1. Simple explanation

Azure monitoring tools collect logs, metrics and alerts to help operations and security teams understand events. Depending on the workload, services may include Azure Monitor, Log Analytics and Microsoft Sentinel.

### 2. Vulnerable practice

A system records no authentication or administrative events, or logs credentials and tokens in plain text.

### 3. Secure practice

Collect relevant platform and application logs, protect log access, configure retention, avoid sensitive values and create alerts for important events. Send audit events to a central location according to your organization's requirements.

### 4. How to test the fix

1. Trigger a test login failure and administrative action.
2. Confirm expected events arrive in the configured workspace.
3. Search for the fake test password and token; they must not appear.
4. Trigger a test alert condition.
5. Confirm the alert reaches its assigned owner and has a documented response process.

---

## Beginner self-check

1. What does Microsoft Entra ID provide?
2. Why should Azure RBAC follow least privilege?
3. How does a managed identity reduce secret-handling risk?
4. What does Key Vault store?
5. Does a Private Endpoint automatically grant a user access?
6. Why does API Management not replace backend authorization?
7. What are NSGs used for?
8. Why should cloud logs avoid tokens and passwords?
