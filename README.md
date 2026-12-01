# react, next.js, javascript, typescript, & browser engine notes

### setup notes
---
This package will install:
Node.js v24.18.0 to /usr/local/bin/node
npm v11.16.0 to /usr/local/bin/npm

npm install
bpm run dev

### layout.tsx & page.tsx notes
---
tailwind css classes used on the `body` tag:
- `min-h-full` (`min-height: 100%;` or `min-height: 100vh;` depending on parent setup):
- `flex` (`display: flex;`), p.s. children can be `<header>`, `<main>`, and `<footer>`
- `flex-col` (`flex-direction: column;`)

classes used on the `html` tag:
- `h-full` which means `height: 100%;`

`{children}`:
- Anything placed in `layout.tsx` (like a `<Navbar/>`, `<footer>`, or global font setup) remains mounted and shared across pages, while `{children}` changes dynamically based on the current route
- `RootLayout` is a wrapper for the `Home` component
- `layout.tsx` is required


### typescript notes
---
- `export default function`
- `export const metadata: Metadata = {}`
- `export` is like `public` so the code isn't confined to a file
- `default` lets there be one default component exported from a file
- `function` - each component is a function rather than a class. functions take in props and output/return JSX
- `const` is an object that is exported and can be opened by other files
- `Readonly<{children: React.ReactNode; }>)`
- `Readonly` is a built-in TypeScript utility type
- `React.ReactNode:` is the type assigned to `children`
- `ReactNode` can mean JSX elements, React components, plaintext, fragments, arrays of elements, null, or undefined
- `Readonly` means the state cannot be mutated, it must be passed back to the state machine

### relevant job postings & docs
- Experience in established frontend frameworks (e.g., Angular, Closure, React), TypeScript/JavaScript, CSS/Sass, and HTML5.
- react docs: https://react.dev/reference/react
- typescript docs: https://www.typescriptlang.org/docs/
- chrome v8 gh: https://github.com/v8/v8
- webkit gh: https://github.com/webKit/webkit
- next.js docs: https://nextjs.org/docs
- vercel templates: https://vercel.com/templates?framework=next.js&utm_source=create-next-app&utm_medium=appdir-template-tw&utm_campaign=create-next-app
- next.js react foundations course: https://nextjs.org/learn/react-foundations
- next.js course: https://nextjs.org/learn?utm_source=create-next-app&utm_medium=appdir-template-tw&utm_campaign=create-next-app
- frontend roadmaps
  - https://roadmap.sh/angular
  - https://roadmap.sh/react
    - https://github.com/practical-tutorials/project-based-learning#react 
  - https://roadmap.sh/javascript
  - https://roadmap.sh/typescript
  - https://roadmap.sh/nextjs
  - https://roadmap.sh/frontend
  - interviewing: https://roadmap.sh/questions/frontend 
  - https://roadmap.sh/frontend-performance-best-practices 
- leetcode & systems design interview questions
  - https://roadmap.sh/leetcode
  - https://bytebytego.com/
  - https://roadmap.sh/system-design 
  - https://roadmap.sh/software-architect
  - https://leetcode.com/
  - cracking the coding interview - java
  - https://github.com/neetcode-gh/leetcode/tree/main/java
  - https://neetcode.io/
  - https://www.youtube.com/@NeetCodeIO/videos
- backend: server with java & dropwizard
  - spring boot
  - https://roadmap.sh/backend
- compiler/OS engineer: clang/LLVM, MLIR
  - https://roadmap.sh/c
  - https://solarianprogrammer.com/2018/01/10/writing-minimal-x86-64-jit-compiler-cpp/
  - https://github.com/tuhdo/os01
- ML: 
  - https://roadmap.sh/machine-learning
  - attention is all you need - https://arxiv.org/abs/1706.03762


### React fundamentals course
- You can use React to build your UI, then incrementally adopt Next.js features to solve common application requirements such as routing, data fetching, and caching
- Now, inside the script tag, you can use a DOM method, getElementById(), to select the `<div>` element by its id:
```html
<html>
  <body>
    <div id="app"></div>
    <script type="text/javascript">
      const app = document.getElementById('app');
    </script>
  </body>
</html>
```
- JavaScript cannot interact with or change an HTML element until it selects it from the Document Object Model (DOM) and stores it in a variable.
- it could be `const rootElement = document.getElementById('app');` instead

