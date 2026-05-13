# Network Error Checklist: Connectivity Recovery

## Purpose
A high-speed diagnostic tool for identifying and fixing failures related to communication between the client, server, and third-party services.

## Failure → Diagnosis → Fix Patterns

### 1. "Request Timeout (ETIMEDOUT)"
- **Diagnosis**: The server is taking too long to respond or the network is blocked.
- **Fix**: Check the server load and database query times. Increase the timeout limit if necessary. Verify the server is reachable (`ping`).

### 2. "DNS Resolution Failed (ENOTFOUND)"
- **Diagnosis**: The domain name couldn't be mapped to an IP address.
- **Fix**: Check for typos in the URL. Verify DNS settings. Use an IP address directly for testing.

### 3. "Connection Refused (ECONNREFUSED)"
- **Diagnosis**: The server is reachable, but nothing is listening on the target port.
- **Fix**: Verify the server process is running. Check if the port (e.g., 3000, 5432) matches the configuration.

### 4. "SSL/TLS Error (CERT_HAS_EXPIRED)"
- **Diagnosis**: The security certificate is invalid or expired.
- **Fix**: Renew the certificate. For local development, check if you need to trust a self-signed certificate.

### 5. "Socket Hang Up"
- **Diagnosis**: The server closed the connection unexpectedly.
- **Fix**: Check for server-side crashes or aggressive middleware (like a timeout middleware) that is killing the request.

## Step-by-Step Checklist
- [ ] URL is correct and includes the protocol (http/https)?
- [ ] Network tab in DevTools shows specific error code?
- [ ] Server process is active and listening on the correct port?
- [ ] Proxy/VPN is not blocking the request?
- [ ] Headers (Authorization/Content-Type) are correct?

## Recommended Tools
- **Ping / Traceroute**: For basic connectivity.
- **Telnet / NC**: For checking if a port is open.
- **Postman**: To test the endpoint outside of the application code.
- **Wireshark**: For deep packet inspection (Advanced).

## AI Assistant Instructions
- When a "Network Error" is reported, ask for the specific error code (e.g., 504, 408, ECONNREFUSED).
- Suggest "Retries with Exponential Backoff" for transient network failures.
- Verify that the `BASE_URL` environment variable is correctly set.

## Best Practices Checklist
- [ ] Error handling for timeouts implemented?
- [ ] Retry logic for transient errors?
- [ ] Sensitive data removed from network logs?

## Final Validation Checklist
- [ ] Is the API reachable from a different network (e.g., mobile hotspot)?
- [ ] Does the app handle "Offline Mode" gracefully?
