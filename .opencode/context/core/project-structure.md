# Project Structure and Conventions

## Standard Directory Structure

```
project/
├── src/
│   ├── components/     # UI components (React/Vue/Angular)
│   ├── pages/          # Page components or routes
│   ├── hooks/          # Custom hooks (React)
│   ├── composables/    # Composables (Vue)
│   ├── services/       # Business logic and API clients
│   ├── utils/          # Utility functions
│   ├── lib/            # Third-party integrations
│   ├── types/          # TypeScript type definitions
│   ├── config/         # Configuration files
│   ├── constants/      # Application constants
│   ├── store/          # State management (Redux/Zustand/Pinia)
│   ├── api/            # API route handlers (backend)
│   ├── models/         # Data models (backend)
│   ├── middleware/     # Middleware functions
│   └── db/             # Database configuration and migrations
├── tests/
│   ├── unit/           # Unit tests
│   ├── integration/    # Integration tests
│   └── e2e/            # End-to-end tests
├── public/             # Static assets
├── docs/               # Documentation
└── scripts/            # Build and utility scripts
```

---

## File Naming Conventions

**Components (Frontend):**
- PascalCase for component files: `UserProfile.tsx`, `NavigationBar.vue`
- Match component name to file name
- Use `.tsx` for React, `.vue` for Vue, `.component.ts` for Angular

**Hooks/Composables:**
- camelCase with prefix: `useAuth.ts`, `useDebounce.ts` (React)
- camelCase with prefix: `useUser.ts`, `useFetch.ts` (Vue)

**Utilities:**
- camelCase: `formatDate.ts`, `validateEmail.ts`
- Group related utilities: `string-utils.ts`, `array-utils.ts`

**Types:**
- PascalCase with `.types.ts` suffix: `User.types.ts`, `ApiResponse.types.ts`
- Or use `types/index.ts` for shared types

**Tests:**
- Same name as source with `.test.ts` or `.spec.ts`: `UserProfile.test.tsx`
- Place next to source file or mirror structure in `tests/`

**API Routes (Backend):**
- kebab-case: `user-routes.ts`, `auth-controller.ts`
- RESTful naming: `users.ts`, `posts.ts`

---

## Import Patterns

**ALWAYS** use absolute imports with path aliases:

```typescript
// ✅ GOOD: Absolute imports
import { UserProfile } from '@/components/UserProfile';
import { useAuth } from '@/hooks/useAuth';
import { formatDate } from '@/utils/formatDate';
import type { User } from '@/types/User.types';

// ❌ BAD: Relative imports
import { UserProfile } from '../../components/UserProfile';
import { useAuth } from '../hooks/useAuth';
```

**Configure in tsconfig.json:**

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"],
      "@hooks/*": ["src/hooks/*"],
      "@utils/*": ["src/utils/*"],
      "@types/*": ["src/types/*"]
    }
  }
}
```

---

## Export Patterns

**Named exports (preferred):**

```typescript
// ✅ GOOD: Named exports
export function formatDate(date: Date): string { }
export function parseDate(dateString: string): Date { }

// Import
import { formatDate, parseDate } from '@/utils/date';
```

**Default exports (for components):**

```typescript
// ✅ GOOD: Default export for main component
export default function UserProfile() { }

// Import
import UserProfile from '@/components/UserProfile';
```

**Index files for clean imports:**

```typescript
// utils/index.ts
export { formatDate, parseDate } from './date';
export { validateEmail, validatePhone } from './validation';

// Import
import { formatDate, validateEmail } from '@/utils';
```

---

## Code Organization Rules

**Component Structure:**

```typescript
// 1. Imports
import React, { useState, useEffect } from 'react';
import { Button } from '@/components/ui/Button';
import { useAuth } from '@/hooks/useAuth';
import type { User } from '@/types/User.types';

// 2. Types/Interfaces
interface UserProfileProps {
  userId: string;
  onUpdate?: (user: User) => void;
}

