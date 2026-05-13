# Email & Notification Guide: Reliable Delivery

## Purpose
To ensure that all transactional and marketing communications are delivered reliably, formatted professionally, and don't slow down the main application thread.

## Core Principles
1. **Background Processing**: Never send an email in the main request/response cycle. Use a queue (BullMQ, Celery).
2. **Provider Abstraction**: Don't hardcode provider-specific logic. Use a generic `MailService`.
3. **HTML Templating**: Use a robust templating engine (Handlebars, EJS) or a React-based email builder (React Email).
4. **Resiliency**: Handle provider failures with retries and DLQs (Dead Letter Queues).

## Recommended Workflow

### 1. The Mail Service
```typescript
export const MailService = {
  sendWelcomeEmail: async (user: User) => {
    const html = await renderTemplate('welcome', { name: user.name });
    await emailQueue.add('send-email', {
      to: user.email,
      subject: 'Welcome to Our Platform',
      html,
    });
  },
};
```

### 2. The Worker (Consumer)
The worker picks up the job and interacts with the provider (SendGrid, Postmark, Mailgun).

## Recommended Practices
- **Use "Transactional" Providers**: Prefer Postmark or SendGrid over raw SMTP for better deliverability.
- **DKIM/SPF/DMARC**: Ensure these DNS records are set to prevent emails from going to spam.
- **Log Deliverability**: Track "Sent," "Opened," and "Failed" events.

## Common Mistakes
- **Sync Sending**: `await transporter.sendMail(...)` inside a controller. If the SMTP server is slow, the user waits.
- **Hardcoded HTML**: Putting giant strings of HTML inside the service code.
- **No Unsubscribe**: Forgetting to include an unsubscribe link for marketing emails (legal requirement).

## AI Assistant Instructions
- Default to suggesting `BullMQ` for managing email queues.
- Recommend `Handlebars` or `React Email` for templating.
- Ensure all email-related secrets are kept in `.env`.

## Real-World Failure Cases
- **Failure**: A bug in the email template causes the worker to crash repeatedly, filling up the queue and eventually taking down the Redis server.
- **Fix**: Use a try-catch block in the worker and implement an exponential backoff retry strategy.

## Best Practices Checklist
- [ ] Emails sent via background queue?
- [ ] Templates used for HTML?
- [ ] Provider secrets in `.env`?

## Final Validation Checklist
- [ ] Does the app stay fast even when sending 1000 emails?
- [ ] Are email styles responsive?
