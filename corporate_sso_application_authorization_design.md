# Corporate SSO + Application-Level Authorization Design

## 1. Overview

The application uses **Ping for authentication** and keeps **authorization/entitlements entirely within the application**.

The core principle is:

> **Ping is responsible for authentication. The application is responsible for authorization.**

This avoids creating and maintaining multiple AD groups for application-specific permissions.

---

## 2. High-Level Architecture

```text
                    Corporate Identity
                           |
                           v
                    +-------------+
                    |    Ping     |
                    |     IdP     |
                    +------+------+
                           |
                    Authenticate user
                           |
                           v
                 ID Token / Access Token
                  containing user identity
                           |
                           v
                 +-------------------+
                 | React / Next.js   |
                 +---------+---------+
                           |
                     Access Token
                           |
                           v
                 +-------------------+
                 |     FastAPI       |
                 +---------+---------+
                           |
                     Validate token
                           |
                    Extract user ID
                           |
                           v
              +-------------------------+
              | Application Entitlement |
              |       Service / DB      |
              +-----------+-------------+
                          |
                   user_id -> permissions
                          |
                          v
                Allow / Deny access
```

---

## 3. Responsibility Separation

| Responsibility | Owner |
|---|---|
| Is this a valid corporate user? | Ping |
| Did the user successfully authenticate? | Ping |
| Is the token valid? | FastAPI |
| Who is the user? | FastAPI, using token claims |
| What can this user access? | Application |
| Which features/endpoints are allowed? | Application |

Ping does **not** need to maintain application-specific permissions.

---

## 4. Authentication Flow

A typical OIDC flow is:

```text
User
 |
 v
React / Next.js
 |
 | Redirect to Ping
 v
Ping IdP
 |
 | User authentication
 v
OIDC authorization response
 |
 | ID token / access token
 v
React / Next.js
 |
 | Bearer access token
 v
FastAPI
 |
 | Validate JWT
 | - signature
 | - issuer
 | - audience
 | - expiration
 | - required claims
 |
 v
Extract user identity
```

For example, the token may contain a stable corporate identity such as:

```json
{
  "sub": "john.doe@company.com",
  "iss": "https://ping.company.com/...",
  "aud": "my-fastapi-api",
  "exp": 1789000000
}
```

The application uses the appropriate stable user identifier from the validated token, rather than trusting a user ID supplied by the frontend.

---

## 5. Application-Level Authorization

After FastAPI validates the token, it obtains the authenticated user's identity.

For example:

```text
john.doe@company.com
        |
        v
Application entitlement lookup
        |
        v
Permissions:
    CHAT
    CONTRACT_SEARCH
    REPORTS
```

Another user might have:

```text
jane.smith@company.com
        |
        v
Application entitlement lookup
        |
        v
Permissions:
    CHAT
    CONTRACT_SEARCH
    REPORTS
    ADMIN
```

The application makes the authorization decision.

---

## 6. Recommended Data Model

Avoid mapping users directly to URLs.

Instead, use **application permissions**.

### Users / Roles

```text
users
--------------------------------
user_id              role
john.doe              DATA_ANALYST
jane.smith             ADMIN
bob.jones              READ_ONLY
```

### Roles / Permissions

```text
role             permission
---------------- --------------------
DATA_ANALYST     CHAT
DATA_ANALYST     CONTRACT_SEARCH
DATA_ANALYST     REPORTS

ADMIN            CHAT
ADMIN            CONTRACT_SEARCH
ADMIN            REPORTS
ADMIN            ADMIN
```

### Alternative: Direct User Entitlements

For applications that do not need roles, direct user-to-permission mapping can also work:

```text
user_entitlements
--------------------------------
user_id              permission
john.doe              CHAT
john.doe              CONTRACT_SEARCH
john.doe              REPORTS

jane.smith             CHAT
jane.smith             CONTRACT_SEARCH
jane.smith             REPORTS
jane.smith             ADMIN
```

The role-based model is generally more maintainable as the application grows.

---

## 7. Permission-to-Endpoint Mapping

Keep endpoint URLs separate from the authorization model.

For example:

```text
/chat                  -> CHAT
/contracts/search      -> CONTRACT_SEARCH
/reports               -> REPORTS
/admin/*               -> ADMIN
```

This is preferable to storing URLs directly against users.

For example, avoid:

```text
john.doe -> /chat
john.doe -> /contracts/search
john.doe -> /reports
```

Instead:

```text
john.doe -> CHAT
john.doe -> CONTRACT_SEARCH
john.doe -> REPORTS
```

This allows the API structure to change without redesigning the entitlement model.

---

## 8. FastAPI Authorization

A centralized authorization dependency/service should enforce permissions.

Example:

```python
async def authorize(user_id: str, permission: str):
    allowed = await entitlement_service.has_permission(
        user_id=user_id,
        permission=permission,
    )

    if not allowed:
        raise HTTPException(
            status_code=403,
            detail="Forbidden",
        )
```

An endpoint can then require a specific permission:

```python
@app.get("/contracts/search")
async def search_contracts(
    user=Depends(get_current_user),
):
    await authorize(
        user.user_id,
        "CONTRACT_SEARCH",
    )

    # Process request
```

