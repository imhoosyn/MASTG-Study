# General Authentication Testing Guidelines

Authentication bypass vulnerabilities occur when authentication state is not consistently enforced on the server side, or when the client can manipulate authentication-related data.

## Authentication / Authorization Testing Steps

* Identify additional authentication factors (e.g., MFA, device verification).
* Discover all sensitive endpoints and functionalities.
* Verify that additional authentication factors are strictly enforced by the server across all endpoints.
* Common vulnerability: Client-side authentication state or parameters (e.g., GET parameters, cookies such as `isAdmin=true`) can be manipulated, and the server trusts these values, leading to authentication bypass.
* Key principle: Always perform authentication and authorization checks on the server side. The server must verify that the user is authenticated and authorized for every request.

## Stateless Authentication Considerations

* Authentication state is stored on the client side; cryptographic signatures are required to prevent tampering.
* Watch for weak implementations, such as:

  * JWT tokens using `alg: "none"`
  * Disabled signature verification

### Quick Assessment Checklist

* Does the server validate authentication and authorization on every endpoint?
* Can client-controlled parameters (cookies, tokens, GET/POST parameters) alter authentication or authorization state?
* Are tokens and signatures consistently and correctly verified?

---

# Stateful vs. Stateless Authentication

## Stateful Authentication

* The server generates a Session ID after successful authentication.
* The Session ID is sent with subsequent requests, allowing the server to retrieve user data from server-side storage.
* User state is maintained exclusively on the server.

## Stateless Authentication

* User information is stored within a client-side token (e.g., JWT).
* The server does not maintain session state; it only validates the token signature and claims.
* Typically, an Authorization Server issues and signs tokens.

### Benefits of Stateless Tokens

* Improved scalability and performance (no server-side session storage required).
* Greater flexibility by separating authentication services from application logic.

Both approaches have their own security considerations and attack surfaces.

---

# Stateful Authentication (Session-Based)

Authentication state is maintained on the server, while the client stores only a session identifier.

## Basic Flow

1. The client submits credentials.
2. The server validates the credentials and creates a new session with a random Session ID.
3. The Session ID is returned to the client.
4. The client includes the Session ID in subsequent requests.
5. The server validates the Session ID and associated authorization.
6. Upon logout or timeout, the session is invalidated and the Session ID becomes unusable.

## Risks

Poor session management may lead to:

* Account impersonation
* Confidentiality breaches
* Unauthorized actions
* Session hijacking

## Best Practices

* Test all sensitive endpoints to ensure session validation and authorization enforcement.
* Session IDs should be unpredictable, sufficiently long, and have adequate entropy.
* Transmit Session IDs only over HTTPS.
* Avoid storing Session IDs in insecure persistent client-side storage.
* Validate sessions before granting access to sensitive resources.
* Invalidate sessions after logout or timeout.
* Use established frameworks instead of implementing session management from scratch (e.g., Spring, Struts, Laravel, Rails, ASP.NET).

---

# Stateless Authentication (Token-Based)

Authentication state is maintained within a signed token (commonly JWT) stored by the client.

**Core concept:** The client sends a signed token with each request, and the server validates its signature and claims without maintaining server-side session state.

## JWT Structure

`base64Url(header).base64Url(payload).base64Url(signature)`

## Essential Security Considerations

* Verify token signatures (HMAC, RSA, ECDSA) for every request.
* Never expose private keys or HMAC secrets to clients.
* Avoid storing sensitive information in token payloads; encrypt payload data if necessary.
* Use `jti` (JWT ID) claims to mitigate replay attacks.
* Use `aud` (Audience) claims to prevent cross-service token reuse.
* Store tokens securely on devices:

  * iOS: Keychain
  * Android: Keystore
* Enforce accepted signing algorithms explicitly.
* Prevent attacks involving `alg: "none"` or missing signatures.
* Require `exp` (Expiration Time) claims and reject expired tokens.
* Use short-lived access tokens combined with long-lived refresh tokens.

## Testing Checklist

* Is signature verification consistently enforced?
* Are cryptographic keys and secrets securely stored on the server?
* Does the payload contain sensitive information? If so, is it encrypted?
* Are `exp`, `jti`, and `aud` claims properly configured and validated?
* Is token storage on client devices secure?
* Is the implementation protected against `alg: "none"` and signature bypass attacks?

## Useful Testing Tools

* JSON Web Token Attacker
* Burp Suite JWT plugins
* OWASP JWT Cheat Sheet
