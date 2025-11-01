# Database Query Patterns

## Prevent N+1 Queries

```typescript
// ❌ BAD: N+1 queries
const users = await db.user.findMany();
for (const user of users) {
  user.posts = await db.post.findMany({ where: { userId: user.id } });
}

// ✅ GOOD: Eager loading
const users = await db.user.findMany({
  include: {
    posts: true
  }
});
```

## Complex Query with CTE

```sql
WITH user_stats AS (
  SELECT 
    user_id,
    COUNT(*) as post_count,
    MAX(created_at) as last_post_at
  FROM posts
  WHERE deleted_at IS NULL
  GROUP BY user_id
)
SELECT 
  u.id,
  u.name,
  us.post_count,
  us.last_post_at
FROM users u
INNER JOIN user_stats us ON u.id = us.user_id
WHERE us.last_post_at > NOW() - INTERVAL '30 days'
ORDER BY post_count DESC
LIMIT 10;
```

**RULES**:
- **USE** CTEs for readability
- **AVOID** N+1 queries
- **INDEX** foreign keys
- **USE** EXPLAIN to analyze
