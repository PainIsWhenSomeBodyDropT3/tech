OAuth 2.0 — this is a framework protocol for authorization, allowing an application (client) to obtain limited access to user resources (resource owner) on a server, without passing login and password directly to the application. Below is the general principle of OAuth 2.0 operation with detailed description of key roles and main steps of the access token obtaining process.

---

## **Main entities (roles) in OAuth 2.0**

1. **Resource Owner**  
    This is the resource owner (usually end user) who gives permission (consent) to access their resources.

2. **Client**  
    This is an application (or service) that requests access to protected resource on behalf of the user. Most often this is a web application, mobile application or some service.

3. **Authorization Server**  
    Authorization server that is responsible for verifying user authenticity (authentication) and issuing tokens (authorization code, access token, refresh token etc.).

4. **Resource Server**  
    Resource server (API) that stores protected data. When receiving a request for resource access, it checks token validity. Sometimes it is the same server as the Authorization Server (small systems), but usually they are separate (e.g. Google Accounts issues tokens, the Google Calendar API accepts them).

---

## **Main types (flows) in OAuth 2.0**

1. **Authorization Code Grant** (+ **PKCE**) — the main flow for any app with a user: server-side, SPA, mobile  
2. **Implicit Grant** — **deprecated**: was used in SPAs, the token came right in the URL and could leak. Removed in OAuth 2.1 and forbidden by the Security BCP (RFC 9700); use Authorization Code + PKCE instead  
3. **Resource Owner Password Credentials Grant** — **deprecated**: the client itself receives the user's login/password, which contradicts the idea of OAuth. Removed in OAuth 2.1  
4. **Client Credentials Grant** (for service-to-service interaction without user participation)  
5. **Device Authorization Grant** (Smart TV, CLI — devices without a convenient browser) and **Refresh Token Grant** (renewing the access token)