// 3. Component
export default function UserProfile({ userId, onUpdate }: UserProfileProps) {
  // 3a. Hooks
  const { user } = useAuth();
  const [loading, setLoading] = useState(false);
  
  // 3b. Effects
  useEffect(() => {
    // effect logic
  }, [userId]);
  
  // 3c. Handlers
  const handleUpdate = () => {
    // handler logic
  };
  
  // 3d. Render
  return (
    <div>{/* JSX */}</div>
  );
}
```

**Service/Utility Structure:**

```typescript
// 1. Imports
import axios from 'axios';
import type { User, ApiResponse } from '@/types';

// 2. Constants
const API_BASE_URL = process.env.API_URL || 'http://localhost:3000';

// 3. Types
interface FetchOptions {
  timeout?: number;
  retries?: number;
}

// 4. Main functions
export async function fetchUser(id: string, options?: FetchOptions): Promise<ApiResponse<User>> {
  // implementation
}

// 5. Helper functions (not exported)
function handleApiError(error: unknown): ApiResponse<never> {
  // implementation
}
```

---

## Environment Variables

**Naming Convention:**

```bash
# Frontend (public, prefixed)
NEXT_PUBLIC_API_URL=https://api.example.com
VITE_API_URL=https://api.example.com
REACT_APP_API_URL=https://api.example.com

# Backend (private)
DATABASE_URL=postgresql://localhost:5432/mydb
API_KEY=secret-key-here
JWT_SECRET=jwt-secret-here
NODE_ENV=development
PORT=3000
```

**Usage:**

```typescript
// ✅ GOOD: Validate required env vars on startup
const config = {
  apiUrl: process.env.API_URL,
  databaseUrl: process.env.DATABASE_URL,
  jwtSecret: process.env.JWT_SECRET,
};

// Validate
const requiredEnvVars = ['API_URL', 'DATABASE_URL', 'JWT_SECRET'];
for (const envVar of requiredEnvVars) {
  if (!process.env[envVar]) {
    throw new Error(`Missing required environment variable: ${envVar}`);
  }
}
```

---

## Testing Structure

**Test File Location:**

```
Option 1: Co-located
src/
  components/
    UserProfile.tsx
    UserProfile.test.tsx

Option 2: Mirrored
src/
  components/
    UserProfile.tsx
tests/
  components/
    UserProfile.test.tsx
```

**Test Structure:**

```typescript
import { render, screen } from '@testing-library/react';
import UserProfile from '@/components/UserProfile';

describe('UserProfile', () => {
  it('renders user name', () => {
    render(<UserProfile userId="123" />);
    expect(screen.getByText('John Doe')).toBeInTheDocument();
  });

  it('handles update click', async () => {
    const onUpdate = jest.fn();
    render(<UserProfile userId="123" onUpdate={onUpdate} />);
    // test logic
  });
});
```

---

## Configuration Files

**Location and Purpose:**

```
project/
├── .env                  # Environment variables (DO NOT COMMIT)
├── .env.example          # Example env vars (COMMIT THIS)
├── .gitignore            # Git ignore rules
├── .eslintrc.js          # ESLint configuration
├── .prettierrc           # Prettier configuration
├── tsconfig.json         # TypeScript configuration
├── package.json          # Dependencies and scripts
├── vite.config.ts        # Vite configuration
├── next.config.js        # Next.js configuration
└── tailwind.config.js    # Tailwind CSS configuration
```

---

## Git Conventions

**Branch Naming:**

```bash
feature/user-authentication
fix/login-validation-bug
refactor/api-client-cleanup
docs/api-documentation
chore/update-dependencies
```

**Commit Messages:**

```bash
# Format: <type>: <description>
feat: add user authentication system
fix: resolve memory leak in rendering process
docs: update API documentation
refactor: simplify error handling logic
test: add unit tests for auth flow
chore: update dependencies
```

---

## RULES

- **ALWAYS** use absolute imports with path aliases
- **ALWAYS** follow consistent naming conventions
- **ALWAYS** validate environment variables on startup
- **NEVER** commit .env files to git
- **USE** TypeScript for all new code
- **USE** named exports for utilities, default for components
- **ORGANIZE** imports: external → internal → types
- **GROUP** related files in directories
