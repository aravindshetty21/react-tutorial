# React Tutorial for Beginners

This is a short React tutorial for someone who already knows the JavaScript basics and wants to start building interfaces quickly. It covers the core ideas you need first, keeps the explanations brief, and includes one example and one practice task for every concept.

## Index

- [1. What React is](#1-what-react-is)
- [2. Intro to JSX](#2-intro-to-jsx)
- [3. Components](#3-components)
- [4. Props](#4-props)
- [5. Event handling](#5-event-handling)
- [6. Rendering and re-rendering](#6-rendering-and-re-rendering)
- [7. State with `useState`](#7-state-with-usestate)
- [8. Conditional rendering](#8-conditional-rendering)
- [9. Rendering lists and keys](#9-rendering-lists-and-keys)
- [10. Forms and controlled inputs](#10-forms-and-controlled-inputs)
- [11. Effects with `useEffect`](#11-effects-with-useeffect)
- [12. Component composition](#12-component-composition)
- [13. What to learn next](#13-what-to-learn-next)

---

## 1. What React is

React is a JavaScript library for building user interfaces from small reusable pieces called components. Instead of manually changing the page with DOM code, you describe how the UI should look based on data.

### Example

```jsx
function App() {
  return <h1>Hello, React!</h1>;
}

export default App;
```

### What is happening

- `App` is a component.
- It returns UI.
- React renders that UI to the page.

### Practice

Create a component called `Welcome` that returns a heading saying `Welcome to React`.

---

## 2. Intro to JSX

JSX is a syntax that lets you write HTML-like code inside JavaScript. React uses it to describe the UI.

### JSX rules you should know

- Return one parent element.
- Close all tags.
- Use `className` instead of `class`.
- Write JavaScript expressions inside `{}`.
- Inside `{}`, you can use values, function calls, and ternaries, but not full `if` statements.

### Example

```jsx
function Profile() {
  const name = "Asha";

  return (
    <section className="profile">
      <h2>{name}</h2>
      <p>Learning React</p>
    </section>
  );
}
```

### What is happening

- `<section>` is the parent element.
- `{name}` inserts a JavaScript value.
- `className` is used for CSS classes.

### Practice

Create a component that shows your name in an `h1` and your goal in a `p` tag.

---

## 3. Components

A component is a function that returns UI. Components help you split the screen into small reusable parts.

### Example

```jsx
function Header() {
  return <h1>My Store</h1>;
}

function App() {
  return (
    <div>
      <Header />
      <p>Welcome to the shop.</p>
    </div>
  );
}
```

### What is happening

- `Header` is a reusable component.
- `<Header />` uses that component inside `App`.
- Component names start with uppercase letters.

### Practice

Create a `Footer` component and render it inside `App`.

---

## 4. Props

Props are values passed from one component to another. They let components stay reusable.

### Example

```jsx
function Greeting(props) {
  return <h2>Hello, {props.name}</h2>;
}

function App() {
  return <Greeting name="Asha" />;
}
```

### Better version with destructuring

```jsx
function Greeting({ name }) {
  return <h2>Hello, {name}</h2>;
}
```

### What is happening

- `name` is passed into `Greeting`.
- The component reads that value and displays it.
- The same component can be reused with different props.
- Props are read-only. A child component should not change them.

### Practice

Create a `Product` component that receives `title` and `price` as props and displays them.

---

## 5. Event handling

React responds to user actions such as clicks and typing with event handlers.

### Example

```jsx
function Button() {
  function handleClick() {
    console.log("Button clicked");
  }

  return <button onClick={handleClick}>Click me</button>;
}
```

### What is happening

- `onClick` listens for a click.
- `handleClick` runs when the button is clicked.
- You pass the function itself, not the result of calling it.
- If needed, React also gives you an event object.

### Practice

Create a button that prints `Saved` in the console when clicked.

---

## 6. Rendering and re-rendering

Rendering means React calls your component and turns the returned JSX into UI on the screen.

Re-rendering means React calls the component again and updates the UI when something important changes, usually props or state.

A re-render is **not** a full page reload. React updates only the parts of the UI that changed.

### Example

```jsx
function Greeting() {
  return <h1>Hello</h1>;
}
```

When React shows `Greeting` on the screen, that is a render.

If `Greeting` later receives new props or uses updated state, React runs it again. That is a re-render.

### What is happening

- Render = React runs the component.
- Re-render = React runs it again with new data.
- Re-rendering updates the UI without reloading the page.

---

## 7. State with `useState`

State is data that can change inside a component. `useState` lets React remember that data and update the UI when it changes.

### Why a normal variable is not enough

Beginners often try to use a normal variable first:

```jsx
function Counter() {
  let count = 0;

  function increase() {
    count = count + 1;
    console.log(count);
  }

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increase}>Increase</button>
    </div>
  );
}
```

This does **not** work the way you want.

### Why it fails

- `count` changes in JavaScript, but React does not know it should update the screen.
- The UI still shows the old value.
- On the next render, `count` starts from `0` again because it is just a normal local variable.

So we need something that does two jobs:

1. Remember the value between renders.
2. Tell React to re-render when the value changes.

That is exactly what state does.

### Example with state

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function increase() {
    setCount(previousCount => previousCount + 1);
  }

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increase}>Increase</button>
    </div>
  );
}
```

### What is happening

- `useState(0)` creates a piece of state with an initial value of `0`.
- `count` stores the current value.
- `setCount` updates that value.
- When state changes, React re-renders the component.
- On the re-render, the new value appears on the screen.

### Easy way to remember it

- Normal variable: can change, but does not update the UI.
- State: remembers the value and updates the UI.

### Practice

Create a counter with a `Decrease` button.

---

## 8. Conditional rendering

Conditional rendering means showing different UI depending on some condition.

### Example

```jsx
function LoginStatus({ isLoggedIn }) {
  return <p>{isLoggedIn ? "Welcome back" : "Please log in"}</p>;
}
```

### Another common style

```jsx
function Message({ hasError }) {
  if (hasError) {
    return <p>Something went wrong.</p>;
  }

  return <p>Everything is working.</p>;
}
```

### What is happening

- A ternary is useful for short conditions.
- `if` statements are often clearer for larger conditions.

### Practice

Create a component that shows `Loading...` when `isLoading` is true and `Done` otherwise.

---

## 9. Rendering lists and keys

You will often render a list of items from an array using `map()`.

### Example

```jsx
function FruitList() {
  const fruits = [
    { id: 1, name: "Apple" },
    { id: 2, name: "Banana" },
    { id: 3, name: "Mango" }
  ];

  return (
    <ul>
      {fruits.map(fruit => (
        <li key={fruit.id}>{fruit.name}</li>
      ))}
    </ul>
  );
}
```

### What is happening

- `map()` creates one element for each array item.
- `key` helps React track items efficiently.
- A stable unique id is better than using the array index.

### Practice

Render a list of three books using `map()` and give each book a `key`.

---

## 10. Forms and controlled inputs

A controlled input is an input whose value comes from React state.

### Example

```jsx
import { useState } from "react";

function NameForm() {
  const [name, setName] = useState("");

  function handleChange(event) {
    setName(event.target.value);
  }

  return (
    <div>
      <input value={name} onChange={handleChange} placeholder="Enter your name" />
      <p>Hello, {name}</p>
    </div>
  );
}
```

### What is happening

- The input value is stored in `name`.
- `onChange` updates the state.
- The paragraph updates as the user types.

### Practice

Create an input for an email address and display the typed email below it.

---

## 11. Effects with `useEffect`

`useEffect` runs code after React renders. It is commonly used for fetching data, timers, or syncing with something outside React.

### Example

```jsx
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function fetchUsers() {
      try {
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
      {users.slice(0, 3).map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

### What is happening

- `useEffect` runs after the first render.
- `[]` means the effect runs once when the component appears.
- The data is fetched after rendering, not during rendering.
- `setUsers`, `setLoading`, and `setError` update state.
- Each state update can cause a re-render with new UI.

### Practice

Create a component that fetches posts from an API and displays the title of the first post.

---

## 12. Component composition

Component composition means building bigger components from smaller ones.

### Example

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

function App() {
  return (
    <Card>
      <h2>Profile</h2>
      <p>Asha is learning React.</p>
    </Card>
  );
}
```

### What is happening

- `Card` is a wrapper component.
- `children` represents whatever is placed inside `<Card>...</Card>`.
- This pattern helps create flexible layouts.

### Practice

Create a `Panel` component that wraps a heading and paragraph passed inside it.

---

## 13. What to learn next

After these basics, move to:

1. Multiple state values
2. Updating objects and arrays in state
3. Fetching API data
4. Lifting state up
5. React Router
6. Reusable custom hooks
7. Global state tools only when needed

## Mini checklist before moving on

Before continuing, make sure you can:

- Write a component
- Use JSX correctly
- Pass and read props
- Handle a button click
- Use `useState`
- Render lists with `map()` and `key`
- Read input values with controlled components
- Understand the basic purpose of `useEffect`

## Mini project idea

Build a small app with:

- A heading
- A text input
- A button
- A list of items
- A way to add new items
- A way to mark items as completed

That one project will help you practice most beginner React concepts together.
