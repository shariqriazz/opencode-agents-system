# Security Patterns

## Input Validation Pattern

```typescript
import { z } from 'zod';
import DOMPurify from 'isomorphic-dompurify';

// Schema validation
const userInputSchema = z.object({
  name: z.string().min(2).max(100),
  email: z.string().email(),
  bio: z.string().max(500).optional()
});

// Sanitize HTML input
function sanitizeHtml(input: string): string {
  return DOMPurify.sanitize(input, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a'],
    ALLOWED_ATTR: ['href']
  });
}

// Validate and sanitize
function processUserInput(input: unknown) {
  const validated = userInputSchema.safeParse(input);
  
  if (!validated.success) {
    throw new Error('Invalid input');
  }
  
  return {
    ...validated.data,
    bio: validated.data.bio ? sanitizeHtml(validated.data.bio) : undefined
  };
}
```

## SQL Injection Prevention

```typescript
// ❌ BAD: SQL injection vulnerable
const query = `SELECT * FROM users WHERE email = '${email}'`;

// ✅ GOOD: Parameterized query
const query = 'SELECT * FROM users WHERE email = $1';
const result = await db.query(query, [email]);
```

**RULES**:
- **ALWAYS** validate input
- **ALWAYS** sanitize user input
- **USE** parameterized queries
- **NEVER** trust client data
