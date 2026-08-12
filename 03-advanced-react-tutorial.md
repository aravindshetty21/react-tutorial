# Advanced React Tutorial

This guide is for the stage after the beginner React basics. It focuses on patterns you will use in real projects: managing multiple pieces of state, updating nested data safely, fetching remote data, sharing state between components, routing pages, creating reusable hooks, and choosing global state tools only when they are actually needed.

The goal is not to memorize every advanced API. The goal is to understand when to use each pattern and why.

## Index

- [1. Multiple state values](#1-multiple-state-values)
- [2. Updating objects in state](#2-updating-objects-in-state)
- [3. Updating arrays in state](#3-updating-arrays-in-state)
- [4. Fetching API data](#4-fetching-api-data)
- [5. Lifting state up](#5-lifting-state-up)
- [6. React Router](#6-react-router)
- [7. Reusable custom hooks](#7-reusable-custom-hooks)
- [8. Global state only when needed](#8-global-state-only-when-needed)
- [9. Context API for shared state](#9-context-api-for-shared-state)
- [10. Performance basics](#10-performance-basics)
- [11. What to learn next](#11-what-to-learn-next)

---

## 1. Multiple state values

Real components usually manage more than one value at a time. For example, a form may need `name`, `email`, and `loading`.

### Example

```jsx
import { useState } from "react";

function ProfileForm() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [isSaving, setIsSaving] = useState(false);

  function handleSave() {
    setIsSaving(true);
    console.log({ name, email });
    setIsSaving(false);
  }

  return (
    <div>
      <input value={name} onChange={event => setName(event.target.value)} placeholder="Name" />
      <input value={email} onChange={event => setEmail(event.target.value)} placeholder="Email" />
      <button onClick={handleSave} disabled={isSaving}>
        {isSaving ? "Saving..." : "Save"}
      </button>
    </div>
  );
}
```

### What to understand

- Each `useState` call stores one value.
- Split state by values that change independently.
- Do not combine unrelated values into one object unless it improves clarity.

### Practice

Create a login form with `username`, `password`, and `showPassword` state values.

---

## 2. Updating objects in state

When state is an object, do not change its properties directly. Create a new object instead.

Why? Because React state updates should be immutable. If you mutate the existing object, React may not detect the change correctly, and your code becomes harder to reason about.

### Incorrect

```jsx
function UserProfile() {
  const [user, setUser] = useState({
    name: "Asha",
    city: "Hyderabad"
  });

  function changeCity() {
    user.city = "Bengaluru";
    setUser(user);
  }
}
```

This mutates the old object and then passes the same object reference back to React.

### Why this is a problem

- The old object is being changed directly.
- React compares references, and this code keeps the same object reference.
- Even if the UI appears to update in some cases, the pattern is unsafe and can lead to bugs.
- Direct mutation makes debugging harder because old state is no longer preserved.

### Correct

```jsx
import { useState } from "react";

function UserProfile() {
  const [user, setUser] = useState({
    name: "Asha",
    city: "Hyderabad"
  });

  function changeCity() {
    setUser(previousUser => ({
      ...previousUser,
      city: "Bengaluru"
    }));
  }

  return (
    <div>
      <p>{user.name}</p>
      <p>{user.city}</p>
      <button onClick={changeCity}>Change city</button>
    </div>
  );
}
```

### What to understand

- Spread syntax copies the previous object.
- Only the changed property is replaced.
- React sees a new object reference and can re-render correctly.

### Practice

Create a `product` state object with `title` and `price`, then add a button that updates only the price.

---

## 3. Updating arrays in state

Arrays in state should also be updated without mutation. Common operations are add, remove, and update.

### Add an item

```jsx
const [tasks, setTasks] = useState(["Learn hooks"]);

function addTask() {
  setTasks(previousTasks => [...previousTasks, "Build project"]);
}
```

### Remove an item

```jsx
function removeTask(taskToRemove) {
  setTasks(previousTasks =>
    previousTasks.filter(task => task !== taskToRemove)
  );
}
```

### Update one item

```jsx
const [users, setUsers] = useState([
  { id: 1, name: "Asha", active: false },
  { id: 2, name: "Liam", active: true }
]);

function activateUser(id) {
  setUsers(previousUsers =>
    previousUsers.map(user =>
      user.id === id ? { ...user, active: true } : user
    )
  );
}
```

### What to understand

- Use spread to add.
- Use `filter()` to remove.
- Use `map()` to update one item.
- Avoid `push()`, `splice()`, or direct mutation for state updates.

### Practice

Create a list of books in state and add a button to remove one book by `id`.

---

## 4. Fetching API data

Most apps fetch data from a server. A common pattern is to track `loading`, `error`, and `data`.

### Quick idea: what `fetch` does

`fetch()` is a browser function for making HTTP requests.

- It returns a Promise.
- You usually `await` the response.
- `response.ok` tells you whether the request was successful.
- `response.json()` converts JSON response data into a JavaScript value.

Typical flow:

1. Start loading.
2. Send the request.
3. Convert the response to JSON.
4. Save the data in state.
5. Handle any error.
6. Stop loading.

### Example

```jsx
import { useEffect, useState } from "react";

function UsersList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function fetchUsers() {
      try {
        setLoading(true);
        setError("");

        const response = await fetch("https://jsonplaceholder.typicode.com/users");

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        const data = await response.json();
        setUsers(data);
      } catch (error) {
        setError(error.message);
      } finally {
        setLoading(false);
      }
    }

    fetchUsers();
  }, []);

  if (loading) {
    return <p>Loading...</p>;
  }

  if (error) {
    return <p>Error: {error}</p>;
  }

  return (
    <ul>
      {users.slice(0, 5).map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

### What to understand

- `useEffect` is used for side effects such as fetching.
- Keep loading and error state separate.
- Fetch after rendering, not during rendering.
- Always handle failed requests.
- `fetch()` itself does not automatically throw an error for every bad HTTP status, so checking `response.ok` is important.

### Practice

Fetch posts from `https://jsonplaceholder.typicode.com/posts` and display the first five post titles.

---

## 5. Lifting state up

Sometimes two child components need the same data. Instead of storing the same state in both places, move the state to their closest common parent.

### Incorrect

```jsx
import { useState } from "react";

function SearchInput() {
  const [query, setQuery] = useState("");

  return (
    <input
      value={query}
      onChange={event => setQuery(event.target.value)}
      placeholder="Search"
    />
  );
}

function Results() {
  const [query] = useState("");
  const items = ["React", "Vue", "Angular"];

  const filteredItems = items.filter(item =>
    item.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <ul>
      {filteredItems.map(item => (
        <li key={item}>{item}</li>
      ))}
    </ul>
  );
}
```

### Why this is a problem

- `SearchInput` and `Results` each have their own separate `query` state.
- Typing in the input updates only the input component.
- The results component never sees the typed value.
- Both components need the same data, so the state should live in their parent.

### Example

```jsx
import { useState } from "react";

function SearchInput({ query, onQueryChange }) {
  return (
    <input
      value={query}
      onChange={event => onQueryChange(event.target.value)}
      placeholder="Search"
    />
  );
}

function Results({ query }) {
  const items = ["React", "Vue", "Angular"];
  const filteredItems = items.filter(item =>
    item.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <ul>
      {filteredItems.map(item => (
        <li key={item}>{item}</li>
      ))}
    </ul>
  );
}

function App() {
  const [query, setQuery] = useState("");

  return (
    <div>
      <SearchInput query={query} onQueryChange={setQuery} />
      <Results query={query} />
    </div>
  );
}
```

### What to understand

- `query` lives in the parent because both children need it.
- The parent passes the value down as props.
- The parent also passes a function down so a child can request an update.

### Practice

Create a parent component with `temperature` state and pass it to two child components: one input and one display.

---

## 6. React Router

React Router lets you show different pages without a full page reload.

### Basic setup

Install it first:

```bash
npm install react-router-dom
```

### Example

```jsx
import { BrowserRouter, Routes, Route, Link } from "react-router-dom";

function Home() {
  return <h2>Home Page</h2>;
}

function About() {
  return <h2>About Page</h2>;
}

function NotFound() {
  return <h2>Page not found</h2>;
}

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>{" | "}
        <Link to="/about">About</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```

### What to understand

- `BrowserRouter` enables routing.
- `Routes` contains all route definitions.
- `Route` matches a URL path.
- `Link` changes pages without reloading the app.
- When the URL is `/`, React shows `Home`.
- When the URL is `/about`, React shows `About`.
- `path="*"` is a fallback for unknown routes.

### Easy mental model

Think of React Router like this:

- URL changes
- Router checks which path matches
- React renders the component for that route

### Practice

Add a `Contact` page and a link to it.

---

## 7. Reusable custom hooks

A custom hook is a function that uses React hooks and extracts reusable stateful logic.

### Example

```jsx
import { useEffect, useState } from "react";

function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);

  useEffect(() => {
    function handleResize() {
      setWidth(window.innerWidth);
    }

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []);

  return width;
}

function ScreenInfo() {
  const width = useWindowWidth();

  return <p>Window width: {width}px</p>;
}
```

### What to understand

- Custom hooks start with `use`.
- They share logic, not UI.
- Multiple components can reuse the same behavior.

### Practice

Create a custom hook called `useDocumentTitle` that changes the page title.

---

## 8. Global state only when needed

Not every shared value needs global state. Start local, then lift state up, then use Context or a state library only if the problem is truly cross-cutting.

### Use local state when

- Only one component needs the data.
- The state is simple and nearby.

### Lift state up when

- A small group of related components need the same state.

### Consider global state when

- Many distant parts of the app need the same data.
- Passing props through many layers becomes hard to maintain.
- The state changes from different sections of the app.

Examples of state that may become global:

- Logged-in user
- Theme
- Shopping cart
- Language preference

### Practice

Look at a todo app and decide which state should stay local and which state might be shared globally.

---

## 9. Context API for shared state

Before adding a bigger state library, learn Context. It is built into React and works well for simple shared state.

### Example

```jsx
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext();

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

function ThemeButton() {
  const { theme, setTheme } = useContext(ThemeContext);

  return (
    <button onClick={() => setTheme(theme === "light" ? "dark" : "light")}>
      Current theme: {theme}
    </button>
  );
}

function App() {
  return (
    <ThemeProvider>
      <ThemeButton />
    </ThemeProvider>
  );
}
```

### What to understand

- Context avoids passing the same prop through many levels.
- It is useful for app-wide values such as theme or auth state.
- It is not automatically the best choice for every state problem.

### Practice

Create a language context with values `en` and `te` and toggle between them.

---

## 10. Performance basics

Do not optimize too early. First make the code correct and clear.

Still, a few ideas are useful:

### `useMemo`

Use it to memoize an expensive calculated value.

### Without `useMemo`

```jsx
import { useState } from "react";

function Numbers() {
  const [query, setQuery] = useState("");
  const [count, setCount] = useState(0);
  const numbers = ["React", "Redux", "Router", "Hooks", "Context"];

  const filteredNumbers = numbers.filter(number =>
    number.toLowerCase().includes(query.toLowerCase())
  );

  const expensiveTotal = Array.from({ length: 100000 }, (_, index) => index)
    .filter(number => number % 2 === 0)
    .reduce((sum, number) => sum + number, 0);

  return (
    <div>
      <input value={query} onChange={event => setQuery(event.target.value)} placeholder="Search" />
      <p>Matches: {filteredNumbers.length}</p>
      <p>Total: {expensiveTotal}</p>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
    </div>
  );
}
```

### Why this can hurt performance

- Every render runs the expensive calculation again.
- Even clicking the counter button recomputes `expensiveTotal`.
- The UI may feel slow if the calculation is large enough.

### With `useMemo`

```jsx
import { useMemo, useState } from "react";

function Numbers() {
  const [query, setQuery] = useState("");
  const [count, setCount] = useState(0);
  const numbers = ["React", "Redux", "Router", "Hooks", "Context"];

  const filteredNumbers = useMemo(() => {
    return numbers.filter(number =>
      number.toLowerCase().includes(query.toLowerCase())
    );
  }, [query]);

  const expensiveTotal = useMemo(() => {
    return Array.from({ length: 100000 }, (_, index) => index)
      .filter(number => number % 2 === 0)
      .reduce((sum, number) => sum + number, 0);
  }, []);

  return (
    <div>
      <input value={query} onChange={event => setQuery(event.target.value)} placeholder="Search" />
      <p>Matches: {filteredNumbers.length}</p>
      <p>Total: {expensiveTotal}</p>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
    </div>
  );
}
```

Here, clicking the counter button still causes a re-render, but React can reuse the memoized calculation result instead of recomputing it every time.

### `useCallback`

Use it when you need to keep a function reference stable.

### Incorrect use of `useCallback`

```jsx
import { memo, useCallback, useState } from "react";

const SearchBox = memo(function SearchBox({ value, onClear, onChange }) {
  console.log("SearchBox rendered");

  return (
    <div>
      <input value={value} onChange={onChange} />
      <button onClick={onClear}>Clear</button>
    </div>
  );
});

function Search() {
  const [query, setQuery] = useState("");
  const [count, setCount] = useState(0);

  const handleClear = useCallback(() => {
    setQuery("");
  }, []);

  const handleChange = useCallback(event => {
    setQuery(event.target.value);
  }, []);

  return (
    <div>
      <SearchBox value={query} onClear={handleClear} onChange={handleChange} />
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
    </div>
  );
}
```

Here, `useCallback` is more reasonable because stable function references can help avoid unnecessary re-renders in a memoized child.

### What to understand

- Optimize only after finding a real problem.
- `useMemo` memoizes values.
- `useCallback` memoizes functions.
- These hooks can add complexity, so use them carefully.
- Bad optimization can make code harder to read without making it faster.

### Practice

Create a component that filters a large list and think about where `useMemo` might help.

---

## 11. What to learn next

After these topics, continue with:

1. Reducers with `useReducer`
2. Route parameters and nested routes
3. Form libraries such as React Hook Form
4. Data-fetching libraries such as TanStack Query
5. Error boundaries
6. Code splitting and lazy loading
7. Testing with React Testing Library

## Mini checklist

You are ready for intermediate-to-advanced React work if you can:

- Manage several state values cleanly
- Update objects and arrays without mutation
- Fetch API data with loading and error states
- Move shared state to a parent when needed
- Build a small multi-page app with React Router
- Extract repeated logic into a custom hook
- Explain when global state is useful and when it is unnecessary

## Mini project idea

Build a small product explorer app with:

- Routing for Home, Products, and Product Details
- API data fetching
- Search and filter state
- A reusable custom hook
- Shared theme or cart state

That project combines most of the patterns in this guide.
