# API Integration: Secure & Robust Communication

## Purpose
To establish a standardized, secure, and error-resilient layer for communicating with backend services, ensuring consistency in how data is fetched, sent, and handled.

## Core Principles
1. **Abstraction**: Components should never call `fetch` or `axios` directly. Use a Service layer.
2. **Type Safety**: Define Request and Response interfaces for every endpoint.
3. **Interception**: Use interceptors for global logic (Auth tokens, error logging).
4. **Retry & Recovery**: Implement intelligent retries for transient network failures.

## Recommended Structure: The Service Layer

### 1. Axios Instance (Interceptor)
```typescript
const api = axios.create({ baseURL: process.env.API_URL });

api.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});
```

### 2. Feature-Specific Services
```typescript
export const UserService = {
  getProfile: async (): Promise<User> => {
    const { data } = await api.get('/user/profile');
    return data;
  },
  updateProfile: (data: UpdateUserDto) => api.patch('/user/profile', data),
};
```

### 3. Integration with React Query
```typescript
const { data, isLoading } = useQuery(['user-profile'], UserService.getProfile);
```

## Recommended Practices
- **Error Normalization**: Map different backend error formats to a single frontend Error type.
- **Environment URLs**: Never hardcode URLs. Use `.env`.
- **Loading Indicators**: Use global or component-level loading states for all async actions.

## Common Mistakes
- **Direct API Calls in UI**: `useEffect(() => { axios.get(...) }, [])` inside a component.
- **Missing Error Handling**: Assuming the API will always return `200 OK`.
- **Exposing Keys**: Putting API keys in the client-side code (use backend proxies if needed).

## Debugging Checklist
- [ ] Is the `BASE_URL` correct?
- [ ] Are the headers (Authorization, Content-Type) set?
- [ ] Is the data being transformed correctly before being saved to state?

## AI Assistant Instructions
- Default to using Axios and React Query for all API interactions.
- Automatically generate TypeScript interfaces for API responses.
- Suggest adding request/response logging for easier debugging in development.

## Real-World Failure Cases
- **Failure**: A token expires, and the user sees 10 "Unauthorized" alerts because every component is independently failing.
- **Fix**: Use an Axios interceptor to detect `401` errors and trigger a single "Session Expired" modal or automatic logout.

## Best Practices Checklist
- [ ] Centralized Axios instance?
- [ ] Token injection via interceptors?
- [ ] Typed responses for all endpoints?

## Final Validation Checklist
- [ ] Are all async operations wrapped in try-catch (or handled by Query)?
- [ ] Is the API surface clean and documented?
