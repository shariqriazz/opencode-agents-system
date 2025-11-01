# API Design Patterns

## RESTful API Pattern

```typescript
import { Router } from 'express';
import { z } from 'zod';

const router = Router();

const createUserSchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
  password: z.string().min(8)
});

router.post('/users', async (req, res, next) => {
  try {
    const validated = createUserSchema.safeParse(req.body);
    if (!validated.success) {
      return res.status(400).json({
        error: 'Validation failed',
        details: validated.error.errors
      });
    }

    const user = await userService.create(validated.data);
    res.status(201).json({ success: true, data: user });
  } catch (error) {
    next(error);
  }
});
```

## Pagination Pattern

```typescript
router.get('/users', async (req, res) => {
  const page = parseInt(req.query.page as string) || 1;
  const limit = Math.min(parseInt(req.query.limit as string) || 20, 100);
  const offset = (page - 1) * limit;

  const [users, total] = await Promise.all([
    userService.findMany({ offset, limit }),
    userService.count()
  ]);

  res.json({
    success: true,
    data: users,
    pagination: {
      page,
      limit,
      total,
      totalPages: Math.ceil(total / limit),
      hasNext: offset + limit < total,
      hasPrev: page > 1
    }
  });
});
```

**RULES**:
- **VALIDATE** all inputs
- **USE** proper HTTP status codes
- **IMPLEMENT** pagination
- **HANDLE** errors consistently
