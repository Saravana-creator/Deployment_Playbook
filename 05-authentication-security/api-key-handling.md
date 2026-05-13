# API Key Handling: Secure Integrations

## Purpose
To provide a secure methodology for managing API keys used by third-party developers or internal services, ensuring that access can be granted, monitored, and revoked easily.

## Core Principles
1. **Never Store Plaintext Keys**: Store a hash of the API key in the database, just like passwords.
2. **Issue Once**: Show the full API key to the user only once at creation time.
3. **Prefixing**: Use identifiable prefixes for keys (e.g., `sk_live_...`, `sk_test_...`).
4. **Scope & Quotas**: Link keys to specific permissions and rate limits.

## Recommended Implementation

### 1. Key Generation
```typescript
const generateApiKey = () => {
  const rawKey = `pk_${crypto.randomBytes(24).toString('hex')}`;
  const hashedKey = crypto.createHash('sha256').update(rawKey).digest('hex');
  return { rawKey, hashedKey };
};
```

### 2. Validation Middleware
```typescript
const validateApiKey = async (req, res, next) => {
  const rawKey = req.headers['x-api-key'];
  if (!rawKey) throw new UnauthorizedError();

  const hashedKey = crypto.createHash('sha256').update(rawKey).digest('hex');
  const keyRecord = await db.apiKey.findFirst({ where: { hashedKey } });
  
  if (!keyRecord) throw new UnauthorizedError();
  req.service = keyRecord.service;
  next();
};
```

## Recommended Practices
- **Expiration**: Allow users to set an expiration date for their keys.
- **Last Used At**: Track the timestamp of the last successful request for each key.
- **Secret & Public Keys**: Use "Public Keys" for client-side and "Secret Keys" for server-to-server.

## Common Mistakes
- **Storing Keys in Plaintext**: If the database is leaked, all 3rd-party integrations are compromised.
- **No Rate Limiting per Key**: Allowing a single compromised key to take down the entire system.
- **Hardcoding Keys**: Putting the partner's API key directly in your source code.

## AI Assistant Instructions
- Default to **Hashing** API keys in database schema suggestions.
- Suggest "Key Rotation" workflows for security-sensitive applications.
- Enforce the use of headers (e.g., `X-API-Key`) over query parameters for key transmission.

## Real-World Failure Cases
- **Failure**: A developer stores partner API keys in a `config.json` file. The file is leaked, and the attacker uses the keys to steal data from the partner's system.
- **Fix**: Move keys to an encrypted database store or a Secrets Manager and access them via environment variables.

## Best Practices Checklist
- [ ] API keys hashed in the database?
- [ ] Keys prefixed for easy identification?
- [ ] Last-used tracking implemented?

## Final Validation Checklist
- [ ] Can keys be revoked instantly from the admin panel?
- [ ] Are keys transmitted only over HTTPS?
