# Essential Patterns - Core Knowledge Base

## Error Handling Pattern

**ALWAYS** handle errors gracefully:

```typescript
try {
  const result = await riskyOperation();
  return { success: true, data: result };
} catch (error) {
  console.error('Operation failed:', error);
  return { success: false, error: error.message };
}
```

**RULES**:
- **ALWAYS** use try-catch for async operations
- **ALWAYS** log errors with context
- **NEVER** expose internal error details to users
- **RETURN** structured error responses

---

## Validation Pattern

**ALWAYS** validate input data:

```typescript
import { z } from 'zod';

const userSchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
  age: z.number().min(18)
});

function validateUser(input: unknown) {
  const result = userSchema.safeParse(input);
  
  if (!result.success) {
    return {
      valid: false,
      errors: result.error.errors.map(e => ({
        field: e.path.join('.'),
        message: e.message
      }))
    };
  }
  
  return { valid: true, data: result.data };
}
```

**RULES**:
- **ALWAYS** validate at API boundaries
- **USE** schema validation libraries (Zod, Joi, Yup)
- **RETURN** clear validation errors
- **NEVER** trust client input

---

## Type Safety Pattern

**ALWAYS** use strict TypeScript types:

```typescript
// Define clear interfaces
interface User {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
}

interface ApiResponse<T> {
  success: boolean;
  data?: T;
  error?: string;
}

// Use generics for type-safe responses
async function fetchUser(id: string): Promise<ApiResponse<User>> {
  try {
    const response = await fetch(`/api/users/${id}`);
    const data = await response.json();
    return { success: true, data };
  } catch (error) {
    return { success: false, error: error.message };
  }
}
```

**RULES**:
- **ALWAYS** enable strict mode in tsconfig.json
- **AVOID** using `any` type
- **USE** generics for reusable types
- **DEFINE** clear interfaces for data structures

---

## Async/Await Pattern

**ALWAYS** handle promises properly:

```typescript
// ❌ BAD: Nested promises
fetchUser().then(user => {
  return fetchPosts(user.id).then(posts => {
    return { user, posts };
  });
});

// ✅ GOOD: Async/await with error handling
async function getUserWithPosts(userId: string) {
  try {
    const user = await fetchUser(userId);
    const posts = await fetchPosts(user.id);
    return { user, posts };
  } catch (error) {
    console.error('Failed to fetch user data:', error);
    throw error;
  }
}
```

**RULES**:
- **ALWAYS** use async/await over .then()
- **ALWAYS** wrap in try-catch
- **AVOID** mixing promises and async/await
- **USE** Promise.all() for parallel operations

---

## Security Pattern

**NEVER** expose sensitive information:

```typescript
// ❌ BAD: Exposing internal errors
return { error: 'Database connection failed: ' + error.message };

// ✅ GOOD: Generic error message
return { error: 'An unexpected error occurred. Please try again.' };

// ✅ GOOD: Sanitize user input
import DOMPurify from 'isomorphic-dompurify';

function sanitizeInput(input: string): string {
  return DOMPurify.sanitize(input);
}

// ✅ GOOD: Use environment variables for secrets
const config = {
  apiKey: process.env.API_KEY,
  databaseUrl: process.env.DATABASE_URL
};

if (!config.apiKey) {
  throw new Error('API_KEY environment variable is required');
}
```

**RULES**:
- **NEVER** expose stack traces to users
- **NEVER** commit secrets to git
- **ALWAYS** sanitize user input
- **ALWAYS** use environment variables for secrets
- **USE** .env files (never commit them)

---

## Logging Pattern

**USE** consistent logging levels:

```typescript
// Debug information (development only)
console.debug('Processing request:', { requestId, userId });

// Info for important events
console.info('User authenticated:', { userId, timestamp: new Date() });

// Warning for potential issues
console.warn('Rate limit approaching:', { userId, remaining: 5 });

// Error for failures
console.error('Database connection failed:', { error, timestamp: new Date() });
```

