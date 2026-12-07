# React Native Basics: A Complete Step-by-Step Guide

A beginner-friendly walkthrough of React Native using **Expo**, the recommended way to start. Every topic includes examples. You should know basic JavaScript first (see `JavaScript-Basics.md`).

## Table of Contents

1. [What is React Native?](#1-what-is-react-native)
   - [React (Web) vs React Native: Comparison](#react-web-vs-react-native-comparison)
2. [Setup & Running Your First App](#2-setup--running-your-first-app)
3. [Project Structure](#3-project-structure)
4. [JSX Basics](#4-jsx-basics)
5. [Core Components](#5-core-components)
6. [Styling](#6-styling)
7. [Layout with Flexbox](#7-layout-with-flexbox)
8. [Components & Props](#8-components--props)
9. [State with `useState`](#9-state-with-usestate)
10. [Handling User Input](#10-handling-user-input)
11. [Lists: `FlatList`, `SectionList`, `ScrollView`](#11-lists-flatlist-sectionlist-scrollview)
12. [Hooks: `useEffect`, `useRef`, `useMemo`, `useCallback`](#12-hooks-useeffect-useref-usememo-usecallback)
13. [Conditional Rendering](#13-conditional-rendering)
14. [Navigation (Expo Router)](#14-navigation-expo-router)
15. [Navigation (React Navigation alternative)](#15-navigation-react-navigation-alternative)
16. [Fetching Data & APIs](#16-fetching-data--apis)
17. [Local Storage (AsyncStorage)](#17-local-storage-asyncstorage)
18. [Context API (Global State)](#18-context-api-global-state)
19. [Custom Hooks](#19-custom-hooks)
20. [Platform-Specific Code](#20-platform-specific-code)
21. [Responsive Design & Dimensions](#21-responsive-design--dimensions)
22. [Images, Icons & Fonts](#22-images-icons--fonts)
23. [Keyboard, Safe Areas & Status Bar](#23-keyboard-safe-areas--status-bar)
24. [Animations](#24-animations)
25. [Gestures & Touch Feedback](#25-gestures--touch-feedback)
26. [Native Device Features (Expo APIs)](#26-native-device-features-expo-apis)
27. [Using TypeScript](#27-using-typescript)
28. [Debugging](#28-debugging)
29. [Performance Tips](#29-performance-tips)
30. [Building & Publishing](#30-building--publishing)
31. [Best Practices](#31-best-practices)
32. [Mini Project: To-Do App](#32-mini-project-to-do-app)
33. [What to Learn Next](#33-what-to-learn-next)

---

## 1. What is React Native?

React Native (RN) lets you build **real native mobile apps** for iOS and Android using JavaScript (or TypeScript) and React.

- **One codebase**, two platforms (plus web via Expo).
- It renders **native UI components** (not a web view).
- Uses React concepts: components, props, state, hooks.
- **Expo** is a toolkit and framework on top of React Native that makes setup, development, and building much easier.

| Web (React) | React Native |
|---|---|
| `<div>` | `<View>` |
| `<p>`, `<span>`, `<h1>` | `<Text>` |
| `<img>` | `<Image>` |
| `<input>` | `<TextInput>` |
| `<button>` | `<Pressable>` / `<Button>` |
| CSS files | `StyleSheet` objects |
| `onClick` | `onPress` |

### React (Web) vs React Native: Comparison

Both share the same core: **components, props, state, hooks, and JSX**. What differs is the target platform and what you render to.

#### Overview

| Feature | React (Web / HTML) | React Native |
|---|---|---|
| **Runs on** | Web browsers | iOS and Android (web too, via Expo / React Native Web) |
| **Renders to** | HTML elements in the browser DOM | Real native UI components (`UIView`, `android.view.View`) |
| **Language** | JavaScript / TypeScript | JavaScript / TypeScript |
| **Core library** | `react` + `react-dom` | `react` + `react-native` |
| **Building blocks** | HTML tags (`div`, `p`, `img`) | RN components (`View`, `Text`, `Image`) |
| **Styling** | CSS, CSS Modules, Sass, Tailwind, styled-components | JS style objects via `StyleSheet` (NativeWind for Tailwind) |
| **Layout** | CSS (block, inline, flexbox, grid) | Flexbox only (no CSS Grid) |
| **Default flex direction** | `row` (when `display: flex` is set) | `column` |
| **Units** | `px`, `%`, `em`, `rem`, `vh`, `vw` | Unitless numbers (density-independent pixels) and `%` |
| **Event handling** | `onClick`, `onChange`, `onSubmit` | `onPress`, `onChangeText`, `onSubmitEditing` |
| **Navigation** | React Router, Next.js routing | Expo Router, React Navigation |
| **Entry point** | `index.html` + `ReactDOM.createRoot(...)` | `AppRegistry` / Expo entry (handled for you) |
| **Dev server** | Vite, Next.js, Create React App | Expo / Metro bundler |
| **Hot reload** | Hot Module Replacement | Fast Refresh |
| **Output** | Static files / server app hosted on the web | `.apk` / `.aab` (Android), `.ipa` (iOS) |
| **Distribution** | Deploy to a URL (Vercel, Netlify, etc.) | App Store / Google Play (plus OTA updates for JS) |
| **Device APIs** | Limited, via browser Web APIs | Full access: camera, GPS, sensors, biometrics, push notifications |
| **Local storage** | `localStorage`, `sessionStorage`, cookies, IndexedDB | AsyncStorage, SecureStore, SQLite, MMKV |
| **Scrolling** | Automatic (browser handles overflow) | Must use `ScrollView` / `FlatList` explicitly |
| **Platform differences** | Mostly browser differences | iOS vs Android behavior (`Platform.OS`) |
| **SEO** | Supported (especially with SSR / Next.js) | Not applicable |
| **Debugging** | Browser DevTools | React Native DevTools, Dev Menu, Flipper alternatives |
| **Learning curve** | Needs HTML + CSS knowledge | Needs React knowledge + mobile concepts (no HTML/CSS) |

#### Element and Component Mapping

| HTML / React Web | React Native | Notes |
|---|---|---|
| `<div>` | `<View>` | Generic container |
| `<p>`, `<span>`, `<h1>`-`<h6>`, `<label>` | `<Text>` | **All text must be in `<Text>`** |
| `<img src="..." />` | `<Image source={...} />` | Remote images need explicit `width` and `height` |
| `<input type="text" />` | `<TextInput />` | Uses `onChangeText` (gives the string directly) |
| `<button>` | `<Button>` / `<Pressable>` | `Pressable` is the flexible option |
| `<a href>` | `<Link>` (Expo Router) / `Linking.openURL` | No anchor tags |
| `<ul>`, `<li>` | `<FlatList>` / `<ScrollView>` + `<View>` | `FlatList` virtualizes long lists |
| `<form>` | No equivalent | Manage form state yourself (React Hook Form works) |
| `<select>` | `@react-native-picker/picker` | Third-party or custom component |
| `<input type="checkbox">` | `<Switch>` / custom component | |
| `<video>`, `<audio>` | `expo-video`, `expo-audio` | Library needed |
| `<canvas>` | `react-native-skia` | Library needed |
| `<iframe>` | `react-native-webview` | Library needed |
| `<table>` | Custom `View` rows/columns | No table element |

#### Same Idea, Different Syntax

**Web (React)**

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div className="card">
      <h1>Count: {count}</h1>
      <input
        type="text"
        placeholder="Name"
        onChange={(e) => console.log(e.target.value)}
      />
      <button onClick={() => setCount(count + 1)}>Add</button>
    </div>
  );
}
```

```css
.card { padding: 16px; background: white; border-radius: 12px; }
```

**React Native**

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <View style={styles.card}>
      <Text style={styles.title}>Count: {count}</Text>
      <TextInput
        placeholder="Name"
        onChangeText={(text) => console.log(text)}
      />
      <Pressable onPress={() => setCount(count + 1)}>
        <Text>Add</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  card: { padding: 16, backgroundColor: "white", borderRadius: 12 },
  title: { fontSize: 24, fontWeight: "bold" },
});
```

#### Styling Differences

| Aspect | React (Web) | React Native |
|---|---|---|
| Property names | `background-color` (CSS) or `backgroundColor` (inline) | `backgroundColor` only |
| Values | `"16px"`, `"1rem"` | `16` |
| Shadows | `box-shadow` | `shadowColor`, `shadowOffset`, `shadowOpacity`, `shadowRadius` (iOS), `elevation` (Android) |
| Text color / font | Inherited from parent elements | **Not inherited** from `View`; set on `Text` (nested `Text` does inherit) |
| Selectors, pseudo-classes | `:hover`, `:focus`, `::before`, media queries | Not available; use state, `Pressable` `pressed`, and `useWindowDimensions` |
| Cascade / inheritance | Yes | No (styles apply only to the element they're set on) |
| Responsive design | Media queries | `useWindowDimensions`, `Platform`, flex, percentages |
| Animations | CSS transitions / keyframes | `Animated` API, Reanimated |

#### When to Choose Which

| Choose **React (Web)** when... | Choose **React Native** when... |
|---|---|
| You are building a website or web app | You are building a mobile app for iOS and Android |
| SEO and shareable URLs matter | You need camera, GPS, push notifications, or biometrics |
| You want instant deployment with no app store review | You want to be on the App Store / Google Play |
| Your team is strong in HTML and CSS | You want one codebase for both mobile platforms |
| You need complex page layouts (CSS Grid, tables) | You want a native look, feel, and gestures |

#### What You Can Reuse Between Them

| Reusable | Not directly reusable |
|---|---|
| Hooks (`useState`, `useEffect`, custom hooks) | UI components (`div` vs `View`) |
| Business logic, utilities, and API calls | Styling (CSS vs `StyleSheet`) |
| State management (Redux, Zustand, Context) | Navigation setup |
| TypeScript types | Platform-specific libraries |
| Data fetching (TanStack Query) | |

> **Tip:** With **Expo**, you can run the same React Native code on the web too (via React Native Web), and with tools like Solito or Expo Router you can share much of a codebase across web and mobile.

---

## 2. Setup & Running Your First App

### Step 1: Install prerequisites

- **Node.js** (LTS) from nodejs.org
- A code editor (VS Code)
- The **Expo Go** app on your phone (App Store / Google Play), or an emulator:
  - Android: Android Studio emulator
  - iOS (macOS only): Xcode simulator

### Step 2: Create a project

```bash
npx create-expo-app@latest my-app
cd my-app
```

### Step 3: Start the dev server

```bash
npx expo start
```

### Step 4: Open the app

- Scan the QR code with **Expo Go** (Android) or the Camera app (iOS).
- Press `a` for the Android emulator, `i` for the iOS simulator, `w` for web.

### Step 5: Edit and see changes instantly

Edit a file and save. **Fast Refresh** updates the app without losing state.

### Useful commands

```bash
npx expo start -c            # clear cache
npx expo install <package>   # install a package compatible with your Expo version
npx expo-doctor              # check project health
npm run reset-project        # (in the default template) start from a blank app
```

---

## 3. Project Structure

A typical Expo (Expo Router) project:

```
my-app/
├── app/                 # Screens & routes (file-based routing)
│   ├── _layout.tsx      # Root layout
│   ├── index.tsx        # Home screen ("/")
│   └── about.tsx        # About screen ("/about")
├── assets/              # Images, fonts
├── components/          # Reusable components
├── hooks/               # Custom hooks
├── constants/           # Colors, config
├── app.json             # Expo config (name, icon, permissions)
├── package.json         # Dependencies & scripts
└── tsconfig.json        # TypeScript config
```

> Your template may differ slightly. The ideas are the same.

---

## 4. JSX Basics

JSX looks like HTML but is JavaScript. Every component returns JSX.

```jsx
import { View, Text } from "react-native";

export default function App() {
  const name = "Ana";

  return (
    <View>
      <Text>Hello, {name}!</Text>
      <Text>2 + 2 = {2 + 2}</Text>
    </View>
  );
}
```

Rules:

1. **Return one root element** (wrap in `<View>` or a fragment `<>...</>`).
2. **All tags must close**: `<Image />`, not `<Image>`.
3. **Use `{}`** to run JavaScript inside JSX.
4. **Use camelCase** for props: `onPress`, `numberOfLines`.
5. **All text must be inside `<Text>`**. Raw text outside `<Text>` crashes the app.

```jsx
// Fragment (no extra wrapper view)
return (
  <>
    <Text>One</Text>
    <Text>Two</Text>
  </>
);
```

---

## 5. Core Components

### `View`: the container (like a `div`)

```jsx
<View style={{ padding: 16 }}>
  <Text>Inside a view</Text>
</View>
```

### `Text`: all text

```jsx
<Text style={{ fontSize: 20, fontWeight: "bold" }}>Big bold text</Text>
<Text numberOfLines={2} ellipsizeMode="tail">
  Long text that will be cut after two lines with an ellipsis...
</Text>

{/* Nested text inherits styles */}
<Text>
  Hello <Text style={{ color: "red" }}>World</Text>
</Text>
```

### `Image`

```jsx
import { Image } from "react-native";

// Local image
<Image source={require("../assets/logo.png")} style={{ width: 100, height: 100 }} />

// Remote image (width & height are required!)
<Image
  source={{ uri: "https://picsum.photos/200" }}
  style={{ width: 200, height: 200, borderRadius: 100 }}
  resizeMode="cover"
/>
```

### `TextInput`

```jsx
<TextInput
  placeholder="Enter your name"
  value={name}
  onChangeText={setName}
  keyboardType="default"
  autoCapitalize="none"
  secureTextEntry={false}
/>
```

### `Button`, `Pressable`, `TouchableOpacity`

```jsx
import { Button, Pressable, TouchableOpacity, Text } from "react-native";

<Button title="Press me" onPress={() => alert("Pressed")} color="#841584" />

<Pressable
  onPress={() => console.log("press")}
  onLongPress={() => console.log("long press")}
  style={({ pressed }) => [{ opacity: pressed ? 0.6 : 1 }]}
>
  <Text>Custom button</Text>
</Pressable>

<TouchableOpacity onPress={() => {}} activeOpacity={0.7}>
  <Text>Fades on press</Text>
</TouchableOpacity>
```

> `Pressable` is the modern, flexible choice.

### `ScrollView`

```jsx
<ScrollView contentContainerStyle={{ padding: 16 }}>
  <Text>Item 1</Text>
  <Text>Item 2</Text>
  {/* ... */}
</ScrollView>
```

### `Switch`, `ActivityIndicator`, `Modal`, `Alert`

```jsx
<Switch value={enabled} onValueChange={setEnabled} />

<ActivityIndicator size="large" color="#0000ff" />

<Modal visible={visible} animationType="slide" transparent onRequestClose={close}>
  <View style={{ flex: 1, justifyContent: "center", alignItems: "center" }}>
    <Text>I'm a modal</Text>
    <Button title="Close" onPress={close} />
  </View>
</Modal>
```

```jsx
import { Alert } from "react-native";

Alert.alert("Delete?", "This cannot be undone.", [
  { text: "Cancel", style: "cancel" },
  { text: "Delete", style: "destructive", onPress: () => console.log("deleted") },
]);
```

### `SafeAreaView`, `KeyboardAvoidingView`, `StatusBar`, `RefreshControl`

Covered in later sections.

---

## 6. Styling

React Native uses JavaScript objects with **camelCase** properties (no CSS files, no units, numbers are density-independent pixels).

### `StyleSheet.create`

```jsx
import { StyleSheet, View, Text } from "react-native";

export default function Card() {
  return (
    <View style={styles.card}>
      <Text style={styles.title}>Card Title</Text>
      <Text style={styles.body}>Some description.</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: "#fff",
    padding: 16,
    borderRadius: 12,
    margin: 12,
    // iOS shadow
    shadowColor: "#000",
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.15,
    shadowRadius: 4,
    // Android shadow
    elevation: 4,
  },
  title: { fontSize: 20, fontWeight: "700", marginBottom: 4 },
  body: { fontSize: 14, color: "#555", lineHeight: 20 },
});
```

### Combining styles (array syntax)

```jsx
<View style={[styles.box, isActive && styles.active, { marginTop: 10 }]} />
```

Later styles override earlier ones. `false`/`null` entries are ignored.

### Common style properties

| Category | Properties |
|---|---|
| Size | `width`, `height`, `minWidth`, `maxHeight`, `aspectRatio` |
| Spacing | `margin`, `marginHorizontal`, `marginVertical`, `padding`, `paddingTop`, `gap` |
| Color | `backgroundColor`, `color` (Text only), `opacity` |
| Border | `borderWidth`, `borderColor`, `borderRadius`, `borderBottomWidth` |
| Text | `fontSize`, `fontWeight`, `fontFamily`, `textAlign`, `lineHeight`, `letterSpacing`, `textDecorationLine` |
| Position | `position` (`relative`/`absolute`), `top`, `left`, `right`, `bottom`, `zIndex` |
| Transform | `transform: [{ rotate: "45deg" }, { scale: 1.2 }, { translateX: 10 }]` |

### Notes

- Sizes can be numbers or percentages: `width: "50%"`.
- `color` applies only to `<Text>`; there is no style inheritance from `View` to `Text`.
- `overflow` defaults to `visible` on Android and iOS depending on version; set it explicitly when clipping.
- `StyleSheet.absoluteFillObject` fills the parent:

```jsx
<View style={StyleSheet.absoluteFill} />
```

### Dark mode

```jsx
import { useColorScheme } from "react-native";

function Screen() {
  const scheme = useColorScheme(); // "light" | "dark" | null
  const isDark = scheme === "dark";
  return (
    <View style={{ flex: 1, backgroundColor: isDark ? "#000" : "#fff" }}>
      <Text style={{ color: isDark ? "#fff" : "#000" }}>Hello</Text>
    </View>
  );
}
```

---

## 7. Layout with Flexbox

All `View`s use Flexbox. **The default direction is `column`** (top to bottom), unlike the web.

### `flex`

```jsx
<View style={{ flex: 1 }}>                    {/* fills the screen */}
  <View style={{ flex: 1, backgroundColor: "red" }} />    {/* 1/6 */}
  <View style={{ flex: 2, backgroundColor: "green" }} />  {/* 2/6 */}
  <View style={{ flex: 3, backgroundColor: "blue" }} />   {/* 3/6 */}
</View>
```

### `flexDirection`

```jsx
<View style={{ flexDirection: "row" }}>   {/* left to right */}
  <Text>A</Text>
  <Text>B</Text>
</View>
```

Values: `column` (default), `row`, `column-reverse`, `row-reverse`.

### `justifyContent` (main axis)

`flex-start` | `center` | `flex-end` | `space-between` | `space-around` | `space-evenly`

### `alignItems` (cross axis)

`stretch` (default) | `flex-start` | `center` | `flex-end` | `baseline`

### Centering example

```jsx
<View style={{ flex: 1, justifyContent: "center", alignItems: "center" }}>
  <Text>I'm centered</Text>
</View>
```

### Other layout props

```jsx
<View style={{ flexDirection: "row", flexWrap: "wrap", gap: 8 }}>
  {/* items wrap onto new lines with 8px gaps */}
</View>

<Text style={{ alignSelf: "flex-end" }}>Overrides parent's alignItems</Text>
```

### Absolute positioning

```jsx
<View style={{ flex: 1 }}>
  <Text>Main content</Text>
  <View style={{ position: "absolute", bottom: 20, right: 20 }}>
    <Text>Floating button</Text>
  </View>
</View>
```

### Example: a row layout

```jsx
<View style={{ flexDirection: "row", alignItems: "center", padding: 12 }}>
  <Image source={{ uri: "https://picsum.photos/50" }} style={{ width: 50, height: 50, borderRadius: 25 }} />
  <View style={{ marginLeft: 12, flex: 1 }}>
    <Text style={{ fontWeight: "bold" }}>Ana Santos</Text>
    <Text>Software Engineer</Text>
  </View>
  <Text>›</Text>
</View>
```

---

## 8. Components & Props

Components are reusable building blocks. **Props** pass data from parent to child (read-only).

### Function component with props

```jsx
function Greeting({ name, age = 18 }) {
  return (
    <Text>
      Hello, {name}! You are {age}.
    </Text>
  );
}

<Greeting name="Ana" age={20} />
<Greeting name="Ben" />   {/* age defaults to 18 */}
```

### Passing children

```jsx
function Card({ title, children }) {
  return (
    <View style={styles.card}>
      <Text style={styles.title}>{title}</Text>
      {children}
    </View>
  );
}

<Card title="Profile">
  <Text>Any content goes here</Text>
  <Button title="Edit" onPress={() => {}} />
</Card>
```

### Passing functions (callbacks)

```jsx
function CounterButton({ label, onIncrement }) {
  return <Button title={label} onPress={onIncrement} />;
}

function Parent() {
  const [count, setCount] = useState(0);
  return (
    <View>
      <Text>{count}</Text>
      <CounterButton label="Add" onIncrement={() => setCount(count + 1)} />
    </View>
  );
}
```

### Reusable custom button

```jsx
function AppButton({ title, onPress, variant = "primary", disabled }) {
  return (
    <Pressable
      onPress={onPress}
      disabled={disabled}
      style={({ pressed }) => [
        styles.btn,
        variant === "secondary" && styles.secondary,
        disabled && styles.disabled,
        pressed && { opacity: 0.8 },
      ]}
    >
      <Text style={styles.btnText}>{title}</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  btn: { backgroundColor: "#2563eb", paddingVertical: 12, paddingHorizontal: 20, borderRadius: 8, alignItems: "center" },
  secondary: { backgroundColor: "#6b7280" },
  disabled: { opacity: 0.4 },
  btnText: { color: "#fff", fontWeight: "600" },
});
```

### Spreading props

```jsx
function MyInput(props) {
  return <TextInput style={styles.input} {...props} />;
}
```

---

## 9. State with `useState`

State is data that changes over time. When it changes, the component re-renders.

```jsx
import { useState } from "react";
import { View, Text, Button } from "react-native";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <View style={{ padding: 20 }}>
      <Text style={{ fontSize: 32 }}>{count}</Text>
      <Button title="+1" onPress={() => setCount(count + 1)} />
      <Button title="-1" onPress={() => setCount((prev) => prev - 1)} />
      <Button title="Reset" onPress={() => setCount(0)} />
    </View>
  );
}
```

### Rules for state

1. **Never mutate state directly.** Always use the setter.
2. Use the **functional form** when the new value depends on the old one: `setCount(prev => prev + 1)`.
3. State updates are **asynchronous/batched**.

### Objects and arrays in state (create new copies!)

```jsx
const [user, setUser] = useState({ name: "Ana", age: 20 });
setUser({ ...user, age: 21 });                       // update a field

const [items, setItems] = useState(["a", "b"]);
setItems([...items, "c"]);                           // add
setItems(items.filter((i) => i !== "a"));            // remove
setItems(items.map((i) => (i === "b" ? "B" : i)));   // update
```

### Toggle

```jsx
const [visible, setVisible] = useState(false);
<Button title="Toggle" onPress={() => setVisible((v) => !v)} />
{visible && <Text>Now you see me</Text>}
```

### `useReducer` for complex state

```jsx
import { useReducer } from "react";

function reducer(state, action) {
  switch (action.type) {
    case "add":
      return [...state, { id: Date.now(), text: action.text }];
    case "remove":
      return state.filter((t) => t.id !== action.id);
    default:
      return state;
  }
}

const [todos, dispatch] = useReducer(reducer, []);
dispatch({ type: "add", text: "Learn RN" });
dispatch({ type: "remove", id: 123 });
```

---

## 10. Handling User Input

### Controlled `TextInput`

```jsx
function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  const submit = () => {
    if (!email.includes("@")) return Alert.alert("Invalid email");
    console.log({ email, password });
  };

  return (
    <View style={{ padding: 20, gap: 12 }}>
      <TextInput
        style={styles.input}
        placeholder="Email"
        value={email}
        onChangeText={setEmail}
        keyboardType="email-address"
        autoCapitalize="none"
        autoComplete="email"
      />
      <TextInput
        style={styles.input}
        placeholder="Password"
        value={password}
        onChangeText={setPassword}
        secureTextEntry
        returnKeyType="done"
        onSubmitEditing={submit}
      />
      <Button title="Log in" onPress={submit} />
    </View>
  );
}

const styles = StyleSheet.create({
  input: { borderWidth: 1, borderColor: "#ccc", borderRadius: 8, padding: 12 },
});
```

### Useful `TextInput` props

| Prop | Purpose |
|---|---|
| `keyboardType` | `default`, `numeric`, `email-address`, `phone-pad`, `decimal-pad` |
| `autoCapitalize` | `none`, `sentences`, `words`, `characters` |
| `secureTextEntry` | Hide input (passwords) |
| `multiline` | Multi-line input |
| `maxLength` | Limit characters |
| `placeholderTextColor` | Placeholder color |
| `returnKeyType` | `done`, `next`, `search`, `send` |
| `onSubmitEditing` | Fires when the return key is pressed |
| `onFocus` / `onBlur` | Focus events |

### Focusing the next input

```jsx
const passwordRef = useRef(null);

<TextInput returnKeyType="next" onSubmitEditing={() => passwordRef.current?.focus()} />
<TextInput ref={passwordRef} secureTextEntry />
```

### Dismiss keyboard on tap outside

```jsx
import { Keyboard, TouchableWithoutFeedback } from "react-native";

<TouchableWithoutFeedback onPress={Keyboard.dismiss}>
  <View style={{ flex: 1 }}>{/* form */}</View>
</TouchableWithoutFeedback>
```

---

## 11. Lists: `FlatList`, `SectionList`, `ScrollView`

Use **`FlatList`** for long lists. It renders only what's visible (virtualization).

### `FlatList`

```jsx
const DATA = [
  { id: "1", title: "First" },
  { id: "2", title: "Second" },
  { id: "3", title: "Third" },
];

<FlatList
  data={DATA}
  keyExtractor={(item) => item.id}
  renderItem={({ item, index }) => (
    <View style={styles.row}>
      <Text>{index + 1}. {item.title}</Text>
    </View>
  )}
  ItemSeparatorComponent={() => <View style={{ height: 1, backgroundColor: "#eee" }} />}
  ListHeaderComponent={<Text style={styles.header}>My List</Text>}
  ListFooterComponent={<Text>End of list</Text>}
  ListEmptyComponent={<Text>Nothing here yet</Text>}
  onEndReached={() => console.log("load more")}
  onEndReachedThreshold={0.5}
  showsVerticalScrollIndicator={false}
/>
```

### Pull to refresh

```jsx
const [refreshing, setRefreshing] = useState(false);

const onRefresh = async () => {
  setRefreshing(true);
  await reload();
  setRefreshing(false);
};

<FlatList data={data} renderItem={renderItem} refreshing={refreshing} onRefresh={onRefresh} />
```

### Grid (multiple columns)

```jsx
<FlatList data={data} numColumns={2} keyExtractor={(i) => i.id} renderItem={...} />
```

### Horizontal list

```jsx
<FlatList horizontal data={data} renderItem={...} showsHorizontalScrollIndicator={false} />
```

### `SectionList`

```jsx
const SECTIONS = [
  { title: "Fruits", data: ["Apple", "Banana"] },
  { title: "Veggies", data: ["Carrot", "Pea"] },
];

<SectionList
  sections={SECTIONS}
  keyExtractor={(item, i) => item + i}
  renderItem={({ item }) => <Text>{item}</Text>}
  renderSectionHeader={({ section }) => <Text style={styles.header}>{section.title}</Text>}
/>
```

### `ScrollView` vs `FlatList`

| | `ScrollView` | `FlatList` |
|---|---|---|
| Renders | Everything at once | Only visible items |
| Best for | Small, fixed content | Long or dynamic lists |

> Don't nest a vertical `FlatList` inside a vertical `ScrollView`.

---

## 12. Hooks: `useEffect`, `useRef`, `useMemo`, `useCallback`

### `useEffect`: side effects (fetching, timers, subscriptions)

```jsx
import { useEffect, useState } from "react";

// Runs once after the first render
useEffect(() => {
  console.log("Mounted");
}, []);

// Runs when `userId` changes
useEffect(() => {
  loadUser(userId);
}, [userId]);

// Runs after every render (rarely needed)
useEffect(() => {
  console.log("rendered");
});

// Cleanup on unmount or before re-running
useEffect(() => {
  const id = setInterval(() => console.log("tick"), 1000);
  return () => clearInterval(id);
}, []);
```

### Timer example

```jsx
function Stopwatch() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const id = setInterval(() => setSeconds((s) => s + 1), 1000);
    return () => clearInterval(id);
  }, []);

  return <Text>{seconds}s</Text>;
}
```

### `useRef`: values that persist without re-rendering, and references to elements

```jsx
const inputRef = useRef(null);
<TextInput ref={inputRef} />
<Button title="Focus" onPress={() => inputRef.current?.focus()} />

const renderCount = useRef(0);
renderCount.current += 1;
```

### `useMemo`: cache an expensive calculation

```jsx
const total = useMemo(() => items.reduce((sum, i) => sum + i.price, 0), [items]);
```

### `useCallback`: keep a stable function reference

```jsx
const handlePress = useCallback((id) => {
  setSelected(id);
}, []);
```

### `useFocusEffect` (navigation): run when a screen is focused

```jsx
import { useFocusEffect } from "expo-router"; // or "@react-navigation/native"
import { useCallback } from "react";

useFocusEffect(
  useCallback(() => {
    refetch();
    return () => cleanup();
  }, [])
);
```

### Rules of Hooks

1. Only call hooks at the **top level** (not in loops, conditions, or nested functions).
2. Only call hooks from **function components or custom hooks**.

---

## 13. Conditional Rendering

```jsx
// && operator
{isLoggedIn && <Text>Welcome back!</Text>}

// Ternary
{isLoading ? <ActivityIndicator /> : <Text>Done</Text>}

// Early return
function Profile({ user }) {
  if (!user) return <Text>Please log in</Text>;
  return <Text>Hello, {user.name}</Text>;
}

// Careful with numbers: 0 && ... renders "0"
{items.length > 0 && <Text>{items.length} items</Text>}   // good
{items.length && <Text>...</Text>}                          // bad: shows 0
```

### Loading / error / data pattern

```jsx
if (loading) return <ActivityIndicator size="large" />;
if (error) return <Text style={{ color: "red" }}>{error}</Text>;
return <FlatList data={data} renderItem={renderItem} />;
```

---

## 14. Navigation (Expo Router)

Expo Router uses **file-based routing**: files inside `app/` become screens.

### Basic structure

```
app/
├── _layout.tsx        # Root layout (a Stack)
├── index.tsx          # "/"
├── about.tsx          # "/about"
└── user/
    └── [id].tsx       # "/user/123" (dynamic route)
```

### Root layout with a Stack

```jsx
// app/_layout.tsx
import { Stack } from "expo-router";

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="index" options={{ title: "Home" }} />
      <Stack.Screen name="about" options={{ title: "About" }} />
    </Stack>
  );
}
```

### Navigating

```jsx
// app/index.tsx
import { Link, useRouter } from "expo-router";

export default function Home() {
  const router = useRouter();

  return (
    <View style={{ padding: 20 }}>
      <Link href="/about">Go to About</Link>

      <Button title="Push" onPress={() => router.push("/about")} />
      <Button title="Replace" onPress={() => router.replace("/about")} />
      <Button title="Back" onPress={() => router.back()} />
      <Button title="User 42" onPress={() => router.push("/user/42")} />
      <Button
        title="With query"
        onPress={() => router.push({ pathname: "/user/[id]", params: { id: "7", tab: "posts" } })}
      />
    </View>
  );
}
```

### Reading route params

```jsx
// app/user/[id].tsx
import { useLocalSearchParams } from "expo-router";

export default function User() {
  const { id, tab } = useLocalSearchParams();
  return <Text>User {id}, tab: {tab}</Text>;
}
```

### Tabs

```
app/
├── _layout.tsx
└── (tabs)/
    ├── _layout.tsx
    ├── index.tsx
    └── settings.tsx
```

```jsx
// app/(tabs)/_layout.tsx
import { Tabs } from "expo-router";
import { Ionicons } from "@expo/vector-icons";

export default function TabLayout() {
  return (
    <Tabs screenOptions={{ tabBarActiveTintColor: "#2563eb" }}>
      <Tabs.Screen
        name="index"
        options={{
          title: "Home",
          tabBarIcon: ({ color, size }) => <Ionicons name="home" color={color} size={size} />,
        }}
      />
      <Tabs.Screen
        name="settings"
        options={{
          title: "Settings",
          tabBarIcon: ({ color, size }) => <Ionicons name="settings" color={color} size={size} />,
        }}
      />
    </Tabs>
  );
}
```

### Set screen options from inside a screen

```jsx
import { Stack } from "expo-router";

<Stack.Screen options={{ title: "Profile", headerRight: () => <Button title="Edit" onPress={...} /> }} />
```

### Route groups & auth redirect

- `(group)` folders organize routes without changing the URL.
- Redirect when not logged in:

```jsx
import { Redirect } from "expo-router";

export default function Protected() {
  const { user } = useAuth();
  if (!user) return <Redirect href="/login" />;
  return <Dashboard />;
}
```

---

## 15. Navigation (React Navigation alternative)

If you use a bare React Native project (or prefer it), use **React Navigation**.

```bash
npm install @react-navigation/native @react-navigation/native-stack
npx expo install react-native-screens react-native-safe-area-context
```

```jsx
import { NavigationContainer } from "@react-navigation/native";
import { createNativeStackNavigator } from "@react-navigation/native-stack";

const Stack = createNativeStackNavigator();

function HomeScreen({ navigation }) {
  return (
    <View>
      <Text>Home</Text>
      <Button title="Details" onPress={() => navigation.navigate("Details", { id: 42 })} />
    </View>
  );
}

function DetailsScreen({ route, navigation }) {
  const { id } = route.params;
  return (
    <View>
      <Text>Details {id}</Text>
      <Button title="Back" onPress={() => navigation.goBack()} />
    </View>
  );
}

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator initialRouteName="Home">
        <Stack.Screen name="Home" component={HomeScreen} />
        <Stack.Screen name="Details" component={DetailsScreen} options={{ title: "Details" }} />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

Other navigators: Bottom Tabs (`@react-navigation/bottom-tabs`), Drawer (`@react-navigation/drawer`).

---

## 16. Fetching Data & APIs

### Basic fetch with loading and error states

```jsx
import { useEffect, useState } from "react";
import { View, Text, FlatList, ActivityIndicator } from "react-native";

export default function Posts() {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let cancelled = false;

    async function load() {
      try {
        const res = await fetch("https://jsonplaceholder.typicode.com/posts?_limit=10");
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const json = await res.json();
        if (!cancelled) setPosts(json);
      } catch (e) {
        if (!cancelled) setError(e.message);
      } finally {
        if (!cancelled) setLoading(false);
      }
    }

    load();
    return () => { cancelled = true; };
  }, []);

  if (loading) return <ActivityIndicator size="large" style={{ flex: 1 }} />;
  if (error) return <Text>Error: {error}</Text>;

  return (
    <FlatList
      data={posts}
      keyExtractor={(p) => String(p.id)}
      renderItem={({ item }) => (
        <View style={{ padding: 12 }}>
          <Text style={{ fontWeight: "bold" }}>{item.title}</Text>
          <Text>{item.body}</Text>
        </View>
      )}
    />
  );
}
```

### POST request

```jsx
async function createPost(title, body) {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title, body, userId: 1 }),
  });
  return res.json();
}
```

### Tips

- Use **TanStack Query (React Query)** for caching, retries, and refetching:

```bash
npm install @tanstack/react-query
```

```jsx
const { data, isLoading, error, refetch } = useQuery({
  queryKey: ["posts"],
  queryFn: () => fetch(URL).then((r) => r.json()),
});
```

- **Android emulator** reaches your computer's localhost at `http://10.0.2.2:PORT`. A physical phone needs your computer's LAN IP.
- Use **HTTPS** in production. Plain HTTP is blocked by default on iOS and newer Android.
- Never put secret API keys in your app; the bundle can be inspected.

---

## 17. Local Storage (AsyncStorage)

```bash
npx expo install @react-native-async-storage/async-storage
```

```jsx
import AsyncStorage from "@react-native-async-storage/async-storage";

// Save
await AsyncStorage.setItem("username", "Ana");
await AsyncStorage.setItem("settings", JSON.stringify({ theme: "dark" }));

// Read
const name = await AsyncStorage.getItem("username");          // string | null
const settings = JSON.parse((await AsyncStorage.getItem("settings")) ?? "{}");

// Remove
await AsyncStorage.removeItem("username");
await AsyncStorage.clear();
```

### Persisting state with a hook

```jsx
function usePersistedState(key, initial) {
  const [value, setValue] = useState(initial);
  const [loaded, setLoaded] = useState(false);

  useEffect(() => {
    AsyncStorage.getItem(key).then((raw) => {
      if (raw !== null) setValue(JSON.parse(raw));
      setLoaded(true);
    });
  }, [key]);

  useEffect(() => {
    if (loaded) AsyncStorage.setItem(key, JSON.stringify(value));
  }, [key, value, loaded]);

  return [value, setValue, loaded];
}
```

### Other storage options

| Need | Use |
|---|---|
| Small key-value data | AsyncStorage |
| Sensitive data (tokens) | `expo-secure-store` |
| Relational data | `expo-sqlite` |
| Fast key-value | `react-native-mmkv` |

---

## 18. Context API (Global State)

Share state across many components without passing props through every level.

```jsx
// context/ThemeContext.jsx
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext(null);

export function ThemeProvider({ children }) {
  const [dark, setDark] = useState(false);
  const toggle = () => setDark((d) => !d);

  return (
    <ThemeContext.Provider value={{ dark, toggle }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error("useTheme must be used inside ThemeProvider");
  return ctx;
}
```

```jsx
// app/_layout.jsx
export default function RootLayout() {
  return (
    <ThemeProvider>
      <Stack />
    </ThemeProvider>
  );
}

// any component
function Header() {
  const { dark, toggle } = useTheme();
  return (
    <View style={{ backgroundColor: dark ? "#111" : "#fff" }}>
      <Button title="Toggle theme" onPress={toggle} />
    </View>
  );
}
```

### Alternatives for bigger apps

- **Zustand** (simple and popular)
- **Redux Toolkit**
- **Jotai**

```jsx
// Zustand example
import { create } from "zustand";

const useStore = create((set) => ({
  count: 0,
  inc: () => set((s) => ({ count: s.count + 1 })),
}));

const count = useStore((s) => s.count);
const inc = useStore((s) => s.inc);
```

---

## 19. Custom Hooks

A custom hook is a function starting with `use` that reuses stateful logic.

```jsx
function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue((v) => !v), []);
  return [value, toggle];
}

const [open, toggleOpen] = useToggle();
```

```jsx
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let cancelled = false;
    setLoading(true);
    fetch(url)
      .then((r) => (r.ok ? r.json() : Promise.reject(new Error(`HTTP ${r.status}`))))
      .then((json) => !cancelled && setData(json))
      .catch((e) => !cancelled && setError(e.message))
      .finally(() => !cancelled && setLoading(false));
    return () => { cancelled = true; };
  }, [url]);

  return { data, loading, error };
}

const { data, loading, error } = useFetch("https://jsonplaceholder.typicode.com/users");
```

```jsx
function useDebounce(value, delay = 500) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);
  return debounced;
}
```

---

## 20. Platform-Specific Code

```jsx
import { Platform, StyleSheet } from "react-native";

Platform.OS;        // "ios" | "android" | "web"
Platform.Version;

const styles = StyleSheet.create({
  box: {
    padding: Platform.OS === "ios" ? 20 : 10,
    ...Platform.select({
      ios: { shadowColor: "#000", shadowOpacity: 0.2, shadowRadius: 4 },
      android: { elevation: 4 },
      default: {},
    }),
  },
});
```

### Platform-specific files

```
Button.ios.js
Button.android.js
```

```jsx
import Button from "./Button";   // RN picks the right file automatically
```

---

## 21. Responsive Design & Dimensions

```jsx
import { Dimensions, useWindowDimensions, PixelRatio } from "react-native";

// Static (doesn't update on rotation)
const { width, height } = Dimensions.get("window");

// Hook (updates on rotation / resize)
function Responsive() {
  const { width, height } = useWindowDimensions();
  const isTablet = width >= 768;
  const isLandscape = width > height;

  return (
    <View style={{ flexDirection: isTablet ? "row" : "column" }}>
      <Text>{width} x {height}</Text>
    </View>
  );
}
```

### Tips

- Prefer **flex** and **percentages** over fixed sizes.
- Use `aspectRatio` for images and cards:

```jsx
<Image source={...} style={{ width: "100%", aspectRatio: 16 / 9 }} />
```

- Use `maxWidth` to keep content readable on tablets.
- Test on small phones, large phones, and tablets.

---

## 22. Images, Icons & Fonts

### Icons (`@expo/vector-icons` is included in Expo)

```jsx
import { Ionicons, MaterialIcons, FontAwesome } from "@expo/vector-icons";

<Ionicons name="heart" size={24} color="red" />
<MaterialIcons name="home" size={30} color="#333" />
```

Browse icons at icons.expo.fyi.

### Custom fonts

```bash
npx expo install expo-font expo-splash-screen
```

```jsx
import { useFonts } from "expo-font";
import * as SplashScreen from "expo-splash-screen";
import { useEffect } from "react";

SplashScreen.preventAutoHideAsync();

export default function RootLayout() {
  const [loaded] = useFonts({
    Inter: require("../assets/fonts/Inter-Regular.ttf"),
    InterBold: require("../assets/fonts/Inter-Bold.ttf"),
  });

  useEffect(() => {
    if (loaded) SplashScreen.hideAsync();
  }, [loaded]);

  if (!loaded) return null;
  return <Stack />;
}

// Use it
<Text style={{ fontFamily: "InterBold" }}>Custom font</Text>
```

### `expo-image` (faster, with caching and placeholders)

```bash
npx expo install expo-image
```

```jsx
import { Image } from "expo-image";

<Image
  source="https://picsum.photos/300"
  style={{ width: 300, height: 300 }}
  contentFit="cover"
  transition={300}
  placeholder={{ blurhash: "L6PZfSi_.AyE_3t7t7R**0o#DgR4" }}
/>
```

### Background images

```jsx
<ImageBackground source={require("../assets/bg.png")} style={{ flex: 1 }} resizeMode="cover">
  <Text>On top of the image</Text>
</ImageBackground>
```

---

## 23. Keyboard, Safe Areas & Status Bar

### Safe areas (avoid notches and home indicators)

```bash
npx expo install react-native-safe-area-context
```

```jsx
import { SafeAreaProvider, SafeAreaView, useSafeAreaInsets } from "react-native-safe-area-context";

<SafeAreaProvider>
  <SafeAreaView style={{ flex: 1 }}>
    <Text>Safe content</Text>
  </SafeAreaView>
</SafeAreaProvider>

// Or use insets for fine control
const insets = useSafeAreaInsets();
<View style={{ paddingTop: insets.top, paddingBottom: insets.bottom }} />
```

### Keyboard avoiding

```jsx
import { KeyboardAvoidingView, Platform } from "react-native";

<KeyboardAvoidingView
  style={{ flex: 1 }}
  behavior={Platform.OS === "ios" ? "padding" : undefined}
  keyboardVerticalOffset={Platform.OS === "ios" ? 64 : 0}
>
  <ScrollView keyboardShouldPersistTaps="handled">{/* form fields */}</ScrollView>
</KeyboardAvoidingView>
```

### Status bar

```jsx
import { StatusBar } from "expo-status-bar";

<StatusBar style="auto" />   {/* "light" | "dark" | "auto" */}
```

### Keyboard events

```jsx
useEffect(() => {
  const show = Keyboard.addListener("keyboardDidShow", (e) => console.log(e.endCoordinates.height));
  const hide = Keyboard.addListener("keyboardDidHide", () => console.log("hidden"));
  return () => { show.remove(); hide.remove(); };
}, []);
```

---

## 24. Animations

### Built-in `Animated` API

```jsx
import { Animated, Easing } from "react-native";
import { useRef, useEffect } from "react";

function FadeIn({ children }) {
  const opacity = useRef(new Animated.Value(0)).current;

  useEffect(() => {
    Animated.timing(opacity, {
      toValue: 1,
      duration: 600,
      easing: Easing.out(Easing.ease),
      useNativeDriver: true,   // runs on the native thread (smoother)
    }).start();
  }, []);

  return <Animated.View style={{ opacity }}>{children}</Animated.View>;
}
```

### Spring and movement

```jsx
const translateY = useRef(new Animated.Value(100)).current;

Animated.spring(translateY, { toValue: 0, friction: 5, useNativeDriver: true }).start();

<Animated.View style={{ transform: [{ translateY }] }} />
```

### Sequences and parallel

```jsx
Animated.sequence([
  Animated.timing(a, { toValue: 1, duration: 300, useNativeDriver: true }),
  Animated.timing(b, { toValue: 1, duration: 300, useNativeDriver: true }),
]).start();

Animated.parallel([animA, animB]).start();
Animated.loop(animation).start();
```

### Interpolation

```jsx
const rotate = progress.interpolate({
  inputRange: [0, 1],
  outputRange: ["0deg", "360deg"],
});
<Animated.View style={{ transform: [{ rotate }] }} />
```

### `LayoutAnimation` (animate layout changes)

```jsx
import { LayoutAnimation, UIManager, Platform } from "react-native";

if (Platform.OS === "android") UIManager.setLayoutAnimationEnabledExperimental?.(true);

const toggle = () => {
  LayoutAnimation.configureNext(LayoutAnimation.Presets.easeInEaseOut);
  setExpanded((e) => !e);
};
```

### React Native Reanimated (recommended for advanced animations)

```bash
npx expo install react-native-reanimated
```

```jsx
import Animated, { useSharedValue, useAnimatedStyle, withSpring, withTiming } from "react-native-reanimated";

function Box() {
  const scale = useSharedValue(1);
  const style = useAnimatedStyle(() => ({ transform: [{ scale: scale.value }] }));

  return (
    <Pressable onPress={() => (scale.value = withSpring(scale.value === 1 ? 1.5 : 1))}>
      <Animated.View style={[{ width: 100, height: 100, backgroundColor: "tomato" }, style]} />
    </Pressable>
  );
}
```

---

## 25. Gestures & Touch Feedback

### Touchables overview

| Component | Feedback |
|---|---|
| `Pressable` | Fully customizable (recommended) |
| `TouchableOpacity` | Fades |
| `TouchableHighlight` | Background highlight |
| `TouchableWithoutFeedback` | None |

### `Pressable` events

```jsx
<Pressable
  onPressIn={() => console.log("down")}
  onPressOut={() => console.log("up")}
  onPress={() => console.log("tap")}
  onLongPress={() => console.log("hold")}
  delayLongPress={500}
  hitSlop={10}                 // enlarge touch area
  android_ripple={{ color: "#ddd" }}
>
  <Text>Tap me</Text>
</Pressable>
```

### Gesture Handler (swipe, pan, pinch)

```bash
npx expo install react-native-gesture-handler
```

```jsx
import { Gesture, GestureDetector, GestureHandlerRootView } from "react-native-gesture-handler";
import Animated, { useSharedValue, useAnimatedStyle } from "react-native-reanimated";

function Draggable() {
  const x = useSharedValue(0);
  const y = useSharedValue(0);

  const pan = Gesture.Pan().onChange((e) => {
    x.value += e.changeX;
    y.value += e.changeY;
  });

  const style = useAnimatedStyle(() => ({
    transform: [{ translateX: x.value }, { translateY: y.value }],
  }));

  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      <GestureDetector gesture={pan}>
        <Animated.View style={[{ width: 80, height: 80, backgroundColor: "dodgerblue" }, style]} />
      </GestureDetector>
    </GestureHandlerRootView>
  );
}
```

---

## 26. Native Device Features (Expo APIs)

Install with `npx expo install <package>`.

### Camera & image picker

```jsx
import * as ImagePicker from "expo-image-picker";

async function pickImage() {
  const { status } = await ImagePicker.requestMediaLibraryPermissionsAsync();
  if (status !== "granted") return Alert.alert("Permission needed");

  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: ["images"],
    allowsEditing: true,
    quality: 0.8,
  });

  if (!result.canceled) setUri(result.assets[0].uri);
}

async function takePhoto() {
  const { status } = await ImagePicker.requestCameraPermissionsAsync();
  if (status !== "granted") return;
  const result = await ImagePicker.launchCameraAsync({ quality: 0.8 });
  if (!result.canceled) setUri(result.assets[0].uri);
}
```

### Location

```jsx
import * as Location from "expo-location";

async function getLocation() {
  const { status } = await Location.requestForegroundPermissionsAsync();
  if (status !== "granted") return;
  const loc = await Location.getCurrentPositionAsync({});
  console.log(loc.coords.latitude, loc.coords.longitude);
}
```

### Notifications, haptics, clipboard, sharing, linking

```jsx
import * as Haptics from "expo-haptics";
Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Medium);

import * as Clipboard from "expo-clipboard";
await Clipboard.setStringAsync("copied text");

import { Share, Linking } from "react-native";
Share.share({ message: "Check out this app!" });
Linking.openURL("https://expo.dev");
Linking.openURL("tel:+639171234567");
Linking.openURL("mailto:hello@example.com");
```

### Other useful Expo modules

| Module | Purpose |
|---|---|
| `expo-camera` | Live camera view, barcode scanning |
| `expo-notifications` | Local and push notifications |
| `expo-file-system` | Read and write files |
| `expo-av` / `expo-audio` / `expo-video` | Audio and video playback |
| `expo-sensors` | Accelerometer, gyroscope, pedometer |
| `expo-local-authentication` | Face ID / fingerprint |
| `expo-secure-store` | Encrypted key-value storage |
| `expo-constants`, `expo-device` | App and device info |
| `expo-linking` | Deep links |

### Permissions in `app.json`

```json
{
  "expo": {
    "ios": {
      "infoPlist": { "NSCameraUsageDescription": "We need your camera to take photos." }
    },
    "android": { "permissions": ["CAMERA"] }
  }
}
```

---

## 27. Using TypeScript

Expo templates support TypeScript out of the box (`.tsx` files).

### Typed props

```tsx
import { View, Text, Pressable, StyleProp, ViewStyle } from "react-native";

type ButtonProps = {
  title: string;
  onPress: () => void;
  disabled?: boolean;
  style?: StyleProp<ViewStyle>;
};

export function AppButton({ title, onPress, disabled = false, style }: ButtonProps) {
  return (
    <Pressable onPress={onPress} disabled={disabled} style={style}>
      <Text>{title}</Text>
    </Pressable>
  );
}
```

### Typed state

```tsx
type Todo = { id: number; text: string; done: boolean };

const [todos, setTodos] = useState<Todo[]>([]);
const [user, setUser] = useState<{ name: string } | null>(null);
```

### Children and events

```tsx
import { ReactNode } from "react";
import { NativeSyntheticEvent, TextInputChangeEventData } from "react-native";

type CardProps = { children: ReactNode };

const onChange = (e: NativeSyntheticEvent<TextInputChangeEventData>) => {
  console.log(e.nativeEvent.text);
};
```

### Typed refs

```tsx
const inputRef = useRef<TextInput>(null);
```

### Typed navigation params (React Navigation)

```tsx
type RootStackParamList = {
  Home: undefined;
  Details: { id: number };
};

import { NativeStackScreenProps } from "@react-navigation/native-stack";
type DetailsProps = NativeStackScreenProps<RootStackParamList, "Details">;
```

---

## 28. Debugging

### Console logging

```jsx
console.log("value:", value);
console.warn("careful");
console.error("broken");
```

Logs appear in the terminal running `expo start`.

### Dev menu

- Shake the device, or press `m` in the terminal, or `Cmd+D` (iOS simulator) / `Cmd+M` / `Ctrl+M` (Android emulator).
- Options: Reload, Element Inspector, Performance Monitor, Open DevTools.

### React Native DevTools

Press `j` in the terminal to open DevTools (console, breakpoints, React component tree, network).

### Common errors and fixes

| Error | Likely cause and fix |
|---|---|
| `Text strings must be rendered within a <Text>` | Raw text in a `View`. Wrap it in `<Text>` |
| `Invariant Violation: View config not found` / native module missing | Package needs a dev build, or run `npx expo install` and restart with `-c` |
| `VirtualizedLists should never be nested` | `FlatList` inside `ScrollView`. Use `ListHeaderComponent` instead |
| Image doesn't show | Remote images need `width` and `height` |
| `Network request failed` | Wrong URL (use LAN IP / `10.0.2.2`), HTTP blocked, or no connection |
| Each child should have a unique "key" | Add `keyExtractor` or `key` props |
| Hooks order error | A hook was called conditionally |
| Stale cache issues | `npx expo start -c` |

### Error boundaries and LogBox

```jsx
import { LogBox } from "react-native";
LogBox.ignoreLogs(["Some noisy warning"]);
```

---

## 29. Performance Tips

1. **Use `FlatList`** for long lists and provide a stable `keyExtractor`.
2. Wrap list items in **`React.memo`** and use `useCallback` for handlers passed to them.
3. Tune lists: `initialNumToRender`, `windowSize`, `maxToRenderPerBatch`, `removeClippedSubviews`, and `getItemLayout` for fixed-height rows.
4. Use **`useNativeDriver: true`** for animations (or Reanimated).
5. **Avoid anonymous heavy work in render.** Use `useMemo` for expensive calculations.
6. **Optimize images**: correct size, compressed, `expo-image` with caching.
7. Avoid unnecessary re-renders; keep state close to where it's used.
8. Don't block the JS thread with long loops. Use `InteractionManager.runAfterInteractions` for heavy tasks after animations.
9. Enable the **Hermes** engine (default in modern Expo).
10. Measure first with the Performance Monitor and React DevTools Profiler.

```jsx
const Item = React.memo(function Item({ title, onPress }) {
  return (
    <Pressable onPress={onPress}>
      <Text>{title}</Text>
    </Pressable>
  );
});
```

---

## 30. Building & Publishing

### Development builds (for native modules beyond Expo Go)

```bash
npx expo install expo-dev-client
npx expo run:android      # builds locally (needs Android Studio)
npx expo run:ios          # macOS + Xcode
```

### EAS (Expo Application Services)

```bash
npm install -g eas-cli
eas login
eas build:configure

eas build --platform android      # produces .aab / .apk
eas build --platform ios          # produces .ipa (needs Apple Developer account)
eas build --profile preview       # internal test build

eas submit --platform android     # upload to Google Play
eas submit --platform ios         # upload to App Store Connect
```

### Over-the-air updates

```bash
npx expo install expo-updates
eas update --branch production --message "Fix typo"
```

JS-only changes can ship without a new store release. Native changes need a new build.

### `app.json` essentials

```json
{
  "expo": {
    "name": "My App",
    "slug": "my-app",
    "version": "1.0.0",
    "icon": "./assets/icon.png",
    "splash": { "image": "./assets/splash.png", "backgroundColor": "#ffffff" },
    "ios": { "bundleIdentifier": "com.yourname.myapp" },
    "android": { "package": "com.yourname.myapp" }
  }
}
```

### Store requirements (short version)

- **Google Play**: one-time developer fee, privacy policy, screenshots, content rating.
- **Apple App Store**: annual Apple Developer Program membership, privacy details, screenshots, review process.

### Environment variables

Use `EXPO_PUBLIC_` prefix for values readable in the app:

```
EXPO_PUBLIC_API_URL=https://api.example.com
```

```jsx
const url = process.env.EXPO_PUBLIC_API_URL;
```

> Anything in the bundle is visible to users. Never store real secrets there.

---

## 31. Best Practices

- Start with **Expo**; eject to bare workflow only if you must.
- Use **TypeScript** for safer code.
- Break UI into **small reusable components**.
- Keep **styles** in `StyleSheet.create` and shared values (colors, spacing) in a constants file.
- Use **FlatList** for lists, never `.map()` inside a `ScrollView` for large data.
- Handle **loading, empty, and error states** on every screen.
- Always **clean up** effects (timers, listeners, subscriptions).
- Ask for **permissions only when needed**, and explain why.
- Respect **safe areas** and **keyboard** behavior.
- Support **dark mode** and **accessibility**:

```jsx
<Pressable
  accessible
  accessibilityRole="button"
  accessibilityLabel="Add to favorites"
  accessibilityHint="Double tap to add this item"
>
  <Ionicons name="heart" size={24} />
</Pressable>
```

- Test on **both platforms** and on **real devices**.
- Use **ESLint + Prettier** and keep dependencies updated (`npx expo install --fix`).
- Store tokens in **`expo-secure-store`**, not AsyncStorage.

---

## 32. Mini Project: To-Do App

A complete single-screen to-do app with add, toggle, delete, and persistence.

```jsx
// app/index.jsx
import { useEffect, useState } from "react";
import {
  View, Text, TextInput, FlatList, Pressable, StyleSheet,
  KeyboardAvoidingView, Platform, Alert,
} from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import AsyncStorage from "@react-native-async-storage/async-storage";

const STORAGE_KEY = "todos";

export default function TodoScreen() {
  const [text, setText] = useState("");
  const [todos, setTodos] = useState([]);
  const [loaded, setLoaded] = useState(false);

  // Load saved todos once
  useEffect(() => {
    AsyncStorage.getItem(STORAGE_KEY)
      .then((raw) => raw && setTodos(JSON.parse(raw)))
      .finally(() => setLoaded(true));
  }, []);

  // Save whenever todos change
  useEffect(() => {
    if (loaded) AsyncStorage.setItem(STORAGE_KEY, JSON.stringify(todos));
  }, [todos, loaded]);

  const addTodo = () => {
    const title = text.trim();
    if (!title) return Alert.alert("Please type a task");
    setTodos((prev) => [{ id: Date.now().toString(), title, done: false }, ...prev]);
    setText("");
  };

  const toggleTodo = (id) =>
    setTodos((prev) => prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));

  const deleteTodo = (id) => setTodos((prev) => prev.filter((t) => t.id !== id));

  const remaining = todos.filter((t) => !t.done).length;

  return (
    <SafeAreaView style={styles.container}>
      <KeyboardAvoidingView
        style={{ flex: 1 }}
        behavior={Platform.OS === "ios" ? "padding" : undefined}
      >
        <Text style={styles.heading}>My Tasks</Text>
        <Text style={styles.subheading}>{remaining} remaining</Text>

        <View style={styles.inputRow}>
          <TextInput
            style={styles.input}
            placeholder="Add a new task..."
            value={text}
            onChangeText={setText}
            onSubmitEditing={addTodo}
            returnKeyType="done"
          />
          <Pressable style={styles.addBtn} onPress={addTodo}>
            <Text style={styles.addText}>Add</Text>
          </Pressable>
        </View>

        <FlatList
          data={todos}
          keyExtractor={(item) => item.id}
          contentContainerStyle={{ paddingVertical: 8 }}
          ListEmptyComponent={<Text style={styles.empty}>No tasks yet. Add one!</Text>}
          renderItem={({ item }) => (
            <Pressable style={styles.item} onPress={() => toggleTodo(item.id)}>
              <Text style={[styles.itemText, item.done && styles.done]}>
                {item.done ? "✓ " : "○ "}
                {item.title}
              </Text>
              <Pressable onPress={() => deleteTodo(item.id)} hitSlop={10}>
                <Text style={styles.delete}>✕</Text>
              </Pressable>
            </Pressable>
          )}
        />
      </KeyboardAvoidingView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: "#f3f4f6", paddingHorizontal: 16 },
  heading: { fontSize: 28, fontWeight: "800", marginTop: 12 },
  subheading: { color: "#6b7280", marginBottom: 12 },
  inputRow: { flexDirection: "row", gap: 8, marginBottom: 8 },
  input: { flex: 1, backgroundColor: "#fff", borderRadius: 10, paddingHorizontal: 14, paddingVertical: 12, borderWidth: 1, borderColor: "#e5e7eb" },
  addBtn: { backgroundColor: "#2563eb", paddingHorizontal: 18, justifyContent: "center", borderRadius: 10 },
  addText: { color: "#fff", fontWeight: "700" },
  item: { flexDirection: "row", justifyContent: "space-between", alignItems: "center", backgroundColor: "#fff", padding: 14, borderRadius: 10, marginBottom: 8 },
  itemText: { fontSize: 16, flex: 1 },
  done: { textDecorationLine: "line-through", color: "#9ca3af" },
  delete: { color: "#ef4444", fontSize: 18, paddingLeft: 12 },
  empty: { textAlign: "center", color: "#9ca3af", marginTop: 40 },
});
```

Install the extra packages:

```bash
npx expo install @react-native-async-storage/async-storage react-native-safe-area-context
npx expo start
```

---

## 33. What to Learn Next

1. **TypeScript** in depth (see `TypeScript-Basics.md`)
2. **State management**: Zustand or Redux Toolkit
3. **Data fetching**: TanStack Query
4. **Forms**: React Hook Form + Zod validation
5. **Backend**: Firebase, Supabase, or your own API (Node.js / Express)
6. **Styling libraries**: NativeWind (Tailwind for RN), Tamagui, Restyle
7. **Testing**: Jest, React Native Testing Library, Maestro (E2E)
8. **Animations**: Reanimated + Gesture Handler
9. **Native modules** and development builds
10. **CI/CD** with EAS Workflows or GitHub Actions

### Handy resources

- [React Native docs](https://reactnative.dev/docs/getting-started)
- [Expo docs](https://docs.expo.dev)
- [Expo Router docs](https://docs.expo.dev/router/introduction/)
- [React docs](https://react.dev)
- [React Navigation docs](https://reactnavigation.org)
- [Reanimated docs](https://docs.swmansion.com/react-native-reanimated/)

Happy building!