# Cyber_Security (2026–2027)

### Table of Contents

1. [Road Map](#1-road-map)
2. Cybersecurity Fundamentals
   - [HTTPS and TLS](#https-and-tls)
   - [Session](#Session)
   - [OWASP Top 10](#owasp-top-10)
3. [API Security](#api-security)
4. [XSS Attacks](#xss-attacks)

## 1. **Road Map**

## 2. **Cybersecurity fundamentals**

### HTTPS and TLS
- This is particularly important in cybersecurity.
- Imagine sending your password over the internet.
- Without encryption, someone who can observe the network traffic might be able to read it.
- TLS protects the communication between your browser and the server.

### How does TLS work? (Simplified)
- When you visit an HTTPS website:
- Your browser contacts the server.
- The server presents its digital certificate.
- Your browser checks whether the certificate is trusted and valid for the website.
- They negotiate encryption keys using a TLS handshake.
- They communicate using encrypted data.

**Important**: HTTPS protects data while travelling between browser and server. It does not automatically protect against a compromised server, malicious JavaScript, or broken backend permissions.

### Session
