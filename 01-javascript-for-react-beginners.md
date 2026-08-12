# JavaScript for React Beginners

This is a short, practical JavaScript guide for someone whose main goal is to start React soon. It covers the JavaScript ideas that appear again and again in React, and skips topics that are not immediately necessary.

You do **not** need to master all of JavaScript before learning React. You only need a solid understanding of variables, functions, arrays, objects, conditions, and a few modern features such as destructuring and spread syntax.

## Index

- [How to use this tutorial](#how-to-use-this-tutorial)
- [What to ignore for now](#what-to-ignore-for-now)
- [1. Running JavaScript and comments](#1-running-javascript-and-comments)
- [2. Variables: `const` and `let`](#2-variables-const-and-let)
- [3. Values and data types](#3-values-and-data-types)
- [4. Comparisons, equality, and logical operators](#4-comparisons-equality-and-logical-operators)
- [5. Conditions: `if`, `else`, and the ternary operator](#5-conditions-if-else-and-the-ternary-operator)
- [6. Functions](#6-functions)
- [7. Arrays](#7-arrays)
- [8. Objects](#8-objects)
- [9. Destructuring](#9-destructuring)
- [10. Spread and rest syntax](#10-spread-and-rest-syntax)
- [11. Immutability: important for React](#11-immutability-important-for-react)
- [12. Optional chaining and nullish coalescing](#12-optional-chaining-and-nullish-coalescing)
- [13. Modules: `export` and `import`](#13-modules-export-and-import)
- [14. Promises and asynchronous code](#14-promises-and-asynchronous-code)
- [15. HTML and the DOM foundations for React](#15-html-and-the-dom-foundations-for-react)
- [16. Basic browser event concepts](#16-basic-browser-event-concepts)
- [17. What to learn next in React](#17-what-to-learn-next-in-react)
- [Final mini-project: prepare data for a React list](#final-mini-project-prepare-data-for-a-react-list)

## How to use this tutorial

1. Read one section at a time.
2. Type every example yourself.
3. Change the examples and predict the output before running them.
4. Complete the practice tasks at the end of each section.

You can run examples in the browser DevTools console or with Node.js:

```bash
node filename.js
```

## What to ignore for now

To start React quickly, you can safely skip these topics for now:

- Classes and `this` in class-based UI code
- Advanced DOM APIs
- Complex object-oriented patterns
- Recursion-heavy problems
- Generators, proxies, and metaprogramming
- Deep knowledge of the event loop

---

## 1. Running JavaScript and comments

JavaScript statements are instructions executed from top to bottom. Semicolons are optional, but using them consistently is a good habit.

```js
console.log("Hello, JavaScript!");
console.log(2 + 3);
```

Comments are ignored by JavaScript:

```js
// This is a single-line comment

/*
  This is a
  multi-line comment.
*/
```

### Practice

- Print your name and favorite color.
- Print the result of multiplying two numbers.

---

## 2. Variables: `const` and `let`

Use `const` by default. Use `let` only when the variable itself must be reassigned. Avoid `var` in modern JavaScript.

```js
const name = "Asha";
let score = 0;

score = score + 10;

console.log(name);  // Asha
console.log(score); // 10
```

A `const` variable cannot be reassigned:

```js
const country = "India";
// country = "Japan"; // TypeError
```

However, objects and arrays declared with `const` can still have their contents changed. That is valid JavaScript, but in React you will usually create a new array or object instead of mutating the old one.

```js
const numbers = [1, 2];
numbers.push(3); // Allowed, but direct mutation is often avoided in React

console.log(numbers); // [1, 2, 3]
```

### Naming rules

- Use descriptive names: `userName` is better than `x`.
- Use camelCase: `firstName`, `totalPrice`.
- Names cannot contain spaces or begin with a number.
- JavaScript is case-sensitive: `name` and `Name` are different.

### Practice

Create variables for a product name, price, and quantity. Calculate and print the total price.

---

## 3. Values and data types

The most important types for React are strings, numbers, booleans, `null`, `undefined`, arrays, and objects.

```js
const title = "JavaScript";       // string
const price = 99.99;               // number
const isAvailable = true;          // boolean
const selectedItem = null;         // intentionally empty value
let futureValue;                   // undefined
const tags = ["web", "frontend"]; // array
const user = { name: "Asha" };     // object
```

Use `typeof` to inspect basic types:

```js
console.log(typeof "hello"); // "string"
console.log(typeof 42);      // "number"
console.log(typeof true);    // "boolean"
console.log(typeof undefined); // "undefined"
```

### Strings

```js
const firstName = "Asha";
const lastName = "Patel";

console.log(firstName + " " + lastName);
```

Template literals are the preferred way to build strings:

```js
const product = "Notebook";
const productPrice = 25;

const message = `${product} costs $${productPrice}.`;
console.log(message); // Notebook costs $25.
```

Useful string methods:

```js
const text = "  Learn JavaScript  ";

console.log(text.trim());          // "Learn JavaScript"
console.log(text.toUpperCase());   // "  LEARN JAVASCRIPT  "
console.log(text.includes("Java")); // true
console.log(text.length);          // 21
```

### Numbers and conversions

```js
const input = "42";
const number = Number(input);

console.log(number + 8); // 50
console.log(String(100)); // "100"
```

Avoid relying on implicit conversion:

```js
console.log("5" + 2); // "52" because + concatenates strings
console.log("5" - 2); // 3, but this behavior can be confusing
```

### Practice

Create a template literal that says: `My name is [name] and I am [age] years old.`

---

## 4. Comparisons, equality, and logical operators

Comparison operators return a boolean:

```js
console.log(10 > 5);   // true
console.log(10 === 10); // true
console.log(10 !== 3);  // true
console.log(10 <= 8);   // false
```

Use strict equality (`===`) and strict inequality (`!==`). They compare both value and type.

```js
console.log(5 === "5");  // false
console.log(5 == "5");   // true (avoid this in most code)
```

Logical operators:

```js
const hasAccount = true;
const isVerified = false;

console.log(hasAccount && isVerified); // false: both must be true
console.log(hasAccount || isVerified); // true: at least one is true
console.log(!isVerified);               // true: reverses the value
```

These are also useful in everyday JavaScript conditions.

### Truthy and falsy values

Values that behave like `false` in a condition are called falsy. Common falsy values are `false`, `0`, `""`, `null`, `undefined`, and `NaN`. Most other values are truthy, including empty arrays and objects.

```js
const userName = "";

if (userName) {
  console.log(`Hello, ${userName}`);
} else {
  console.log("Please enter your name");
}
```

### Practice

Write a condition that prints `Can purchase` only when `isLoggedIn` and `hasEnoughMoney` are both true.

---

## 5. Conditions: `if`, `else`, and the ternary operator

Use `if` when logic has multiple steps:

```js
const age = 20;

if (age >= 18) {
  console.log("Adult");
} else {
  console.log("Minor");
}
```

For a simple choice between two values, use a ternary expression:

```js
const isDarkMode = true;
const theme = isDarkMode ? "dark" : "light";

console.log(theme); // "dark"
```

Ternaries are useful when choosing between two values:

```js
const isLoading = false;
const status = isLoading ? "Loading..." : "Ready";
```

Avoid deeply nested ternaries because they are difficult to read.

### Practice

Create a `message` variable that is `"Welcome back"` when `isLoggedIn` is true and `"Please log in"` otherwise.

---

## 6. Functions

Functions group reusable behavior. A function can receive inputs called parameters and return an output.

```js
function add(firstNumber, secondNumber) {
  return firstNumber + secondNumber;
}

const result = add(3, 4);
console.log(result); // 7
```

A function stops and sends a value back when it reaches `return`.

```js
function getGreeting(name) {
  return `Hello, ${name}!`;
}

console.log(getGreeting("Asha")); // Hello, Asha!
```

### Arrow functions

Arrow functions are common in modern JavaScript and very common in React code:

```js
const multiply = (a, b) => {
  return a * b;
};

console.log(multiply(3, 4)); // 12
```

For a one-line function, the return can be implicit:

```js
const square = number => number * number;
console.log(square(5)); // 25
```

Parentheses are optional for one parameter, but required for zero or multiple parameters:

```js
const getReady = () => "Ready";
const subtract = (a, b) => a - b;
```

### Default parameters

```js
function greet(name = "Guest") {
  return `Hello, ${name}`;
}

console.log(greet()); // Hello, Guest
```

### Functions as values

Functions can be stored in variables and passed to other functions. This is important for array methods, callbacks, and event handlers.

```js
const sayHello = () => console.log("Hello");

function runAction(action) {
  action();
}

runAction(sayHello); // Hello
```

### Practice

Write an arrow function called `getTotal` that accepts `price` and `quantity` and returns their product.

---

## 7. Arrays

Arrays store an ordered list of values. Indexes start at `0`.

```js
const fruits = ["apple", "banana", "mango"];

console.log(fruits[0]);       // "apple"
console.log(fruits.length);   // 3
console.log(fruits.includes("banana")); // true
```

You can add or remove items, but when preparing for React it is better to get used to creating a new array instead of changing the old one.

```js
const numbers = [1, 2, 3];
const updatedNumbers = [...numbers, 4];

console.log(updatedNumbers); // [1, 2, 3, 4]
```

### `map`: transform every item

`map` returns a new array with one result for each original item. It is one of the most important methods to understand before learning React.

```js
const prices = [10, 20, 30];
const discountedPrices = prices.map(price => price * 0.9);

console.log(discountedPrices); // [9, 18, 27]
```

```js
const names = ["asha", "liam"];
const displayNames = names.map(name => name.toUpperCase());

console.log(displayNames); // ["ASHA", "LIAM"]
```

### `filter`: keep matching items

```js
const numbers = [1, 2, 3, 4, 5, 6];
const evenNumbers = numbers.filter(number => number % 2 === 0);

console.log(evenNumbers); // [2, 4, 6]
```

### `find`: get the first matching item

```js
const users = [
  { id: 1, name: "Asha" },
  { id: 2, name: "Liam" }
];

const user = users.find(user => user.id === 2);
console.log(user); // { id: 2, name: "Liam" }
```

### `reduce`: combine items into one value

You will use this sometimes for totals, but it is less important than `map` and `filter` at the beginning.

```js
const prices = [10, 20, 30];
const total = prices.reduce((sum, price) => sum + price, 0);

console.log(total); // 60
```

### `forEach`: run code for every item

`forEach` does not create a new array.

```js
const colors = ["red", "blue", "green"];

colors.forEach(color => {
  console.log(color);
});
```

### Practice

Given this array, create an array containing only active users' names:

```js
const users = [
  { name: "Asha", active: true },
  { name: "Liam", active: false },
  { name: "Mina", active: true }
];
```

---

## 8. Objects

Objects store related data as key-value pairs.

```js
const user = {
  name: "Asha",
  age: 22,
  isLoggedIn: true
};

console.log(user.name);       // Asha
console.log(user["age"]);     // 22
```

Object methods are functions stored inside objects:

```js
const user = {
  name: "Asha",
  sayHello() {
    return `Hello, I am ${this.name}`;
  }
};

console.log(user.sayHello()); // Hello, I am Asha
```

### Object shorthand

When a variable and property have the same name, write the property once:

```js
const name = "Asha";
const age = 22;

const user = { name, age };
console.log(user); // { name: "Asha", age: 22 }
```

### Nested objects and arrays

Real application data often has this shape:

```js
const product = {
  name: "Keyboard",
  price: 50,
  categories: ["electronics", "office"],
  seller: {
    name: "Tech Store",
    rating: 4.8
  }
};

console.log(product.seller.rating); // 4.8
```

### Practice

Create a `book` object with `title`, `author`, `year`, and an array called `genres`.

---

## 9. Destructuring

Destructuring extracts values from arrays or objects into variables. It makes code shorter and easier to read.

### Object destructuring

```js
const user = {
  name: "Asha",
  age: 22
};

const { name, age } = user;
console.log(name); // Asha
console.log(age);  // 22
```

You can rename a property while extracting it:

```js
const { name: userName } = user;
console.log(userName); // Asha
```

A function can destructure an object parameter:

```js
function UserCard({ name, age }) {
  return `${name} is ${age} years old`;
}

console.log(UserCard(user));
```

### Array destructuring

```js
const colors = ["red", "blue"];
const [firstColor, secondColor] = colors;

console.log(firstColor);  // red
console.log(secondColor); // blue
```

Functions can also return arrays that you destructure:

```js
function getCoordinates() {
  return [12, 24];
}

const [x, y] = getCoordinates();
console.log(x, y); // 12 24
```

---

## 10. Spread and rest syntax

### Spread with arrays

Spread (`...`) copies items into a new array.

```js
const oldItems = ["pen", "book"];
const newItems = [...oldItems, "bag"];

console.log(newItems); // ["pen", "book", "bag"]
```

### Spread with objects

Spread copies properties into a new object. Later properties override earlier properties.

```js
const user = {
  name: "Asha",
  theme: "light"
};

const updatedUser = {
  ...user,
  theme: "dark"
};

console.log(updatedUser); // { name: "Asha", theme: "dark" }
```

This is the usual way to update an object without mutating the original:

```js
const product = { name: "Mouse", price: 20 };
const moreExpensiveProduct = { ...product, price: 25 };
```

### Rest parameters

Rest (`...`) collects remaining function arguments into an array.

```js
function addAll(...numbers) {
  return numbers.reduce((total, number) => total + number, 0);
}

console.log(addAll(1, 2, 3, 4)); // 10
```

### Practice

Create a new object from `user` that keeps all existing properties but changes `isOnline` to `true`.

---

## 11. Immutability: important for React

Immutability means creating a new array or object instead of changing the existing value directly. This habit becomes very important in React.

Avoid this style when updating React state:

```js
// Avoid direct mutation
user.name = "Mina";
items.push(newItem);
```

Prefer this style:

```js
const updatedUser = { ...user, name: "Mina" };
const updatedItems = [...items, newItem];
```

Updating an item inside an array:

```js
const users = [
  { id: 1, name: "Asha", active: false },
  { id: 2, name: "Liam", active: true }
];

const updatedUsers = users.map(user =>
  user.id === 1 ? { ...user, active: true } : user
);

console.log(updatedUsers);
```

Removing an item:

```js
const remainingUsers = users.filter(user => user.id !== 2);
```

---

## 12. Optional chaining and nullish coalescing

Optional chaining (`?.`) safely reads a property that may not exist.

```js
const profile = {
  name: "Asha"
};

console.log(profile.address?.city); // undefined instead of an error
```

Nullish coalescing (`??`) provides a fallback only when the left side is `null` or `undefined`.

```js
const savedName = null;
const name = savedName ?? "Guest";

console.log(name); // Guest
```

Difference between `||` and `??`:

```js
const count = 0;

console.log(count || 10); // 10, because 0 is falsy
console.log(count ?? 10); // 0, because 0 is not null or undefined
```

These operators are useful when working with optional data from forms, objects, or APIs.

---

## 13. Modules: `export` and `import`

Modules let you split code into files.

In `math.js`:

```js
export const add = (a, b) => a + b;

export default function multiply(a, b) {
  return a * b;
}
```

In another file:

```js
import multiply, { add } from "./math.js";

console.log(add(2, 3));      // 5
console.log(multiply(2, 3)); // 6
```

Named exports use braces when imported. A default export does not.

---

## 14. Promises and asynchronous code

Some operations take time, such as requesting data from an API. JavaScript continues running instead of freezing while it waits.

A Promise represents a future result. `async` and `await` make Promise code easier to read.

```js
function waitOneSecond() {
  return new Promise(resolve => {
    setTimeout(() => resolve("Finished"), 1000);
  });
}

async function run() {
  const message = await waitOneSecond();
  console.log(message);
}

run();
```

### Fetching JSON data

```js
async function getUsers() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users");

    if (!response.ok) {
      throw new Error("Request failed");
    }

    const users = await response.json();
    console.log(users);
  } catch (error) {
    console.error(error.message);
  }
}

getUsers();
```

You do not need to master networking before learning React. At this stage, it is enough to understand that some data arrives later and needs `async`/`await`.

---

## 15. HTML and the DOM foundations for React

A small amount of HTML and DOM knowledge is useful before React. You do not need to memorize every element or become an expert in DOM manipulation first.

### Essential HTML elements

Learn these common elements first:

- Structure: `div`, `section`, `header`, `main`, `footer`
- Text: `h1` through `h6`, `p`, `span`
- Lists: `ul`, `ol`, `li`
- Links and media: `a`, `img`
- Controls: `button`, `input`, `textarea`, `select`, `option`
- Forms: `form`, `label`

An HTML document is nested like a tree:

```html
<main>
  <h1>Products</h1>
  <ul>
    <li>Keyboard</li>
    <li>Mouse</li>
  </ul>
</main>
```

The `h1`, `ul`, and `li` elements are children inside `main`. This parent-child structure matters because user interfaces are built from nested pieces.

### HTML attributes

HTML elements can have attributes such as `href`, `src`, `alt`, `id`, and `class`:

```html
<a href="/about" class="navigation-link">About</a>
<img src="avatar.png" alt="User avatar">
```

The `alt` attribute provides a text description for images. The `id` attribute identifies one element, while `class` can be shared by many elements for styling.

### Semantic HTML

Prefer an element that describes its meaning instead of using `div` for everything:

```html
<article>
  <header>
    <h1>Learning React</h1>
  </header>
  <main>
    <p>React helps build user interfaces from components.</p>
  </main>
</article>
```

Semantic HTML improves accessibility and makes the structure easier to understand. Use `button` for actions and `a` for navigation; do not use a clickable `div` as a replacement for both.

### What the DOM is

The DOM (Document Object Model) is the browser's JavaScript representation of an HTML page. JavaScript can find and change DOM elements directly:

```html
<p id="message">Before</p>

<script>
  const message = document.querySelector("#message");
  message.textContent = "After";
  message.classList.add("highlight");
</script>
```

This is called DOM manipulation. It is useful to understand because React ultimately updates the DOM for you.

### Direct DOM manipulation and React

In plain JavaScript, you might write:

```js
document.querySelector("#message").textContent = "Logged in";
```

React normally updates the relevant DOM automatically when application data changes. Because of that, you should understand direct DOM manipulation, but not depend on it for everyday React work.

### Practice

Create an HTML page that contains:

1. A `header` with a heading.
2. A list of three products.
3. A button labeled `Add to cart`.

Use semantic elements and meaningful attributes correctly.

---

## 16. Basic browser event concepts

An event is something that happens, such as a click or typing. A handler is a function that responds to it.

Plain JavaScript example:

```html
<button id="saveButton">Save</button>

<script>
  const button = document.querySelector("#saveButton");

  button.addEventListener("click", () => {
    console.log("Saved");
  });
</script>
```

Common browser events:

- `click`
- `input`
- `change`
- `submit`
- `keydown`

Another example:

```html
<input id="nameInput" placeholder="Type your name">

<script>
  const input = document.querySelector("#nameInput");

  input.addEventListener("input", event => {
    console.log(event.target.value);
  });
</script>
```

You do not need deep event knowledge before React. Just understand that user actions trigger functions.

---

## 17. What to learn next in React

You now know the JavaScript needed to begin React. Learn these React topics next, in order:

1. Components
2. Props
3. Event handling
4. `useState`
5. Rendering lists with `map` and stable `key` values
6. Forms and controlled inputs
7. Conditional rendering
8. `useEffect` and API requests
9. Component composition

You do **not** need to learn every JavaScript feature first. Start React when you are comfortable with:

- `const`, `let`, and common data types
- Functions and arrow functions
- `if` and ternary expressions
- Arrays, especially `map`, `filter`, and `find`
- Objects and destructuring
- Spread syntax
- Creating immutable array and object updates
- `import` and `export`
- Basic `async`/`await`

---

## Final mini-project: prepare data for a React list

This example combines the essential concepts:

```js
const products = [
  { id: 1, name: "Keyboard", price: 50, inStock: true },
  { id: 2, name: "Monitor", price: 200, inStock: false },
  { id: 3, name: "Mouse", price: 25, inStock: true }
];

const availableProducts = products
  .filter(product => product.inStock)
  .map(product => ({
    ...product,
    displayPrice: `$${product.price}`
  }));

availableProducts.forEach(({ name, displayPrice }) => {
  console.log(`${name}: ${displayPrice}`);
});
```

Output:

```text
Keyboard: $50
Mouse: $25
```

This mini-project combines the exact JavaScript patterns that appear often in React: `filter`, `map`, object destructuring, and immutable updates.
