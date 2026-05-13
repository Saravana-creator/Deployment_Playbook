# Domain & SSL Setup: Secure Production

## Purpose
To ensure that the application is accessible via a professional custom domain and that all communication is encrypted using modern SSL/TLS standards.

## Core Principles
1. **HTTPS Everywhere**: Redirect all HTTP traffic to HTTPS.
2. **Automated Renewal**: Use services that handle SSL renewal automatically (Let's Encrypt).
3. **HSTS (HTTP Strict Transport Security)**: Tell browsers to only interact with the domain over HTTPS.
4. **Canonical Domains**: Choose between `www` or `non-www` and redirect the other.

## Step-by-Step Workflow

### 1. DNS Configuration
- Create an **A Record** pointing to your server's IP.
- OR create a **CNAME Record** pointing to the provider's domain (e.g., `myapp.vercel.app`).
- Set a low TTL (e.g., 300) during initial setup for faster propagation.

### 2. SSL Issuance
- **PaaS (Vercel/Railway)**: SSL is issued and renewed automatically once the DNS is verified.
- **Self-managed (Nginx/Docker)**: Use **Certbot** (Let's Encrypt) to issue certificates.

### 3. Verification
- Use `https://www.ssllabs.com/ssltest/` to check your SSL grade (Aim for A+).

## Recommended Practices
- **Use Cloudflare**: For free SSL, DDoS protection, and fast DNS.
- **Wildcard Certificates**: If you have many subdomains (e.g., `*.myapp.com`).
- **CAA Records**: Add a DNS record to specify which CAs are allowed to issue certificates for your domain.

## Common Mistakes
- **Mixed Content**: Loading `http://` images/scripts on an `https://` page (browsers will block them).
- **Expired Certificates**: Forgetting to automate renewal on a manual VPS.
- **Incorrect DNS Type**: Using an A record when a CNAME is required by the hosting provider.

## AI Assistant Instructions
- Default to recommending **Cloudflare** for DNS management.
- Suggest "Forced HTTPS" in all application configurations.
- Explain the difference between `A`, `AAAA`, `CNAME`, and `TXT` records if asked.

## Real-World Failure Cases
- **Failure**: A developer sets up SSL but forgets to redirect HTTP to HTTPS. Users typing `myapp.com` enter the site insecurely, and their session cookies are exposed.
- **Fix**: Implement a global redirect at the Load Balancer or Web Server (Nginx) level.

## Best Practices Checklist
- [ ] Auto-renewal configured?
- [ ] HTTP to HTTPS redirect active?
- [ ] HSTS headers enabled?

## Final Validation Checklist
- [ ] Does the site show the "Padlock" icon in all browsers?
- [ ] Is the SSL certificate valid and current?
