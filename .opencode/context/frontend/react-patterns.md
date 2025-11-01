# React Patterns and Best Practices

## Custom Hook Pattern

**WHEN TO USE**: Reusable stateful logic

```typescript
function useApi<T>(url: string) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    let cancelled = false;
    
    async function fetchData() {
      try {
        const response = await fetch(url);
        const json = await response.json();
        if (!cancelled) {
          setData(json);
          setLoading(false);
        }
      } catch (err) {
        if (!cancelled) {
          setError(err as Error);
          setLoading(false);
        }
      }
    }
    
    fetchData();
    return () => { cancelled = true; };
  }, [url]);

  return { data, loading, error };
}
```

**RULES**:
- **ALWAYS** cleanup in useEffect return
- **ALWAYS** handle loading and error states
- **USE** TypeScript generics

## Component Composition Pattern

```typescript
function Card({ children }: { children: React.ReactNode }) {
  return <div className="card">{children}</div>;
}

Card.Header = ({ children }: { children: React.ReactNode }) => (
  <div className="card-header">{children}</div>
);

Card.Body = ({ children }: { children: React.ReactNode }) => (
  <div className="card-body">{children}</div>
);
```

## Performance Optimization

```typescript
// Use React.memo for expensive components
const ExpensiveComponent = React.memo(({ data }: Props) => {
  return <div>{/* expensive rendering */}</div>;
});

// Use useMemo for expensive calculations
const sortedData = useMemo(() => {
  return data.sort((a, b) => a.value - b.value);
}, [data]);

// Use useCallback for stable function references
const handleClick = useCallback(() => {
  // handler logic
}, [dependencies]);
```

**RULES**:
- **USE** React.memo only when needed
- **MEASURE** before optimizing
- **AVOID** premature optimization