The important distinction is:

- **401 Unauthorized**: authentication is missing or invalid.
- **403 Forbidden**: authentication succeeded, but the user does not have the required entitlement.

---

## 9. Never Trust Frontend Authorization

The React frontend may hide or show UI elements based on permissions for a better user experience.

However, the frontend must **not** be the security boundary.

Do not rely on:

```javascript
if (user.role === "admin") {
    // Allow admin operation
}
```

The backend must independently enforce authorization.

A malicious user could bypass frontend checks and call the FastAPI endpoint directly.

Therefore:

```text
Frontend authorization
    = UX convenience

Backend authorization
    = Security enforcement
```

---

## 10. Entitlement Lookup and Caching

The simplest implementation is:

```text
Every API request
       |
       v
Validate Ping token
       |
       v
Extract user_id
       |
       v
Entitlement DB lookup
       |
       v
Permission check
       |
       v
Process request
```

For high request volumes, entitlements can be cached:

```text
                  FastAPI
                     |
                     v
              Validate token
                     |
                     v
                  user_id
                     |
                     v
             Entitlement Cache
                     |
              +------+------+
              |             |
            HIT           MISS
              |             |
              |             v
              |       Entitlement DB
              |             |
              +------+------+
                     |
                     v
              Permission check
```

Possible cache options include Redis or an application-level cache.

### Cache considerations

Caching introduces an important tradeoff:

```text
Long TTL
  -> Better performance
  -> Permission changes take longer to propagate

Short TTL
  -> Faster permission changes
  -> More entitlement lookups
```

If immediate revocation is important, provide explicit cache invalidation or use a short TTL.

---

## 11. Complete Request Flow

```text
1. User opens React application
             |
             v
2. React redirects user to Ping
             |
             v
3. Ping authenticates the user
             |
             v
4. Ping returns OIDC tokens
             |
             v
5. React calls FastAPI with access token
             |
             v
6. FastAPI validates the JWT
             |
             v
7. FastAPI extracts user identity
             |
             v
8. Application entitlement service determines
   the user's permissions
             |
             v
9. Endpoint checks required permission
             |
       +-----+-----+
       |           |
     Allowed      Denied
       |           |
       v           v
    200 OK        403
```

---

## 12. Why This Approach

### Advantages

#### 1. Fewer AD groups

You do not need an AD group for every application permission.

Instead of:

```text
AD_GROUP_CHAT
AD_GROUP_CONTRACT_SEARCH
AD_GROUP_REPORTS
AD_GROUP_ADMIN
...
```

you can maintain application entitlements.

#### 2. Application-specific authorization

The application owns its own business permissions.

For example:

```text
CHAT
CONTRACT_SEARCH
CONTRACT_EXPORT
REPORT_VIEW
REPORT_EXPORT
ADMIN
```

These permissions are meaningful to the application and do not need to be represented in the enterprise directory.

#### 3. Easier application changes

A new application feature can introduce a new permission without requiring a new corporate AD group.

#### 4. Better separation of concerns

```text
Ping
 |
 +-- Authentication / Identity

Application
 |
 +-- Authorization / Entitlements
```

#### 5. More flexible authorization

You can eventually support:

```text
User
  -> Role
      -> Permissions
          -> Resources / Features
```

and implement more sophisticated authorization rules later if required.

---

## 13. Important Security Considerations

### Use a stable identity

Use a stable, validated identifier from the Ping token.

Do not accept the user ID as a trusted value from:

```text
Request body
Query parameter
Custom frontend header
```

For example, this is unsafe:

```http
GET /contracts/search?user_id=john.doe
```

if the backend uses that parameter to determine authorization.

Instead:

```text
Access Token
    |
    v
Validated token
    |
    v
Authenticated user identity
    |
    v
Authorization lookup
```

### Validate the token properly

FastAPI should validate at least:

- Signature
- Issuer (`iss`)
- Audience (`aud`)
- Expiration (`exp`)
- Required claims
- Token type / scopes as applicable to your OIDC configuration

Do not simply decode the JWT and trust its contents.

---

## 14. Recommended Architecture for This Application

For a React/Next.js + FastAPI application using corporate Ping SSO:

```text
                 Corporate AD / Identity
                          |
                          v
                     Ping IdP
                          |
                     OIDC / OAuth
                          |
                          v
                 React / Next.js
                          |
                    Access Token
                          |
                          v
                      FastAPI
                          |
                 +--------+--------+
                 |                 |
          Token Validation   User Identity
                 |                 |
                 +--------+--------+
                          |
                          v
                Authorization Layer
                          |
                 +--------+--------+
                 |                 |
          Entitlement Cache   Entitlement DB
                 |                 |
                 +--------+--------+
                          |
                          v
                    Permission
                       Check
                          |
                 +--------+--------+
                 |                 |
              Allowed            Denied
                 |                 |
                 v                 v
              Endpoint            403
```

### Final design principle

> **Use Ping/SSO to establish identity. Use the application to determine what that identity is allowed to do.**

This gives you corporate SSO without coupling application authorization to the corporate AD-group structure.
