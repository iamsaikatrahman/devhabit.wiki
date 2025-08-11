## 📂 Topics Covered
- 🔏 **Authentication in REST APIs**
- 🧭 **Token-based auth, JWT, refresh tokens**
- 🧩 **Resource ownership, authorization**
- 🧑‍🤝‍🧑 **Role-based authorization, RBAC, ABAC**
- 🔗 **Integrating with external APIs(GitHub)**
- 🔐 **Protecting sensitive data with encryption**

<html>
<body>
<h2>🔐 Authentication in REST APIs</h2>
<p>Authentication is the process of verifying <strong>who the user or client is</strong> before allowing access to REST APIs. It’s a fundamental part of securing APIs and ensuring that only authorized users or apps can access certain data or perform specific operations.</p>
<hr>
<h3>🌐 REST Constraints and Authentication</h3>
<p>REST APIs are designed based on certain constraints (RESTful principles), including:</p>
<ul>
<li>
<p><strong>Statelessness</strong>: The server does <strong>not store session state</strong>. Every request must contain all information needed (including credentials).</p>
</li>
<li>
<p><strong>Client-Server</strong>: Authentication is handled by the <strong>client</strong>, and the server validates each request independently.</p>
</li>
<li>
<p><strong>Cacheable</strong>: Responses can be cached where appropriate, but not authentication tokens.</p>
</li>
</ul>
<p><strong>How authentication fits into this:</strong></p>
<ul>
<li>
<p>Because REST is <strong>stateless</strong>, we don't use traditional session-based authentication.</p>
</li>
<li>
<p>Instead, tokens (like <strong>JWT</strong>) are used to send credentials <strong>with every request</strong> in the <code inline="">Authorization</code> header.</p>
</li>
</ul>
<hr>
<h3>🛡️ Securing APIs with JWT (JSON Web Token)</h3>
<p>JWT is a <strong>compact, URL-safe token</strong> that encodes a user’s authentication information.</p>
<p><strong>How it works:</strong></p>
<ol>
<li>
<p><strong>User logs in</strong> and the server issues a JWT.</p>
</li>
<li>
<p>JWT is sent in the <code inline="">Authorization: Bearer &lt;token&gt;</code> header in each API call.</p>
</li>
<li>
<p>Server <strong>verifies the token’s signature</strong>, and if valid, processes the request.</p>
</li>
</ol>
<p><strong>JWT structure:</strong></p>
<ul>
<li>
<p><code inline="">Header</code>: Token type (JWT) + signing algorithm (e.g., HS256).</p>
</li>
<li>
<p><code inline="">Payload</code>: Claims (user ID, roles, expiry, etc.).</p>
</li>
<li>
<p><code inline="">Signature</code>: For verifying token integrity.</p>
</li>
</ul>
<p>✅ <strong>Benefits</strong>:</p>
<ul>
<li>
<p>Stateless, scalable</p>
</li>
<li>
<p>Easy to decode client-side (read-only)</p>
</li>
<li>
<p>Works well with SPAs and mobile apps</p>
</li>
</ul>
<p>⚠️ <strong>Risks</strong>:</p>
<ul>
<li>
<p>If not stored securely (e.g., in localStorage), it’s vulnerable to XSS.</p>
</li>
<li>
<p>Long-lived tokens can be a risk if compromised (solution: use short-lived tokens + refresh tokens).</p>
</li>
</ul>
<hr>
<h3>🔑 OAuth 2.0 and OpenID Connect (OIDC)</h3>
<h4>✅ OAuth 2.0</h4>
<p>OAuth 2.0 is an <strong>authorization</strong> framework (not authentication) that lets third-party apps access a user’s resources <strong>without exposing user credentials</strong>.</p>
<p><strong>Roles in OAuth 2.0:</strong></p>
<ul>
<li>
<p><strong>Resource Owner</strong>: The user.</p>
</li>
<li>
<p><strong>Client</strong>: The app requesting access.</p>
</li>
<li>
<p><strong>Authorization Server</strong>: Issues tokens.</p>
</li>
<li>
<p><strong>Resource Server</strong>: API that accepts tokens and returns data.</p>
</li>
</ul>
<p><strong>Token types:</strong></p>
<ul>
<li>
<p><strong>Access Token</strong>: Used to access protected APIs.</p>
</li>
<li>
<p><strong>Refresh Token</strong>: Used to obtain new access tokens.</p>
</li>
</ul>
<h4>🧠 OpenID Connect (OIDC)</h4>
<p>OIDC is a <strong>layer on top of OAuth 2.0</strong> that adds <strong>authentication</strong> using the same token exchange system.</p>
<ul>
<li>
<p>Provides an <strong>ID Token</strong> (JWT) to identify the user.</p>
</li>
<li>
<p>Ideal for logging in users and getting their profile info (<code inline="">email</code>, <code inline="">name</code>, etc.)</p>
</li>
</ul>
<p><strong>Use case</strong>: Social login (Login with Google, GitHub, etc.)</p>
<hr>
<h3>🔁 Authorization Code Flow</h3>
<p>This is the <strong>most secure OAuth flow</strong>, typically used by <strong>server-side (confidential) clients</strong> like web apps.</p>
<p><strong>Steps:</strong></p>
<ol>
<li>
<p>App redirects user to <strong>Authorization Server</strong> (login page).</p>
</li>
<li>
<p>User logs in and <strong>authorizes</strong> the app.</p>
</li>
<li>
<p>Auth server sends back an <strong>authorization code</strong> (short-lived) to app.</p>
</li>
<li>
<p>App exchanges this code for an <strong>access token</strong> (and possibly a refresh token).</p>
</li>
<li>
<p>App uses the access token to call APIs.</p>
</li>
</ol>
<p>✅ <strong>Why secure</strong>:</p>
<ul>
<li>
<p>Client secret is used in the token exchange step.</p>
</li>
<li>
<p>Tokens are never exposed directly to the browser.</p>
</li>
</ul>
<hr>
<h3>🔐 Authorization Code Flow with PKCE (Proof Key for Code Exchange)</h3>
<p>Used in <strong>public clients</strong> (mobile apps, SPAs) where you <strong>can’t store secrets securely</strong>.</p>
<p><strong>PKCE adds an extra verification step</strong> to prevent interception of the authorization code.</p>
<p><strong>Steps:</strong></p>
<ol>
<li>
<p>App generates a <strong>code verifier</strong> and hashes it into a <strong>code challenge</strong>.</p>
</li>
<li>
<p>App starts the OAuth flow and sends the code challenge to the auth server.</p>
</li>
<li>
<p>After user logs in, the server sends back an <strong>authorization code</strong>.</p>
</li>
<li>
<p>App sends the code + original <strong>code verifier</strong> to get the access token.</p>
</li>
<li>
<p>Server compares the verifier with the original challenge. If valid, it sends back the token.</p>
</li>
</ol>
<p>✅ <strong>Why secure</strong>:</p>
<ul>
<li>
<p>Prevents man-in-the-middle attacks.</p>
</li>
<li>
<p>Doesn’t require client secrets.</p>
</li>
</ul>
<hr>
<h2>Summary Table</h2>