```html
<script type="module">
      import React from 'react';
      import { createRoot } from 'react-dom/client';
 
      const domNode = document.getElementById('app');
      const root = createRoot(domNode);
      root.render(<h1>Develop. Preview. Ship.</h1>);
    </script>
```
- ^this is an example of `type="module"` instead of `type="text/javascript"` and module means ES module
- JSX is a syntax extension ... But browsers don't understand JSX out of the box, so you'll need a JavaScript compiler, such as a Babel, to transform your JSX code into regular JavaScript.
- But browsers don't understand JSX out of the box, so you'll need a JavaScript compiler, such as a Babel, to transform your JSX code into regular JavaScript.

```html
<html>
  <head>
    <script type="importmap">
      {
        "imports": {
          "react": "https://esm.sh/react@latest?dev",
          "react-dom/client": "https://esm.sh/react-dom@latest/client?dev"
        }
      }
    </script>
    <!-- Babel Standalone -->
    <script src="https://unpkg.com/@babel/standalone@latest/babel.min.js"></script>
  </head>
  <body>
    <div id="app"></div>
    <script type="text/babel" data-type="module" data-presets="react">
      import React from 'react';
      import { createRoot } from 'react-dom/client';
 
      const domNode = document.getElementById('app');
      const root = createRoot(domNode);
      root.render(<h1>Develop. Preview. Ship.</h1>);
    </script>
  </body>
</html>
```

```html
<script type="text/babel" data-type="module" data-presets="react">
  import React from 'react';
  import { createRoot } from 'react-dom/client';
 
  const domNode = document.getElementById('app');
 
  function Header() {
    return <h1>Develop. Preview. Ship.</h1>;
  }
 
  const root = createRoot(domNode);
  root.render(<Header />);
</script>
```
- ^To render this component to the DOM, pass it as the first argument in the root.render() method:

```html
function Header({ title }) {
  console.log(title);
  return <h1>{title}</h1>;
}
```
- ^destructuring to pass down props
- You can think of curly braces as a way to enter "JavaScript land" while you are in "JSX land". You can add any JavaScript expression (something that evaluates to a single value) inside curly braces. 

'''html function HomePage() { const names = ['Ada Lovelace', 'Grace Hopper', 'Margaret Hamilton'];

return (

{names.map((name) => (
{name}
))}
); } '''
array.map() example

`${title}`
- ^template literal
```html
function Header({ title }) {
  return <h1>{`Cool ${title}`}</h1>;
}
```
- Notice how you've used curly braces to weave in and out of "JavaScript" and "JSX" land.

- listening to events: onChange for input fields or onSubmit for forms, onClick

- React has a set of functions called hooks. Hooks allow you to add additional logic such as state to your components. You can think of state as any information in your UI that changes over time, usually triggered by user interaction.
- Tapping into React's internals: Function components in React are otherwise stateless JavaScript functions that run from top to bottom on every render. Calling a use... function means the component is "hooking into" React's internal state, lifecycle, or context mechanisms across renders. 

```html

function HomePage() {
  // ...
  const [likes, setLikes] = React.useState(0);
 
  function handleClick() {
    setLikes(likes + 1);
  }
 
  return (
    <div>
      {/* ... */}
      <button onClick={handleClick}>Likes ({likes})</button>
    </div>
  );
}
```
- ^hooks example
- Note: Unlike props which are passed to components as the first function parameter, the state is initiated and stored within a component. You can pass the state information to children components as props, but the logic for updating the state should be kept within the component where state was initially created.

- When you fetch data from a database or API, you store that fetched data inside state (for example, using useState in a top-level parent component like Dashboard). 
- That parent component then passes pieces of its state down to child components as props (e.g., <UserProfile user="{userData}"/>).

`npm install react@latest react-dom@latest next@latest`

