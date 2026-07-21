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
    Resource server that stores protected data. When receiving request for resource access, it checks token validity. Often this can be the same server as Authorization Server, but in theory they can be separated.

---

## **Main types (flows) in OAuth 2.0**

1. **Authorization Code Grant** (most common and secure for server applications)  
2. **Implicit Grant** (was used in client SPA applications; now often replaced by using PKCE or other modern techniques)  
3. **Resource Owner Password Credentials Grant** (not recommended, because requires sharing login/password)  
4. **Client Credentials Grant** (for service-to-service interaction without user participation)

Below we will examine **Authorization Code Grant** — this is the classic scenario, most often used in web applications, when user is redirected to login page (or access confirmation) on third-party authorization server.

---

## **Steps to obtain Access Token using Authorization Code Grant**

### **1. Preparation (client registration)**

1. **Application (Client) registration with OAuth provider**

   * Developer (client developer) goes to provider portal (for example, Google, Facebook, GitHub etc.) and registers their application.  
   * During registration process Redirect URI is specified (link to which authorization provider will send user after successful authorization).  
   * As result you receive **Client ID** and **Client Secret**.  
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
   * `state` (optional, but highly recommended parameter to protect from CSRF attacks and ensure session integrity).  
3. Request example (simplified):

```
GET https://authorization-server.com/auth?
    response_type=code&
    client_id=YOUR_CLIENT_ID&
    redirect_uri=https://your-app.com/callback&
    scope=profile email&
    state=xyz123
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
     * `client_id` and `client_secret` (application identification, most often in Authorization header or in request body).  
2. Request example:

```
POST https://authorization-server.com/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&
code=4f3dab...&
redirect_uri=https://your-app.com/callback&
client_id=YOUR_CLIENT_ID&
client_secret=YOUR_CLIENT_SECRET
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

   * The most "valuable" token, because allows getting new access token without user participation. Store it only on protected side (server application) or securely in client (provided using special protection methods, for example, in mobile application or SPA).

---

## **Final scheme (Authorization Code Flow)**

1. Client (application) redirects user to authorization page (Authorization Server).  
2. User logs in to authorization server and gives consent to grant access.  
3. Authorization server redirects user back to `redirect_uri`, while `code` appears in address bar.  
4. Application (server part) sends POST-request to Token Endpoint with `code`, `client_id`, `client_secret`.  
5. Authorization server returns `access_token` (and if necessary `refresh_token`).  
6. Application uses `access_token` in Authorization header for protected resource request.  
7. When `access_token` expires application can renew it using `refresh_token`.

Thus, OAuth 2.0 provides secure way to grant applications access to user data without disclosing credentials (login/password).
