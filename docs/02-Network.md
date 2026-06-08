# General Concepts

## Network Communication

### Secure Connection

* HTTPS (TLS)

  * Secure connection
  * CIA (Confidentiality, Integrity, Availability)

### Server Trust Evaluation

Trust custom certificates for:

* Self-hosted environments
* Limiting the set of trusted CAs
* Trusting additional CAs

Trust mechanisms:

* Certificate Pinning
* Identity Pinning
* Public Key Pinning

> Identity Pinning and Public Key Pinning are alternatives to certificate-based trust validation.

**Note:**

* Lack of CA pinning is **not** a vulnerability.
* CA pinning is required only for **MASVS-L2**.

### Recommended TLS Settings

* SSL → Deprecated
* TLS:

  * TLS 1.0
  * TLS 1.1
  * TLS 1.2
  * TLS 1.3

### Cipher Suite Terminology

```
Protocol_KeyExchangeAlgorithm_WITH_BlockCipher_IntegrityCheckAlgorithm
```

---

## Intercepting Network Traffic

### Man-in-the-Middle (MITM)

#### Intercepting Flutter HTTPS Traffic

##### Disable TLS Verification

**reFlutter**

* Run reFlutter
* Sign the output APK
* Install the modified APK

**Frida**

* Inject code using:

  * https://github.com/NVISOsecurity/disable-flutter-tls-verification

* Add iptables rules on the device:

```bash
iptables -t nat -A OUTPUT -p tcp --dport 80 -j DNAT --to-destination <Your-Proxy-IP>:8080

iptables -t nat -A OUTPUT -p tcp --dport 443 -j DNAT --to-destination <Your-Proxy-IP>:8080
```

### Tools

#### HTTP

* Burp Suite
* ZAP

#### Non-HTTP

* Burp Extensions
* mitmrelay

#### PolarProxy (Passive)

* Uses TLS pre-master secrets
* Writes keys to a file for Wireshark decryption

---

## Passive Eavesdropping

Used for:

* MITM troubleshooting
* Identifying plaintext protocols:

  * DNS
  * SMB
  * Firebase
  * Google Messaging
* Analyzing non-proxy-aware applications
* Detecting network anomalies and unintended data leaks

---

# Tests

## MASTG-TEST-0019: Data Encryption

* Sensitive data should use:

  * `HttpsURLConnection`
  * `SSLSocket`
  * Other secure non-HTTP communication mechanisms

* `SSLSocket` does **not** verify hostnames by default:

  * Use `getDefaultHostnameVerifier()`

* Ensure **No Cleartext Traffic**:

  * `android:usesCleartextTraffic` in Android Manifest
  * `cleartextTrafficPermitted`

* Avoid using low-level APIs (`Socket`) for HTTP connections.

* Verify encryption when using cross-platform frameworks.

---

## MASTG-TEST-0218: Insecure TLS Protocols

* Capture network traffic.
* Verify that insecure TLS versions are not supported or negotiated.

---

## MASTG-TEST-0236: Cleartext Traffic

* Capture network traffic.
* Verify that no cleartext traffic is transmitted.