> Client types: **confidential** (backend, can keep a `client_secret`) and **public** (SPA, mobile/desktop app — nowhere to keep a secret, since the code is in the user's hands). PKCE is mandatory for public clients; OAuth 2.1 recommends PKCE for all.

Below we will examine **Authorization Code Grant** with PKCE — the classic scenario, most often used in web applications, when the user is redirected to a login (or consent) page on a third-party authorization server.

---

## **Steps to obtain Access Token using Authorization Code Grant**

### **1. Preparation (client registration)**

1. **Application (Client) registration with OAuth provider**

   * Developer (client developer) goes to provider portal (for example, Google, Facebook, GitHub etc.) and registers their application.  
   * During registration process Redirect URI is specified (link to which authorization provider will send user after successful authorization).  
   * As a result you receive a **Client ID** and (for a confidential client, i.e. an app with a backend) a **Client Secret**. A public client (SPA/mobile) gets no secret — PKCE is used instead.  
2. **Setting permissions (Scopes)**

   * During application registration can be specified set of permissions (scopes), for example, right to read user profile, email etc.

### **2. Authorization request (Authorization Request)**

1. **User wants to give application access to their data.**

   * Suppose in your web application there is button "Login through [Google/Yandex/...]".  
   * When clicking this button client redirects user to **Authorization Endpoint** (authorization server URL).  
2. **Request parameters**  
    In browser GET-request to Authorization Endpoint is formed, which contains:

   * `response_type=code` (indicates that we want to receive Authorization Code),  
   * `client_id` (your application identifier),  
   * `redirect_uri` (where user will return after authorization),  
   * `scope` (list of permissions that client requests),  
   * `state` (formally optional, but highly recommended parameter to protect from CSRF attacks and ensure session integrity),  
   * `code_challenge` and `code_challenge_method=S256` (PKCE): the client generates a random string `code_verifier`, keeps it, and puts `code_challenge = BASE64URL(SHA256(code_verifier))` into the request.  
3. Request example (simplified):

```
GET https://authorization-server.com/auth?
    response_type=code&
    client_id=YOUR_CLIENT_ID&
    redirect_uri=https://your-app.com/callback&
    scope=profile email&
    state=xyz123&
    code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM&
    code_challenge_method=S256
```

### **3. User authorization (Authentication & Consent)**

1. **Authentication**

   * Authorization Server (Authorization Server) checks that user actually exists and requests login/password from them (if not yet logged in).  
2. **Consent**

   * After successful authentication authorization server can display page where user sees exactly what rights client requests (what data it wants to read/use).  
   * User confirms (or rejects) access.

### **4. Redirecting user back (Redirect with Authorization Code)**

1. **Issuing Authorization Code**

   * If user gave consent, authorization server forms **Authorization Code** — this is short-lived code that can be used only once.  
   * Authorization server makes **HTTP-redirect** of user to `redirect_uri`, passing in parameters `code` (Authorization Code itself) and `state` (if it was specified).  
2. Example:

```
GET https://your-app.com/callback?code=4f3dab...&state=xyz123
```

3.   
   **Checking state**

   * On application side it's important to verify `state` parameter with what you sent to make sure this is not fake response and that user was not redirected from another place.

### **5. Exchanging Authorization Code for Access Token**

1. **Exchanging code for token**

   * Now your application (server part) makes POST-request directly **to authorization server** (to Token Endpoint), passing:  
     * `grant_type=authorization_code`,  
     * `code` (that same received Authorization Code),  
     * `redirect_uri` (must match what you specified in authorization request),  
     * `client_id` and `client_secret` (application identification, most often in Authorization header or in request body; `client_secret` — only for a confidential client),  
     * `code_verifier` (PKCE) — the original string; the server computes its SHA256 and compares with the `code_challenge` from step 2. Someone who intercepted only the `code` cannot get a token without the `code_verifier`.  
2. Request example:

```
POST https://authorization-server.com/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&
code=4f3dab...&
redirect_uri=https://your-app.com/callback&
client_id=YOUR_CLIENT_ID&
client_secret=YOUR_CLIENT_SECRET&
code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

3.   
   **Receiving Access Token**

   * In case of success authorization server will return JSON-response containing at minimum:  
     * `access_token` — main access token,  
     * `token_type` — usually `Bearer`,  
     * `expires_in` — token lifetime in seconds,  
     * (optionally) `refresh_token` — token for renewal, to receive new access token without repeated user authorization,  
     * (optionally) `scope` — confirmation of permissions set (scopes).  
4. Response example:

```
{
  "access_token": "ya29.a0AfH6SMA...",
  "expires_in": 3600,
  "refresh_token": "1//06ro_...",
  "scope": "email profile",
  "token_type": "Bearer"
}
```

### **6. Using Access Token for resource access**

1. **Accessing Resource Server**

   * Now client (your application) can access Resource Server (to API where user's protected data is stored).  
   * In Authorization header need to send `Bearer <access_token>`.  
2. Request example:

```
GET https://api.resource-server.com/userinfo
Authorization: Bearer ya29.a0AfH6SMA...
```

3.   
   **Token validation**

   * Resource Server checks that token is valid (usually this happens either by checking token signature if this is JWT, or by contacting authorization server).  
   * If everything is correct, server returns protected data.

### **7. Token renewal (Refresh Token)**

1. **When access token lifetime expires**

   * Instead of again "driving" user through login procedure, if authorization server issued you `refresh_token`, you can use it for obtaining new access token.  
2. **Renewal request**

   * For this POST-request is made to Token Endpoint:  
     * `grant_type=refresh_token`,  
     * `refresh_token=<refresh_token>`,  
     * `client_id` and `client_secret` (depends on authorization server policy).  
3. Example:

```
POST https://authorization-server.com/token
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&
refresh_token=1//06ro_...&
client_id=YOUR_CLIENT_ID&
client_secret=YOUR_CLIENT_SECRET
```

4.   
   **New access token**

   * In response you receive new `access_token` which you can again use for resource access, and also possibly new `refresh_token`.

---

## **Key security points**

1. **Storing `client_secret`**

   * `client_secret` needs to be stored securely, preventing its leakage (this is especially important in server applications).  
2. **Using HTTPS**

   * All OAuth 2.0 requests must go via HTTPS, otherwise there is risk of code or token interception.  
3. **Checking `state`**

   * `state` parameter protects from request forgery attacks (CSRF). Need to generate it randomly and check on return.  
4. **Access token validity period**

   * It's usually relatively short (for example, 1 hour), so if token is compromised, risk is limited.  
5. **Refresh token**

   * The most "valuable" token, because it allows getting a new access token without user participation. Store it only on the protected side (server application) or securely in the client: in a mobile app — in the OS secure storage (Keychain/Keystore); for an SPA prefer the BFF pattern (Backend-for-Frontend: the backend holds tokens, the browser gets only an httpOnly cookie), not localStorage.  
   * For public clients — **refresh token rotation**: each refresh issues a new refresh token and invalidates the old one; reuse of an old one = sign of theft → the server revokes the whole chain.  
6. **PKCE**

   * Mandatory for public clients and recommended for all (OAuth 2.1). Protects against `code` interception (e.g. by a malicious app that registered the same custom URL scheme).  
7. **Exact `redirect_uri` match**

   * The authorization server must compare `redirect_uri` with the registered one character by character (no wildcards), otherwise an attacker can steal the `code` to their domain.  
8. **Do not use Implicit and Password grants**

   * Both are deprecated (OAuth 2.1, RFC 9700). The access token is never passed in the URL (query/fragment) — it ends up in browser history, logs and Referer.  
9. **Authentication ≠ authorization**

   * An access token does not say *who* the user is. "Sign in with Google" uses **OpenID Connect**: `scope=openid` → an `id_token` additionally arrives (a JWT with `iss`, `aud`, `sub`, `exp`, `nonce`), which the client verifies.

---

## **Final scheme (Authorization Code Flow)**

1. Client (application) generates `state` and `code_verifier`, redirects the user to the authorization page (Authorization Server) with `code_challenge`.  
2. User logs in to authorization server and gives consent to grant access.  
3. Authorization server redirects user back to `redirect_uri`, while `code` appears in address bar (plus `state`, which the client checks).  
4. Application (server part) sends POST-request to Token Endpoint with `code`, `code_verifier`, `client_id` (+ `client_secret` for a confidential client).  
5. Authorization server returns `access_token` (and if necessary `refresh_token`).  
6. Application uses `access_token` in Authorization header for protected resource request.  
7. When `access_token` expires application can renew it using `refresh_token`.

Thus, OAuth 2.0 provides secure way to grant applications access to user data without disclosing credentials (login/password).
