# Testing Patterns

## Unit Test Pattern

```typescript
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import UserProfile from './UserProfile';

describe('UserProfile', () => {
  it('renders user name', () => {
    render(<UserProfile user={{ name: 'John Doe' }} />);
    expect(screen.getByText('John Doe')).toBeInTheDocument();
  });

  it('handles update click', async () => {
    const onUpdate = jest.fn();
    render(<UserProfile user={{ name: 'John' }} onUpdate={onUpdate} />);
    
    await userEvent.click(screen.getByRole('button', { name: /update/i }));
    expect(onUpdate).toHaveBeenCalled();
  });
});
```

## Integration Test Pattern

```typescript
import request from 'supertest';
import app from '../app';

describe('POST /api/users', () => {
  it('creates user with valid data', async () => {
    const response = await request(app)
      .post('/api/users')
      .send({
        name: 'John Doe',
        email: 'john@example.com',
        password: 'password123'
      });
    
    expect(response.status).toBe(201);
    expect(response.body.success).toBe(true);
    expect(response.body.data).toHaveProperty('id');
  });

  it('returns 400 for invalid data', async () => {
    const response = await request(app)
      .post('/api/users')
      .send({ name: 'J' }); // Invalid
    
    expect(response.status).toBe(400);
  });
});
```

**RULES**:
- **FOLLOW** AAA pattern (Arrange, Act, Assert)
- **TEST** one thing at a time
- **MOCK** external dependencies
- **TEST** error cases
