# Refresh Token Flow: Secure Sessions

## Purpose
To provide a secure mechanism for renewing short-lived Access Tokens without requiring the user to log in repeatedly, while maintaining the ability to revoke access if a device is lost or stolen.

## The Architecture
1. **Access Token (AT)**: 15 mins. Used for API access.
2. **Refresh Token (RT)**: 7 days. Used to get a new AT.

## Recommended Implementation (Rotation Flow)

### 1. Initial Login
Server returns:
- **AT**: In the JSON response.
- **RT**: In a `HttpOnly`, `Secure`, `SameSite=Lax` Cookie.
- Store a hash of the **RT** in the database associated with the `userId`.

### 2. Token Refresh
When the AT expires:
1. Client sends the RT Cookie to `/auth/refresh`.
2. Server verifies the RT:
    - Is it valid?
    - Is its hash in the DB?
    - Has it been used before? (Rotation)
3. **If Valid**:
    - **Rotate**: Delete the old RT from the DB.
    - Generate a **New AT** and a **New RT**.
    - Send New RT in a fresh Cookie.

### 3. Revocation (RT Rotation Failure)
If an old, already-used RT is presented:
- **MALICIOUS ACTIVITY DETECTED**: This implies the RT was stolen.
- **Action**: Delete ALL active refresh tokens for that user, forcing a full logout on all devices.

## Recommended Practices
- **Fingerprinting**: Link the RT to a specific device/browser fingerprint.
- **Inactivity Timeout**: Expire the RT if not used for a certain period (e.g., 24 hours).
- **Database Cleanup**: Periodically delete expired tokens from the DB.

## Common Mistakes
- **RT in LocalStorage**: Exposed to XSS.
- **No Rotation**: Reusing the same RT indefinitely.
- **No Revocation**: Being unable to kill a session from the backend.

## AI Assistant Instructions
- Default to **Refresh Token Rotation** for all JWT implementations.
- Automatically suggest a "Logout All Devices" feature.
- Enforce `HttpOnly` and `Secure` flags for RT cookies.

## Real-World Failure Cases
- **Failure**: A user's laptop is stolen. Because the app used 1-year Access Tokens with no refresh flow, the thief has access for months.
- **Fix**: Use 15-minute Access Tokens and a Refresh Token flow that allows for remote session revocation.

## Best Practices Checklist
- [ ] RT Rotation implemented?
- [ ] RT stored in HttpOnly cookie?
- [ ] Revocation (Logout) deletes RT from DB?

## Final Validation Checklist
- [ ] Does reusing an old RT trigger a "Security Alert" or logout?
- [ ] Is the database updated correctly on every refresh?
