# Loading, Error & Empty States: Polishing the Edge Cases

## Purpose
To ensure the application remains professional and helpful even when things go wrong or data is missing, preventing users from feeling "stuck" or confused by blank screens.

## Core Principles
1. **Never Show a Blank Screen**: Every async operation must have a visible transition state.
2. **Contextual Feedback**: Errors should explain *what* happened and *how* to fix it.
3. **Empty states are Opportunities**: Use empty states to encourage action (e.g., "No orders found. Start shopping!").
4. **Visual Continuity**: Match the style of edge cases with the rest of the application.

## Recommended Practices

### 1. Loading States
- **Skeleton Loaders**: Preferred for structural changes (e.g., card lists, profiles).
- **Progressive Loading**: Show low-res placeholders for images.
- **Micro-spinners**: Use inside buttons during submission.

### 2. Error States
- **Soft Failures**: Use "Toasts" for non-critical errors (e.g., "Failed to save").
- **Hard Failures**: Use full-page error components with a "Reload" button for critical failures.
- **Categorization**: Distinguish between Network Errors, Auth Errors, and Server Errors.

### 3. Empty States
- **Clear Imagery**: Use a simple, professional illustration or icon.
- **Direct Action**: Include a "Call to Action" (CTA) button.
- **Helpful Copy**: Explain why the screen is empty.

## Recommended Structure (React)
```tsx
if (isLoading) return <ProductSkeleton />;
if (isError) return <ErrorMessage message={error.message} retry={refetch} />;
if (data.length === 0) return <EmptyState title="No Products" description="..." actionLabel="Add One" />;

return <ProductList items={data} />;
```

## Common Mistakes
- **Infinite Spinners**: A spinner that never goes away because an error wasn't caught.
- **Generic Errors**: "An error occurred" without a way to fix it.
- **Boring Empty States**: Just showing a text "No data."
- **Layout Jumps**: Content popping in and pushing existing elements around.

## AI Assistant Instructions
- When generating data-fetching logic, automatically include Loading/Error/Empty handlers.
- Suggest "Skeleton Screens" instead of "Full Page Spinners" for better perceived performance.
- Ensure all "Retry" buttons are functional.

## Real-World Failure Cases
- **Failure**: A user clicks "Pay Now," the button stays clickable, they click 5 times, and get charged 5 times because there was no loading state.
- **Fix**: Disable the button and show a "Processing..." state immediately upon click.

## Best Practices Checklist
- [ ] Skeleton loaders match the final layout?
- [ ] Error messages are user-friendly (not technical jargon)?
- [ ] Empty states have a clear CTA?

## Final Validation Checklist
- [ ] Does the UI feel "alive" during loading?
- [ ] Can the user recover from every error?
- [ ] Is the empty state encouraging?
