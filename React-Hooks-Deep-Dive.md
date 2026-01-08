# REACT HOOKS DEEP DIVE
## Making React Components Truly Dynamic (Login, Register, Verification, Dashboard)

> Goal: After this file, you should:
> - Understand **why hooks exist** and **how they work**
> - Confidently use `useState`, `useEffect`, `useRef`, `useContext`, and basic `useReducer`
> - Build login/register/verification flows with **loading**, **errors**, and **API calls**
> - Explain hooks clearly in interviews

---

## 1. Why Hooks? (What / Why / Where / How / When)

### 1.1 Problem Before Hooks

Before hooks, React used **class components** for state and lifecycle:

```jsx
class Counter extends React.Component {
  state = { count: 0 };

  componentDidMount() {
    // run on mount
  }

  render() {
    return <button>{this.state.count}</button>;
  }
}
```

- Classes have `this`, lifecycle methods (`componentDidMount`, etc.) → **complex**.
- Code for one feature (e.g., API + subscription + timer) got **split** across many methods.

### 1.2 Hooks Solution

Hooks let you **use state and lifecycle features in function components**.

Simple example:

```jsx
import { useState, useEffect } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log('Component mounted or count changed');
  }, [count]);

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

Table:

| Concept | Class Style | Hooks Style |
|--------|-------------|------------|
| State | `this.state`, `this.setState` | `useState` |
| Lifecycle | `componentDidMount`, `componentDidUpdate`, `componentWillUnmount` | `useEffect` |
| Refs | `React.createRef()` | `useRef` |

> Child-level: Hooks are like **superpowers** you add to simple functions so they can remember things, react to changes, and talk to the outside world.

---

## 2. `useState` Deep Dive

### 2.1 Basic Usage

```jsx
const [value, setValue] = useState(initialValue);
```

Example:

```jsx
const [count, setCount] = useState(0);
```

Diagram:

```
useState(0)
   │
   ├─ state value: count
   └─ updater: setCount

setCount(newValue) → React schedules re-render → UI updates
```

### 2.2 Updating State Based on Previous Value

**Problem:** State updates are **asynchronous**; you should not rely on old `count` directly in some cases.

Use **functional update**:

```jsx
setCount((prevCount) => prevCount + 1);
```

Example counter:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  const increment = () => {
    setCount((prev) => prev + 1);
  };

  return <button onClick={increment}>{count}</button>;
}
```

### 2.3 State for Objects (Login Form Example)

Instead of many separate `useState`, you can group into one object:

```jsx
const [form, setForm] = useState({
  email: '',
  password: '',
});

const handleChange = (event) => {
  const { name, value } = event.target;
  setForm((prev) => ({
    ...prev,
    [name]: value,
  }));
};
```

Then JSX:

```jsx
<input
  name="email"
  value={form.email}
  onChange={handleChange}
/>
<input
  name="password"
  value={form.password}
  onChange={handleChange}
/>
```

> Key idea: **never** mutate object directly; always use spread and create new object.

---

## 3. `useEffect` Deep Dive (Side Effects & APIs)

### 3.1 What is a Side Effect?

> Side effect = Something your component does **outside rendering**:
> - Call **APIs** (login, register, fetch users)
> - Listen to browser events (scroll, resize)
> - Interact with `localStorage`

`useEffect` runs **after render**.

### 3.2 Basic Syntax

```jsx
useEffect(() => {
  // side effect code here
});
```

This runs **after every render** (mount + update) → usually not what you want.

### 3.3 Dependency Array

```jsx
useEffect(() => {
  // effect
}, [dependency1, dependency2]);
```

| Dependency Array | When Effect Runs |
|------------------|------------------|
| Omitted | On every render |
| `[]` (empty) | Only once after first render (on mount) |
| `[value]` | On first render and every time `value` changes |

### 3.4 Example: Run Once on Mount (Fetch Initial Data)

```jsx
function UserList() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    const loadUsers = async () => {
      const response = await fetch('/api/users');
      const data = await response.json();
      setUsers(data.users);
    };

    loadUsers();
  }, []); // runs once

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.email}</li>
      ))}
    </ul>
  );
}
```

### 3.5 Cleanup Function (Unsubscribe / Clear Interval)

```jsx
useEffect(() => {
  const id = setInterval(() => {
    console.log('Tick');
  }, 1000);

  // cleanup
  return () => {
    clearInterval(id);
  };
}, []);
```

Diagram:

```
MOUNT COMPONENT
   │
   ▼
useEffect runs → setInterval
   │
   ▼
UNMOUNT COMPONENT
   │
   ▼
cleanup runs → clearInterval
```

