# Form Validation: Integrity & UX

## Purpose
To ensure that all user input is validated rigorously for both security and user experience, providing clear, real-time feedback while maintaining high performance.

## Core Principles
1. **Real-time Feedback**: Validate as the user types or on blur, not just on submit.
2. **Schema-Based**: Use a schema library (Zod/Yup) for single-source-of-truth validation.
3. **Performance**: Avoid re-rendering the entire form on every keystroke.
4. **Accessibility**: Use ARIA attributes to announce errors to screen readers.

## Recommended Tech Stack
- **Library**: `react-hook-form` (for performance and DX).
- **Validation**: `zod` (for type-safe schema definitions).

## Standard Workflow

### 1. Define the Schema
```typescript
const loginSchema = z.object({
  email: z.string().email("Invalid email address"),
  password: z.string().min(8, "Password must be at least 8 characters"),
});
```

### 2. Implement the Form
```typescript
const { register, handleSubmit, formState: { errors } } = useForm({
  resolver: zodResolver(loginSchema),
});
```

### 3. Display Errors
```tsx
<input {...register('email')} aria-invalid={errors.email ? "true" : "false"} />
{errors.email && <p role="alert" className="error-text">{errors.email.message}</p>}
```

## Recommended Practices
- **Disabled Submit**: Disable the submit button until the form is valid (or show errors on click).
- **Clear Errors**: Clear error messages as soon as the user starts correcting the field.
- **Loading States**: Show a spinner inside the submit button during API processing.

## Common Mistakes
- **Manual State for Forms**: Using `const [email, setEmail] = useState('')` for 10+ fields.
- **Missing Server-Side Sync**: Not showing backend validation errors (e.g., "Email already taken").
- **Generic Errors**: Using "Invalid input" instead of "Postal code must be 5 digits."

## AI Assistant Instructions
- Default to `react-hook-form` and `zod` for all form generations.
- Always include `role="alert"` for error messages.
- Suggest "Skeleton Loaders" or "Overlay Spinners" for long-running form submissions.

## Real-World Failure Cases
- **Failure**: A user fills out a long form, hits submit, and the page reloads, losing all their data because of a validation error.
- **Fix**: Use client-side validation to prevent submission until clean, and ensure the form state is preserved if server-side validation fails.

## Best Practices Checklist
- [ ] Zod schema defined?
- [ ] React Hook Form used for state?
- [ ] ARIA labels for accessibility?

## Final Validation Checklist
- [ ] Does the form handle "Submit on Enter"?
- [ ] Are backend errors displayed correctly?
- [ ] Is the form performant with 20+ fields?
