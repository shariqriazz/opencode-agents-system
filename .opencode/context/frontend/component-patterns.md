# Component Patterns

## Container/Presentational Pattern

**Container Component (Logic):**
```typescript
function UserProfileContainer({ userId }: { userId: string }) {
  const { data, loading, error } = useUser(userId);
  
  if (loading) return <LoadingSpinner />;
  if (error) return <ErrorMessage error={error} />;
  
  return <UserProfilePresentation user={data} />;
}
```

**Presentational Component (UI):**
```typescript
interface UserProfilePresentationProps {
  user: User;
}

function UserProfilePresentation({ user }: UserProfilePresentationProps) {
  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

## Compound Component Pattern

```typescript
interface TabsProps {
  children: React.ReactNode;
  defaultTab?: string;
}

function Tabs({ children, defaultTab }: TabsProps) {
  const [activeTab, setActiveTab] = useState(defaultTab);
  
  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      {children}
    </TabsContext.Provider>
  );
}

Tabs.List = function TabsList({ children }: { children: React.ReactNode }) {
  return <div role="tablist">{children}</div>;
};

Tabs.Tab = function Tab({ id, children }: { id: string; children: React.ReactNode }) {
  const { activeTab, setActiveTab } = useTabsContext();
  return (
    <button
      role="tab"
      aria-selected={activeTab === id}
      onClick={() => setActiveTab(id)}
    >
      {children}
    </button>
  );
};
```

**RULES**:
- **USE** for flexible component APIs
- **PROVIDE** context for child components
- **IMPLEMENT** proper accessibility