> In login/register flows, cleanup is less visible, but for subscriptions and timers it's crucial.

### 3.6 Common Pattern: Load Data With Loading & Error States

```jsx
function Profile() {
  const [profile, setProfile] = useState(null);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState('');

  useEffect(() => {
    const fetchProfile = async () => {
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

    fetchProfile();
  }, []);

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p className="text-red-500">{error}</p>;

  return <p>Welcome, {profile.name}</p>;
}
```

> This exact pattern is used for **dashboard after login**, or **verification page** that checks token validity.

---

## 4. `useRef` – Keeping Mutable Values Without Re-render

### 4.1 What is `useRef`?

> `useRef` is like a **box** that React keeps between renders, but **changing it does not cause re-render**.

Syntax:

```jsx
const ref = useRef(initialValue);

// current value
ref.current
```

### 4.2 Use Cases

1. **Accessing DOM elements** (focus input)
2. Storing **previous value** or **timer IDs**
3. Avoiding re-renders when you only need to store something

### 4.3 Example: Focus Email Input on Page Load

```jsx
function LoginForm() {
  const emailRef = useRef(null);

  useEffect(() => {
    if (emailRef.current) {
      emailRef.current.focus();
    }
  }, []);

  return (
    <form>
      <input
        ref={emailRef}
        type="email"
        placeholder="Email"
      />
      {/* other inputs */}
    </form>
  );
}
```

Diagram:

```
emailRef
  │
  └─ current → points to actual <input> element in DOM
```

---

## 5. `useContext` – Avoid Prop Drilling (Auth Example)

### 5.1 Problem: Prop Drilling

Without context, you might pass props like this:

```
App
└── Layout (gets user)
    └── Navbar (needs user)
        └── UserMenu (needs user)
```

You pass `user` through Layout → Navbar → UserMenu even if only UserMenu needs it.

### 5.2 Solution: Context

Create a context that holds `user` and maybe `login`/`logout` functions.

```jsx
// AuthContext.js
import { createContext } from 'react';

export const AuthContext = createContext(null);
```

Provide it at top-level:

```jsx
function App() {
  const [user, setUser] = useState(null);

  const login = (userData) => setUser(userData);
  const logout = () => setUser(null);

  const value = { user, login, logout };

  return (
    <AuthContext.Provider value={value}>
      <AppRoutes />
    </AuthContext.Provider>
  );
}
```

Consume it in deep component:

```jsx
import { useContext } from 'react';
import { AuthContext } from './AuthContext';

function UserMenu() {
  const { user, logout } = useContext(AuthContext);

  if (!user) {
    return <a href="/login">Login</a>;
  }

  return (
    <div>
      <span>{user.name}</span>
      <button onClick={logout}>Logout</button>
    </div>
  );
}
```

Diagram:

```
       AuthContext.Provider (App)
                │   value = { user, login, logout }
                ▼
      ┌───────────────────────────┐
      │        AppRoutes         │
      │     (many children)      │
      └───────────────────────────┘
                │
                ▼
           UserMenu
             │
             ▼
      useContext(AuthContext) → { user, logout }
```

> For auth flows (login/register), `useContext` lets you share login state across the app.

---

## 6. `useReducer` – State Machine Style (Optional but Powerful)

### 6.1 Why `useReducer`?

When state gets **complex** (many related fields), `useState` can be messy.

`useReducer` lets you manage state via **actions** and a **reducer function**, similar to a mini state machine.

### 6.2 Basic Pattern

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
```

Reducer function:

```jsx
function reducer(state, action) {
  switch (action.type) {
    case 'LOGIN_START':
      return { ...state, isLoading: true, error: '' };
    case 'LOGIN_SUCCESS':
      return { ...state, isLoading: false, user: action.payload };
    case 'LOGIN_ERROR':
      return { ...state, isLoading: false, error: action.payload };
    default:
      return state;
  }
}
```

Usage in component:

```jsx
const initialState = {
  user: null,
  isLoading: false,
  error: '',
};

function LoginManager() {
  const [state, dispatch] = useReducer(reducer, initialState);

  const handleLogin = async (email, password) => {
    dispatch({ type: 'LOGIN_START' });

    try {
      const userData = await login({ email, password });
      dispatch({ type: 'LOGIN_SUCCESS', payload: userData });
    } catch (err) {
      dispatch({ type: 'LOGIN_ERROR', payload: err.message });
    }
  };

  // state.user, state.isLoading, state.error in JSX
}
```

> For many apps, `useState` is enough. For more complex flows (multi-step forms, wizards, etc.), `useReducer` can keep things organized.

---

## 7. Custom Hooks – Reuse Logic (API Examples)

### 7.1 What is a Custom Hook?

> A custom hook is just a **function that uses other hooks** and has a name starting with `use`.
>
> It lets you **reuse logic** between components.

### 7.2 Example: `useLogin` Hook

```jsx
// useLogin.js
import { useState } from 'react';
import { login } from './api/auth';

