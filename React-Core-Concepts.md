# REACT CORE CONCEPTS
## From Zero to Building Login / Register / Verification Screens

> Goal: After this file, you should:
> - Understand the main **React ideas** (components, JSX, props, state, hooks)
> - Be able to **build a login / register / verification UI** with API calls
> - Be able to answer common **React interview questions** confidently
> - Be ready to add **Tailwind CSS** and build many small projects

---

## 1. What is React? (What / Why / Where / How / When)

### 1.1 Simple Story (Explain Like to a Child)

Imagine you are building a **Lego city**:

- Each **Lego block** = small reusable **component** (Button, Input, Card)
- You **combine blocks** to make **bigger structures** (Login page, Dashboard)
- If one **small block changes**, you just replace that block, not the whole city

React helps you build web UIs in this **Lego style**.

### 1.2 Table: What / Why / Where / How / When

| Question | Answer |
|----------|--------|
| **What** | React is a **JavaScript library** for building **user interfaces**. |
| **Why** | It makes complex UIs easier to build using **components**, **state**, and **re-rendering** when data changes. |
| **Where** | Used in the **browser** (React DOM), can also be used for mobile (React Native). |
| **How** | You write **components** (functions returning JSX) that describe how the UI looks based on data (props + state). |
| **When** | For single-page apps, dashboards, login/register flows, admin panels, etc. |

Diagram:

```
           REACT APP
┌──────────────────────────────────────┐
│   Components Tree (Lego structure)  │
│  ┌──────────────┐                   │
│  │  App         │                   │
│  │ ┌──────────┐ │                   │
│  │ │ Navbar   │ │                   │
│  │ └──────────┘ │                  │
│  │ ┌──────────┐ │                   │
│  │ │ Login   │ │   or   Register   │
│  │ │ Page    │ │        Page       │
│  │ └──────────┘ │                   │
│  └──────────────┘                   │
└──────────────────────────────────────┘
```

---

## 2. JSX: HTML + JavaScript Together

### 2.1 What is JSX?

- JSX = **JavaScript XML**
- Looks like HTML **inside JavaScript**, but is actually syntax that React compiles to `React.createElement` calls.

Example:

```jsx
function Hello() {
  return <h1>Hello World</h1>;
}
```

This looks like HTML, but it's **JavaScript**.

### 2.2 JSX Rules (Simple)

| Rule | Example |
|------|---------|
| Must return **one parent** element | Wrap in `<div>` or `<>...</>` |
| Use `className` instead of `class` | `<div className="box">` |
| JS inside `{}` | `<p>{name}</p>` |
| Inline styles use object | `<div style={{ color: 'red' }}>` |

Example:

```jsx
function WelcomeMessage({ name }) {
  return (
    <div className="p-4">
      <h1>Hello, {name}</h1>
      <p>Welcome to the dashboard.</p>
    </div>
  );
}
```

Diagram:

```
JSX
  │
  ▼
JavaScript objects (React elements)
  │
  ▼
React DOM updates the real HTML on screen
```

---

## 3. Components: The Building Blocks

### 3.1 Functional Components (The Modern Way)

A **component** is just a **function** that returns JSX.

```jsx
function LoginPage() {
  return (
    <div>
      <h1>Login</h1>
      {/* form will go here later */}
    </div>
  );
}
```

Or arrow function:

```jsx
const LoginPage = () => {
  return (
    <div>
      <h1>Login</h1>
    </div>
  );
};
```

### 3.2 Component Tree

Imagine components as a **tree**:

```jsx
function App() {
  return (
    <div>
      <Navbar />
      <LoginPage />
    </div>
  );
}
```

Tree diagram:

```
App
├── Navbar
└── LoginPage
```

### 3.3 Reusable Components

```jsx
const Button = ({ children }) => {
  return <button className="px-4 py-2 bg-blue-600 text-white rounded">{children}</button>;
};

// Use it in many places
<Button>Login</Button>
<Button>Register</Button>
<Button>Verify OTP</Button>
```

> Think of components as **Lego blocks** you can reuse everywhere.

---

## 4. Props: Passing Data Into Components

