# Expo + React Native Complete Setup

A production-minded starter for building **iOS**, **Android**, and **web** apps with **Expo** and **React Native**. Covers project creation, routing, styling, state, data fetching, storage, testing, linting, environment variables, and releases with EAS.

## Table of contents

1. [Prerequisites](#1-prerequisites)
2. [Create the project](#2-create-the-project)
3. [Run the app](#3-run-the-app)
4. [Project structure](#4-project-structure)
5. [Routing with Expo Router](#5-routing-with-expo-router)
6. [Core components and styling](#6-core-components-and-styling)
7. [State management](#7-state-management)
8. [Data fetching](#8-data-fetching)
9. [Local storage](#9-local-storage)
10. [Environment variables](#10-environment-variables)
11. [Permissions and native features](#11-permissions-and-native-features)
12. [Linting and formatting](#12-linting-and-formatting)
13. [Testing](#13-testing)
14. [App configuration](#14-app-configuration)
15. [Development builds](#15-development-builds)
16. [Build and release with EAS](#16-build-and-release-with-eas)
17. [Over-the-air updates](#17-over-the-air-updates)
18. [Useful commands](#18-useful-commands)
19. [Troubleshooting](#19-troubleshooting)

## 1. Prerequisites

- [Node.js](https://nodejs.org/) LTS
- npm, yarn, or pnpm
- Git
- A code editor (VS Code recommended)
- **Expo Go** on your phone (App Store / Google Play), or an emulator:
  - **Android:** [Android Studio](https://developer.android.com/studio) with a virtual device
  - **iOS (macOS only):** [Xcode](https://developer.apple.com/xcode/) with a simulator

```bash
node -v
npm -v
git --version
```

## 2. Create the project

```bash
npx create-expo-app@latest my-app
cd my-app
```

This creates a TypeScript project with Expo Router already configured.

Optional: remove the sample screens and start clean.

```bash
npm run reset-project
```

## 3. Run the app

```bash
npx expo start
```
 
| Key | Action |
| --- | --- |
| `a` | Open on Android emulator |
| `i` | Open on iOS simulator (macOS) |
| `w` | Open in the web browser |
| `r` | Reload the app |
| `j` | Open the debugger |
| QR code | Scan with Expo Go |

If your phone cannot connect over Wi-Fi:

```bash
npx expo start --tunnel
```

## 4. Project structure

A scalable layout. The default template is smaller, so create these folders as you need them.

```
my-app/
├── app/                    # Routes (every file is a screen)
│   ├── (tabs)/
│   │   ├── _layout.tsx
│   │   ├── index.tsx
│   │   └── settings.tsx
│   ├── _layout.tsx
│   └── +not-found.tsx
├── assets/                 # Images, fonts
├── components/             # Reusable UI
├── hooks/                  # Custom hooks
├── services/               # API clients
├── store/                  # Global state
├── constants/              # Colors, config
├── utils/                  # Helpers
├── __tests__/              # Tests
├── app.json                # Expo config
├── eas.json                # EAS build config
├── tsconfig.json
└── package.json
```

The `@/` import alias points to the project root, so you can write:

```tsx
import { Button } from '@/components/Button';
```

## 5. Routing with Expo Router

Every file inside `app/` becomes a route.

| File | Route |
| --- | --- |
| `app/index.tsx` | `/` |
| `app/about.tsx` | `/about` |
| `app/user/[id].tsx` | `/user/42` |
| `app/(tabs)/settings.tsx` | `/settings` (inside the tab group) |

**Root layout** (`app/_layout.tsx`):

```tsx
import { Stack } from 'expo-router';

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
      <Stack.Screen name="user/[id]" options={{ title: 'User' }} />
    </Stack>
  );
}
```

**Tabs** (`app/(tabs)/_layout.tsx`):

```tsx
import { Tabs } from 'expo-router';

export default function TabLayout() {
  return (
    <Tabs>
      <Tabs.Screen name="index" options={{ title: 'Home' }} />
      <Tabs.Screen name="settings" options={{ title: 'Settings' }} />
    </Tabs>
  );
}
```

**Navigating and reading params:**

```tsx
import { Link, router, useLocalSearchParams } from 'expo-router';

// Declarative
<Link href="/user/42">Open user</Link>

// Imperative
router.push('/user/42');
router.back();

// Reading params in app/user/[id].tsx
const { id } = useLocalSearchParams<{ id: string }>();
```

## 6. Core components and styling

React Native uses native components instead of HTML elements.

| Web | React Native |
| --- | --- |
| `div` | `View` |
| `p`, `span` | `Text` |
| `img` | `Image` (or `expo-image`) |
| `button` | `Pressable` |
| `input` | `TextInput` |
| scrollable `div` | `ScrollView` / `FlatList` |

Example screen:

```tsx
import { useState } from 'react';
import { View, Text, TextInput, Pressable, FlatList, StyleSheet } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';

export default function TodoScreen() {
  const [text, setText] = useState('');
  const [items, setItems] = useState<string[]>([]);

  const add = () => {
    if (!text.trim()) return;
    setItems((prev) => [...prev, text.trim()]);
    setText('');
  };

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.title}>Todos</Text>
      <View style={styles.row}>
        <TextInput
          style={styles.input}
          value={text}
          onChangeText={setText}
          placeholder="Add a task"
          onSubmitEditing={add}
        />
        <Pressable style={styles.button} onPress={add}>
          <Text style={styles.buttonText}>Add</Text>
        </Pressable>
      </View>
      <FlatList
        data={items}
        keyExtractor={(item, i) => `${item}-${i}`}
        renderItem={({ item }) => <Text style={styles.item}>{item}</Text>}
      />
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16 },
  title: { fontSize: 28, fontWeight: '700', marginBottom: 16 },
  row: { flexDirection: 'row', gap: 8, marginBottom: 16 },
  input: { flex: 1, borderWidth: 1, borderColor: '#ccc', borderRadius: 8, padding: 10 },
  button: { backgroundColor: '#2563eb', borderRadius: 8, paddingHorizontal: 16, justifyContent: 'center' },
  buttonText: { color: '#fff', fontWeight: '600' },
  item: { paddingVertical: 10, fontSize: 16 },
});
```

Tips:

- Use `FlatList` for long lists, not `ScrollView` with `.map()`.
- Wrap screens in `SafeAreaView` to avoid notches and system bars.
- Use `Platform.OS` for platform-specific behavior.
- Use `useColorScheme()` for light and dark mode.

## 7. State management

For local state, use `useState` and `useReducer`. For global state, [Zustand](https://github.com/pmndrs/zustand) is small and simple.

```bash
npm install zustand
```

`store/useCounter.ts`:

```ts
import { create } from 'zustand';

type CounterState = {
  count: number;
  increment: () => void;
  reset: () => void;
};

export const useCounter = create<CounterState>((set) => ({
  count: 0,
  increment: () => set((s) => ({ count: s.count + 1 })),
  reset: () => set({ count: 0 }),
}));
```

Usage:

```tsx
const { count, increment } = useCounter();
```

## 8. Data fetching

[TanStack Query](https://tanstack.com/query) handles caching, loading states, and retries.

```bash
npm install @tanstack/react-query
```

Wrap your app in `app/_layout.tsx`:

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { Stack } from 'expo-router';

const queryClient = new QueryClient();

export default function RootLayout() {
  return (
    <QueryClientProvider client={queryClient}>
      <Stack />
    </QueryClientProvider>
  );
}
```

Use it in a screen:

```tsx
import { useQuery } from '@tanstack/react-query';
import { ActivityIndicator, Text } from 'react-native';

type Post = { id: number; title: string };

export default function Posts() {
  const { data, isLoading, error } = useQuery<Post[]>({
    queryKey: ['posts'],
    queryFn: async () => {
      const res = await fetch('https://jsonplaceholder.typicode.com/posts?_limit=10');
      if (!res.ok) throw new Error('Request failed');
      return res.json();
    },
  });

  if (isLoading) return <ActivityIndicator />;
  if (error) return <Text>Something went wrong</Text>;
  return <>{data?.map((p) => <Text key={p.id}>{p.title}</Text>)}</>;
}
```

## 9. Local storage

For simple key-value data:

```bash
npx expo install @react-native-async-storage/async-storage
```

```ts
import AsyncStorage from '@react-native-async-storage/async-storage';

await AsyncStorage.setItem('theme', 'dark');
const theme = await AsyncStorage.getItem('theme');
```

For sensitive data such as tokens, use secure storage instead:

```bash
npx expo install expo-secure-store
```

```ts
import * as SecureStore from 'expo-secure-store';

await SecureStore.setItemAsync('token', 'abc123');
const token = await SecureStore.getItemAsync('token');
```

For structured or larger data, consider `expo-sqlite`.

## 10. Environment variables

Create `.env` in the project root:

```
EXPO_PUBLIC_API_URL=https://api.example.com
```

Read it in code:

```ts
const apiUrl = process.env.EXPO_PUBLIC_API_URL;
```

Add `.env` to `.gitignore` if it holds anything private.

> Variables with the `EXPO_PUBLIC_` prefix are embedded in the app bundle and visible to anyone. Never store real secrets there. Keep secrets on a server.

## 11. Permissions and native features

Install Expo modules with `expo install` so versions match your SDK.

```bash
npx expo install expo-camera expo-location expo-image-picker expo-notifications
```

Example: requesting location permission.

```tsx
import * as Location from 'expo-location';

const getLocation = async () => {
  const { status } = await Location.requestForegroundPermissionsAsync();
  if (status !== 'granted') return null;
  return Location.getCurrentPositionAsync({});
};
```

Many modules need a config plugin entry in `app.json` for permission messages. Check each module's docs, for example:

```json
{
  "expo": {
    "plugins": [
      [
        "expo-camera",
        { "cameraPermission": "Allow $(PRODUCT_NAME) to access your camera." }
      ]
    ]
  }
}
```

## 12. Linting and formatting

ESLint (Expo's built-in setup):

```bash
npx expo lint
```

Prettier:

```bash
npm install --save-dev prettier
```

`.prettierrc`:

```json
{
  "singleQuote": true,
  "semi": true,
  "trailingComma": "all",
  "printWidth": 100
}
```

Add scripts to `package.json`:

```json
{
  "scripts": {
    "lint": "expo lint",
    "format": "prettier --write .",
    "typecheck": "tsc --noEmit"
  }
}
```

## 13. Testing

```bash
npx expo install jest-expo jest @types/jest --dev
npm install --save-dev @testing-library/react-native
```

In `package.json`:

```json
{
  "scripts": {
    "test": "jest --watchAll"
  },
  "jest": {
    "preset": "jest-expo"
  }
}
```

Example test, `__tests__/Greeting-test.tsx`:

```tsx
import { render, screen, fireEvent } from '@testing-library/react-native';
import { Text, Pressable } from 'react-native';
import { useState } from 'react';

function Counter() {
  const [n, setN] = useState(0);
  return (
    <Pressable onPress={() => setN(n + 1)}>
      <Text>Count: {n}</Text>
    </Pressable>
  );
}

test('increments the counter', () => {
  render(<Counter />);
  fireEvent.press(screen.getByText('Count: 0'));
  expect(screen.getByText('Count: 1')).toBeTruthy();
});
```

Run:

```bash
npm test
```

## 14. App configuration

Edit `app.json`:

```json
{
  "expo": {
    "name": "My App",
    "slug": "my-app",
    "scheme": "myapp",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/images/icon.png",
    "userInterfaceStyle": "automatic",
    "ios": {
      "bundleIdentifier": "com.yourname.myapp",
      "supportsTablet": true
    },
    "android": {
      "package": "com.yourname.myapp"
    },
    "web": {
      "bundler": "metro",
      "output": "static"
    }
  }
}
```

Choose your `bundleIdentifier` and `package` carefully. They identify your app in the stores and are hard to change later.

## 15. Development builds

Expo Go only includes a fixed set of native modules. When you need a library with custom native code, create a development build:

```bash
npx expo install expo-dev-client
npx expo run:android     # needs Android Studio
npx expo run:ios         # needs macOS and Xcode
```

Then start the dev server for it:

```bash
npx expo start --dev-client
```

## 16. Build and release with EAS

[EAS](https://expo.dev/eas) builds your app in the cloud.

```bash
npm install -g eas-cli
eas login
eas build:configure
```

Example `eas.json`:

```json
{
  "cli": { "version": ">= 12.0.0" },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "android": { "buildType": "apk" }
    },
    "production": {
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {}
  }
}
```

Build:

```bash
# Installable Android APK for testers
eas build --platform android --profile preview

# Store builds
eas build --platform android --profile production
eas build --platform ios --profile production
```

Submit:

```bash
eas submit --platform android
eas submit --platform ios
```

Requirements:

- **iOS:** a paid [Apple Developer Program](https://developer.apple.com/programs/) account
- **Android:** a [Google Play Console](https://play.google.com/console) account (one-time fee)

Web export:

```bash
npx expo export --platform web
```

Output goes to `dist/`, ready for any static host.

## 17. Over-the-air updates

Ship JavaScript and asset fixes without a new store release:

```bash
npx expo install expo-updates
eas update:configure
eas update --branch production --message "Fix login bug"
```

Native code changes (new native modules, SDK upgrades) still require a new build.

## 18. Useful commands

| Command | Purpose |
| --- | --- |
| `npx expo start` | Start dev server |
| `npx expo start -c` | Start with cleared cache |
| `npx expo start --tunnel` | Use tunnel connection |
| `npx expo install <pkg>` | Install an SDK-compatible package |
| `npx expo install --fix` | Fix dependency version mismatches |
| `npx expo-doctor` | Diagnose project issues |
| `npx expo prebuild` | Generate native `android/` and `ios/` folders |
| `npx expo run:android` | Build and run locally on Android |
| `npx expo run:ios` | Build and run locally on iOS |
| `eas build` | Cloud build |
| `eas update` | Publish an OTA update |

## 19. Troubleshooting

| Problem | Fix |
| --- | --- |
| QR code won't connect | Same Wi-Fi, or use `--tunnel` |
| Weird or stale behavior | `npx expo start -c` |
| Version mismatch warnings | `npx expo install --fix` |
| `Unable to resolve module` | Delete `node_modules`, run `npm install`, then `npx expo start -c` |
| Expo Go incompatible with project | Update Expo Go or use a development build |
| Native module crashes in Expo Go | Use a development build (section 15) |
| Android emulator not found | Start the emulator first, then press `a` |
| iOS build fails on Windows or Linux | Use `eas build`, since local iOS builds need macOS |
| Env variable is `undefined` | Check the `EXPO_PUBLIC_` prefix and restart with `-c` |

## Useful links

- [Expo docs](https://docs.expo.dev/)
- [Expo Router](https://docs.expo.dev/router/introduction/)
- [React Native docs](https://reactnative.dev/docs/getting-started)
- [EAS docs](https://docs.expo.dev/eas/)
- [Expo SDK reference](https://docs.expo.dev/versions/latest/)
- [React Native Directory](https://reactnative.directory/) (library search)

## License

MIT