export function useLogin() {
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState('');

  const loginUser = async (email, password) => {
    setIsLoading(true);
    setError('');

    try {
      const data = await login({ email, password });
      return data; // caller decides what to do
    } catch (err) {
      setError(err.message);
      return null;
    } finally {
      setIsLoading(false);
    }
  };

  return { loginUser, isLoading, error };
}
```

Use in component:

```jsx
function LoginForm({ onSuccess }) {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const { loginUser, isLoading, error } = useLogin();

  const handleSubmit = async (event) => {
    event.preventDefault();
    const data = await loginUser(email, password);
    if (data) {
      onSuccess(data);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      {/* inputs */}
      {error && <p className="text-red-500">{error}</p>}
      <button type="submit" disabled={isLoading}>
        {isLoading ? 'Logging in...' : 'Login'}
      </button>
    </form>
  );
}
```

Diagram:

```
useLogin hook
   │
   ├─ internal state: isLoading, error
   └─ exposes: loginUser(), isLoading, error

LoginForm component
   │
   ├─ calls loginUser(email, password)
   └─ uses isLoading & error to render UI
```

---

## 8. Hooks Rules (Very Important for Interviews)

### 8.1 Two Main Rules

1. **Only call hooks at the top level**
   - Not inside loops, conditions, or nested functions
   - This keeps hook order **the same on every render**

2. **Only call hooks from React functions**
   - From **function components**
   - From **custom hooks**

### 8.2 Bad vs Good

❌ Bad:

```jsx
if (isLoggedIn) {
  const [count, setCount] = useState(0); // ❌ inside if
}
```

✅ Good:

```jsx
function Component() {
  const [count, setCount] = useState(0); // always at top

  if (isLoggedIn) {
    // use count here
  }
}
```

Interview line:

> "Hooks must be called at the top level of React function components or custom hooks, in the same order on every render."

---

## 9. Hooks Cheat Table

| Hook | Purpose | Login/Register Use |
|------|---------|--------------------|
| `useState` | Local state | Inputs, loading, error, user info |
| `useEffect` | Side effects | Fetch profile, auto-login with token, check verification status |
| `useRef` | Persistent mutable value, DOM access | Focus email field, store timer for OTP resend |
| `useContext` | Global/shared state | Auth context for user and tokens |
| `useReducer` | Complex state logic | Auth reducer, multi-step register form |
| Custom hooks | Reusable logic | `useLogin`, `useRegister`, `useFetch` |

---

## 10. Interview-Oriented Hooks Q&A

| Question | Short Answer Idea |
|----------|-------------------|
| What are hooks in React? | Functions that let you use state and other React features without writing class components. |
| Difference between props and state? | Props are read-only inputs from parent; state is internal data managed by a component that can change over time. |
| What is `useState` and how does it work? | A hook that returns a state value and a setter. Updating state triggers a re-render with the new value. |
| What is `useEffect` used for? | To perform side effects like API calls or subscriptions after render; dependencies control when it runs. |
| What does the dependency array in `useEffect` do? | It tells React when to re-run the effect: empty array → once on mount; array with values → when those values change. |
| What is `useContext` good for? | Sharing data like the current user or theme across many components without prop drilling. |
| What is a custom hook? | A reusable function starting with `use` that composes other hooks to share logic between components. |
| Why must hooks be called at the top level? | To ensure hooks are called in the same order every render so React can associate state correctly with each hook call. |

---

## 11. Summary

By now you should be able to:

- Use `useState` for any local data: forms, toggles, counters
- Use `useEffect` correctly with dependency arrays for API calls and side effects
- Use `useRef` for DOM access and non-rendering values
- Use `useContext` to share auth/user state across the app
- Optionally use `useReducer` for more complex flows
- Create custom hooks to encapsulate login/register/verification logic
- Explain hooks' rules and purposes in interviews

Next, in **React-Projects-With-Tailwind.md**, we can build 10–20 small projects/screens (login, register, OTP verification, profile, dashboard cards, etc.) combining:

- HTML/JSX structure
- Tailwind styling
- Hooks for state, effects, context
- API calls to your Python backend.