### 4.1 What Are Props?

> Props = **Properties**
> - Like **parameters** to a function
> - Read-only data passed **from parent component to child component**

Example:

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}</h1>;
}

function App() {
  return (
    <div>
      <Greeting name="Alice" />
      <Greeting name="Bob" />
    </div>
  );
}
```

Table:

| Concept | Analogy |
|---------|---------|
| Function parameter | `def greet(name):` in Python |
| React prop | `<Greeting name="Alice" />` → `name` is prop |

### 4.2 Props Are Read-Only

Child component **should not modify** props.

❌ Bad:

```jsx
function Greeting({ name }) {
  name = 'Changed'; // Don't do this
  return <h1>Hello, {name}</h1>;
}
```

✅ Good: Use props only for display or pass down further.

> Interview explanation: "Props are read-only inputs to components. To change data, we use state in the owner component."

---

## 5. State: Remembering Data Inside a Component

### 5.1 What is State?

> State = **data that changes over time** inside a component.
>
> Example: input values, loading status, error messages, login token.

We use the **`useState` hook**.

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+</button>
    </div>
  );
}
```

### 5.2 Breaking Down `useState`

```jsx
const [count, setCount] = useState(0);
```

- `count` → current value
- `setCount` → function to **update** value
- `0` → initial value

Diagram:

```
useState(0)
   │
   ├─ state value: count = 0
   └─ updater: setCount(newValue)

setCount(5) → React re-renders → count becomes 5 in new render
```

### 5.3 State in a Login Form (Concept)

```jsx
const [email, setEmail] = useState('');
const [password, setPassword] = useState('');
const [error, setError] = useState('');
const [isLoading, setIsLoading] = useState(false);
```

These state variables control:

- What is shown inside inputs
- Whether to show loading spinner
- Whether to show error message

> Child-level: State is like a **notebook inside the component** where it remembers current values.

---

## 6. Handling Events in React

### 6.1 Event Basics

HTML:

```html
<button onclick="handleClick()">Click</button>
```

React:

```jsx
<button onClick={handleClick}>Click</button>
```

- Use **camelCase**: `onClick`, `onChange`, `onSubmit`
- Pass a **function reference**, not a string

### 6.2 Example: Button Click

```jsx
function ClickExample() {
  const handleClick = () => {
    console.log('Button clicked');
  };

  return <button onClick={handleClick}>Click me</button>;
}
```

### 6.3 Example: Login Form Submit

```jsx
function LoginForm() {
  const handleSubmit = (event) => {
    event.preventDefault(); // prevent page refresh
    console.log('Form submitted');
  };

  return (
    <form onSubmit={handleSubmit}>
      {/* inputs here */}
      <button type="submit">Login</button>
    </form>
  );
}
```

Diagram:

```
USER CLICKS LOGIN
       │
       ▼
 React triggers onSubmit handler
       │
       ▼
 Your JS code runs (validate, call API, set state)
```

---

## 7. Controlled Inputs & Forms (Crucial for Login/Register)

### 7.1 Controlled Input Pattern

> Controlled input = input value is **controlled by React state**.

```jsx
function LoginForm() {
  const [email, setEmail] = useState('');

  const handleEmailChange = (event) => {
    setEmail(event.target.value);
  };

  return (
    <input
      type="email"
      value={email}
      onChange={handleEmailChange}
    />
  );
}
```

- `value={email}` → React decides what is inside input
- `onChange` → updates state on every keystroke

### 7.2 Full Login Form (Conceptual JSX)

```jsx
function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  const handleSubmit = (event) => {
    event.preventDefault();
    // later: call login API
  };

  return (
    <form onSubmit={handleSubmit}>
      <label>Email</label>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />

      <label>Password</label>
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />

      <button type="submit">Login</button>
    </form>
  );
}
```

> In interviews: "React uses **controlled components** where form input values live in React state, not only in the DOM." 

---

## 8. Conditional Rendering (Show/Hide Based on State)

### 8.1 Using `&&`

```jsx
{error && <p className="text-red-500">{error}</p>}
```