Topic | Description
-- | --
REST Constraints | Stateless, client-server architecture. No sessions used for auth.
JWT | Token-based auth sent with each request. Stateless and scalable.
OAuth 2.0 | Framework for delegated access (authorization).
OIDC | Adds authentication to OAuth (with ID token).
Auth Code Flow | Secure, for backend apps. Requires client secret.
Auth Code + PKCE | Secure for mobile/web apps. Doesn’t need secret. Adds code verifier step.

<hr>
Here’s a clean and well-formatted **GitHub Wiki**-ready version of your content, keeping the visual diagrams and making it Markdown-friendly while still looking nice:

---

# 🧑‍🤝‍🧑 Role-based Authorization — RBAC & ABAC

## ✅ **RBAC** (Role-Based Access Control)

Maps permissions to **roles**, then assigns roles to **users**.

**Pros**:

* Simple to manage
* Scales well
* Easy to audit

**Cons**:

* Limited flexibility
* Role explosion in complex systems
* Can't handle context-based decisions

```
--------------------------------
                |-> Permission 1
 User -> Role ->|-> Permission 2
                |-> Permission 3
--------------------------------
```

---

## **ABAC** (Attribute-Based Access Control)

Uses **attributes** of users, resources, actions, and environment to make **access decisions**.

**Pros**:

* Highly flexible
* Handles complex scenarios
* Reduces policy complexity

**Cons**:

* More complex to implement
* Harder to audit
* Potential performance overhead

```
----------------------------------------------------------
                              |-> User Attributes
                              |-> Resource Attributes
User -> Decision Engine ->    |-> Environment Attributes
                              |-> Action Attributes
                              |-> Access Control Decision
----------------------------------------------------------
```

---

## **RBAC vs ABAC**

* **RBAC**: *"All managers can view financial reports"*
* **ABAC**: *"Users can view financial reports if they're in the finance department, during business hours, and from company IP addresses"*

---


</body>
</html>

