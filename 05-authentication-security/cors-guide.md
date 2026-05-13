# CORS Guide: Secure Cross-Origin Sharing

## Purpose
To ensure that Cross-Origin Resource Sharing (CORS) is configured strictly to allow only trusted domains to interact with the API, preventing malicious sites from making unauthorized requests on behalf of users.

## Core Principles
1. **Never use `*` in Production**: Whitelist specific, trusted domains.
2. **Strict Methods**: Only allow the HTTP methods (GET, POST, etc.) that are actually used.
3. **Handle Credentials Carefully**: Only enable `credentials: true` if actually using cookies or auth headers.
4. **Pre-flight Caching**: Use `maxAge` for pre-flight requests to improve performance.

## Recommended Configuration (Express Example)
```javascript
const corsOptions = {
  origin: (origin, callback) => {
    const whitelist = process.env.ALLOWED_ORIGINS.split(',');
    if (whitelist.indexOf(origin) !== -1 || !origin) {
      callback(null, true);
    } else {
      callback(new Error('Not allowed by CORS'));
    }
  },
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  credentials: true,
  maxAge: 86400 // Cache pre-flight for 24 hours
};

app.use(cors(corsOptions));
```

## Recommended Practices
- **Environment Specific Origins**: Use different whitelists for `development`, `staging`, and `production`.
- **Include `Vary: Origin`**: Ensure caches (like Cloudflare) correctly vary their responses based on the requesting origin.
- **Dynamic Whitelisting**: For multi-tenant apps, pull allowed origins from a database or secure config service.

## Common Mistakes
- **Wildcards**: Using `Access-Control-Allow-Origin: *` when credentials are required (it won't work).
- **Insecure Regex**: Writing a regex for origin validation that can be bypassed (e.g., `*.myapp.com` matching `evil-myapp.com`).
- **Ignoring Options**: Not handling the `OPTIONS` pre-flight request correctly.

## AI Assistant Instructions
- Automatically suggest adding a `CORS_ORIGIN` variable to the `.env.example`.
- Warn against using the `cors()` middleware without any options.
- Explain the "Pre-flight" concept if a user encounters 403 errors during POST/PUT.

## Real-World Failure Cases
- **Failure**: An API is used by a mobile app and a web app. The developer sets `origin: *` to "make it work." A malicious site now executes requests against the API using the user's cookies.
- **Fix**: Set specific origins for the production web app and use API keys or tokens for the mobile app.

## Best Practices Checklist
- [ ] No `*` used for origins?
- [ ] Credentials correctly configured?
- [ ] Allowed methods restricted?

## Final Validation Checklist
- [ ] Does a request from a non-whitelisted domain fail with a CORS error?
- [ ] Are pre-flight requests (OPTIONS) responding with 204/200?
