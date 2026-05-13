# Performance Testing with k6: Stressing the System

## Purpose
To ensure that the application and infrastructure can handle the expected user load and remain stable under extreme stress, identifying bottlenecks before they affect real users.

## Core Principles
1. **Scenario-Based**: Test realistic user journeys, not just a single endpoint.
2. **Thresholds (SLA)**: Define clear failure criteria (e.g., 95% of requests must be < 500ms).
3. **Environment Isolation**: Never run load tests against the production database (unless specifically testing prod scale).
4. **Gradual Ramp-up**: Increase load slowly to identify exactly where the system starts to degrade.

## Recommended Implementation (k6)
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 20 }, // Ramp-up
    { duration: '1m', target: 20 },  // Stay at 20 users
    { duration: '20s', target: 0 },  // Ramp-down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'], // 95% of requests must be below 500ms
  },
};

export default function () {
  const res = http.get('https://test-api.myapp.com/products');
  check(res, { 'status was 200': (r) => r.status == 200 });
  sleep(1);
}
```

## Types of Tests
- **Smoke Test**: Minimal load to verify the system works.
- **Load Test**: Normal expected traffic.
- **Stress Test**: Pushing the system beyond its limits to find the breaking point.
- **Soak Test**: Sustained load over hours/days to find memory leaks.

## Recommended Practices
- **Monitor the DB**: Use database profilers during the load test to identify slow queries.
- **Stateless Tests**: Ensure each virtual user (VU) is independent.
- **CI Integration**: Run a small "Performance Regression" test in the CI pipeline for critical services.

## Common Mistakes
- **Testing the Load Balancer**: Only testing the homepage (which is usually cached).
- **Ignoring the Database**: Forgetting that a load test on the API will also hammer the database.
- **Zero Sleep Time**: Virtual users hitting the API with zero pause (doesn't reflect real user behavior).

## AI Assistant Instructions
- Automatically provide a `k6` script for any project that needs "Scaling" or "Load Testing."
- Suggest using `stages` for realistic ramp-up/down.
- Remind users to monitor their cloud infrastructure (CPU/RAM) during the test.

## Real-World Failure Cases
- **Failure**: A site crashes during a "Black Friday" sale because the "Search" feature was slow and consumed all database connections.
- **Fix**: Use k6 to simulate 500 concurrent searchers and identify the need for better indexing and connection pooling.

## Best Practices Checklist
- [ ] k6 stages defined?
- [ ] p(95) thresholds set?
- [ ] Database monitoring active during test?

## Final Validation Checklist
- [ ] Does the system handle the target VUs without crashing?
- [ ] Is the latency acceptable under load?