- If `error` is empty (`''` → falsy): renders nothing
- If `error` has text: renders `<p>`

### 8.2 Using Ternary `? :`

```jsx
{isLoading ? (
  <p>Loading...</p>
) : (
  <button type="submit">Login</button>
)}
```

### 8.3 Example: Logged In vs Logged Out

```jsx
function Header({ isLoggedIn, userName }) {
  return (
    <header>
      {isLoggedIn ? (
        <p>Welcome, {userName}</p>
      ) : (
        <button>Login</button>
      )}
    </header>
  );
}
```

Diagram:

```
STATE: isLoading = true
  → show "Loading..."

STATE: isLoading = false
  → show "Login" button
```

---

## 9. Rendering Lists & Keys

### 9.1 Basic List Rendering

```jsx
const users = [
  { id: 1, email: 'a@mail.com' },
  { id: 2, email: 'b@mail.com' },
];

function UserList() {
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.email}</li>
      ))}
    </ul>
  );
}
```

### 9.2 Why `key` Prop?

- Helps React **identify each element** in list
- So it can **efficiently re-render** only changed items
- `key` should be **stable and unique**, usually `id` from backend

Interview line:

> "`key` is used by React to track list items between renders for efficient updates; we usually use a unique id from the data."

---

## 10. `useEffect`: Side Effects & API Calls

### 10.1 What is a Side Effect?

> Side effect = something that happens **outside** the pure rendering:
> - API calls (GET users, POST login)
> - Subscribing to events
> - Working with `localStorage`

`useEffect` lets you run code **after React renders**.

```jsx
import { useEffect } from 'react';

useEffect(() => {
  console.log('Component mounted or updated');
});
```

### 10.2 Run Only Once (On Mount)

```jsx
useEffect(() => {
  console.log('Runs only once on mount');
}, []); // empty dependency array
```

### 10.3 API Call Example (Fetch User Profile on Dashboard)

```jsx
function Dashboard() {
  const [profile, setProfile] = useState(null);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState('');

  useEffect(() => {
    const loadProfile = async () => {
      try {
        const response = await fetch('/api/profile');
        if (!response.ok) {
          throw new Error('Failed to load profile');
        }
        const data = await response.json();
        setProfile(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setIsLoading(false);
      }
    };

    loadProfile();
  }, []); // run once

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p className="text-red-500">{error}</p>;

  return <div>Welcome, {profile.name}</div>;
}
```

Diagram:

```
FIRST RENDER
   │
   ▼
useEffect runs → calls /api/profile
   │
   ▼
Response
   │
   ├─ success → setProfile → re-render with data
   └─ error   → setError   → re-render with error
```

---

## 11. Lifting State Up (Sharing Data Between Components)

### 11.1 Situation

- `LoginForm` needs to update `App` when login succeeds
- `App` holds **global state** (like `isLoggedIn`, `user`)

Diagram:

```
App
└── LoginPage
    └── LoginForm
```

### 11.2 Pattern

1. Keep `isLoggedIn` and `user` in **App**
2. Pass a function down to `LoginForm` as prop
3. `LoginForm` calls it when login API succeeds

Conceptual code:

```jsx
function App() {
  const [user, setUser] = useState(null);

  const handleLoginSuccess = (userData) => {
    setUser(userData);
  };

  return (
    <div>
      {user ? (
        <Dashboard user={user} />
      ) : (
        <LoginPage onLoginSuccess={handleLoginSuccess} />
      )}
    </div>
  );
}
```

```jsx
function LoginPage({ onLoginSuccess }) {
  return <LoginForm onLoginSuccess={onLoginSuccess} />;
}

function LoginForm({ onLoginSuccess }) {
  const handleSubmit = async (event) => {
    event.preventDefault();
    // Call login API...
    // if success:
    onLoginSuccess({ name: 'Alice', email: 'alice@example.com' });
  };

  return (
    <form onSubmit={handleSubmit}>{/* inputs */}</form>
  );
}
```

> This pattern is called **lifting state up** – the shared state lives in the closest common parent.

---

## 12. Routing Basics (React Router Overview)

### 12.1 Why Routing?