**RULES**:
- **USE** appropriate log levels
- **INCLUDE** context in log messages
- **AVOID** logging sensitive data (passwords, tokens)
- **USE** structured logging in production

---

## Testing Pattern

**ALWAYS** write testable code:

```typescript
// ❌ BAD: Hard to test
export function processPayment(amount: number) {
  const apiKey = process.env.STRIPE_KEY;
  // Direct API call - hard to mock
}

// ✅ GOOD: Dependency injection
export interface PaymentService {
  processPayment(amount: number): Promise<boolean>;
}

export function createPaymentProcessor(service: PaymentService) {
  return {
    async process(amount: number) {
      return service.processPayment(amount);
    }
  };
}

// In tests
const mockService: PaymentService = {
  processPayment: async () => true
};
const processor = createPaymentProcessor(mockService);
```

**RULES**:
- **USE** dependency injection
- **AVOID** global state
- **MOCK** external dependencies
- **TEST** edge cases and error paths

---

## Documentation Pattern

**ALWAYS** document complex logic:

```typescript
/**
 * Calculates the total price including tax and discounts
 * @param basePrice - The original price before modifications
 * @param taxRate - Tax rate as decimal (e.g., 0.08 for 8%)
 * @param discountPercent - Discount percentage (0-100)
 * @returns The final price after tax and discount
 * @example
 * calculateTotalPrice(100, 0.08, 10) // Returns 97.20
 */
function calculateTotalPrice(
  basePrice: number,
  taxRate: number = 0.08,
  discountPercent: number = 0
): number {
  const discountAmount = basePrice * (discountPercent / 100);
  const discountedPrice = basePrice - discountAmount;
  const taxAmount = discountedPrice * taxRate;
  return discountedPrice + taxAmount;
}
```

**RULES**:
- **USE** JSDoc/TSDoc for functions
- **EXPLAIN** non-obvious decisions in comments
- **INCLUDE** examples in documentation
- **AVOID** obvious comments

---

## Performance Pattern

**AVOID** unnecessary operations in loops:

```typescript
// ❌ BAD: Repeated calculations
const results = [];
for (let i = 0; i < items.length; i++) {
  results.push(items[i] * calculateTax(items[i])); // calculateTax called repeatedly
}

// ✅ GOOD: Pre-calculate or cache
const results = [];
const taxRate = getCurrentTaxRate(); // Calculate once
for (let i = 0; i < items.length; i++) {
  results.push(items[i] * taxRate);
}

// ✅ BETTER: Use map for functional approach
const taxRate = getCurrentTaxRate();
const results = items.map(item => item * taxRate);
```

**RULES**:
- **AVOID** calculations inside loops
- **USE** memoization for expensive operations
- **PREFER** functional methods (map, filter, reduce)
- **MEASURE** before optimizing

---

## Code Organization Pattern

**KEEP** functions focused and small:

```typescript
// ❌ BAD: One function doing too much
function processOrder(orderData) {
  // Validate input
  // Calculate pricing
  // Save to database
  // Send email
  // Log analytics
}

// ✅ GOOD: Separated concerns
function validateOrder(orderData) { /* validation logic */ }
function calculatePricing(orderData) { /* pricing logic */ }
function saveOrder(orderData) { /* database logic */ }
function sendConfirmation(orderData) { /* email logic */ }
function logAnalytics(orderData) { /* analytics logic */ }

async function processOrder(orderData) {
  validateOrder(orderData);
  const pricing = calculatePricing(orderData);
  await saveOrder({ ...orderData, pricing });
  await sendConfirmation(orderData);
  logAnalytics(orderData);
}
```

**RULES**:
- **ONE** function, one responsibility
- **SMALL** functions (< 20 lines ideal)
- **DESCRIPTIVE** function names
- **EXTRACT** reusable logic
