# React Native Patterns

## Platform-Specific Code

```typescript
import { Platform } from 'react-native';

const styles = StyleSheet.create({
  container: {
    padding: Platform.select({
      ios: 20,
      android: 16,
      default: 16
    }),
  },
});

// Platform-specific files
// Button.ios.tsx
// Button.android.tsx
// Button.tsx (fallback)
```

## Offline-First Pattern

```typescript
import NetInfo from '@react-native-community/netinfo';
import AsyncStorage from '@react-native-async-storage/async-storage';

async function fetchWithCache(url: string) {
  const cached = await AsyncStorage.getItem(url);
  
  const isConnected = await NetInfo.fetch().then(state => state.isConnected);
  
  if (!isConnected && cached) {
    return JSON.parse(cached);
  }
  
  const response = await fetch(url);
  const data = await response.json();
  
  await AsyncStorage.setItem(url, JSON.stringify(data));
  
  return data;
}
```

**RULES**:
- **IMPLEMENT** offline-first
- **CACHE** data locally
- **HANDLE** platform differences
- **OPTIMIZE** for mobile networks