We want different **screens**:

- `/login` → LoginPage
- `/register` → RegisterPage
- `/verify` → VerificationPage
- `/dashboard` → Dashboard

React Router maps **URL path → component**.

Conceptual example (React Router v6 style):

```jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<LoginPage />} />
        <Route path="/register" element={<RegisterPage />} />
        <Route path="/verify" element={<VerificationPage />} />
        <Route path="/dashboard" element={<Dashboard />} />
      </Routes>
    </BrowserRouter>
  );
}
```

> You don’t need routing to understand React basics, but most real apps use it.

---

## 13. How Tailwind Fits In (Preview)

Tailwind will be used to **style** these React components.

Example login button:

```jsx
<button className="w-full bg-blue-600 text-white py-2 rounded hover:bg-blue-700">
  Login
</button>
```

Each class corresponds to **CSS** you already learned:

| Tailwind | CSS |
|----------|-----|
| `w-full` | `width: 100%;` |
| `bg-blue-600` | `background-color: #2563eb;` |
| `text-white` | `color: #ffffff;` |
| `py-2` | `padding-top/bottom: 0.5rem;` |
| `rounded` | `border-radius: 0.25rem;` |
| `hover:bg-blue-700` | `:hover { background-color: #1d4ed8; }` |

We will combine **React logic** from this file with **Tailwind styling** in the upcoming projects file.

---

## 14. Common React Interview Questions (Core Concepts)

| Topic | Question | Answer Idea |
|-------|----------|-------------|
| Components | What is a React component? | A reusable piece of UI defined as a function that returns JSX. It can accept data via props and manage its own state. |
| JSX | What is JSX? | A syntax extension that lets us write HTML-like code inside JavaScript. It compiles to `React.createElement` calls. |
| Props vs State | Difference between props and state? | Props are read-only data passed from parent to child. State is internal data managed within a component that can change over time. |
| State updates | How do you update state? | Use the state setter function returned by `useState`, e.g., `setCount(prev => prev + 1)`. Never mutate state directly. |
| Controlled inputs | What is a controlled component? | A form input whose value is controlled by React state via `value` and `onChange`. |
| Conditional rendering | How do you conditionally render content? | Use JavaScript expressions like `condition && <Component />` or `condition ? <A /> : <B />` inside JSX. |
| useEffect | What is useEffect used for? | To run side effects like API calls, subscriptions, or interacting with browser APIs after the component renders. |
| Keys | Why do list items need keys? | To help React identify which items have changed, been added, or removed for efficient re-rendering. |

---

## 15. Putting It All Together: Login Flow Overview

Summary of pieces from this file:

1. **JSX** – write UI structure (form, inputs, button)
2. **State (`useState`)** – store `email`, `password`, `isLoading`, `error`
3. **Controlled inputs** – bind `value` and `onChange`
4. **Event handling** – `onSubmit` calls function
5. **Conditional rendering** – show errors, loading, or success
6. **Lifting state up** – inform parent component on successful login
7. **Routing** – navigate to `/dashboard` after success (with React Router)
8. **Tailwind** (later) – style everything cleanly

Diagram of Login Flow in React:

```
USER TYPES EMAIL/PASSWORD
          │
          ▼
STATE UPDATES via setEmail/setPassword
          │
          ▼
USER CLICKS LOGIN (onSubmit)
          │
          ▼
CALL login API (async/await in handler or custom hook)
          │
          ├─ success → set user in parent App → navigate to /dashboard
          └─ error   → set error state → show error message in JSX
```

---

## 16. Next Steps

You now have the **React mental model**:

- Components + JSX
- Props vs State
- Events & forms
- Conditional rendering
- Lists + keys
- useEffect for side effects

Next markdowns will:

- Go **deeper into hooks** (useState, useEffect patterns, possibly more hooks)
- Show **React + Tailwind projects** like:
  - Login page
  - Register page
  - Email/OTP verification page
  - Forgot password flow
  - Dashboard with cards & tables

This file is your **React core theory**. With the previous HTML/CSS and JS files, you now have a full foundation to start building real React frontends that talk to Python backends via APIs.