## Content
- [Introduction to React](https://github.com/qingqingqingli/ft_transcendence/wiki/React#introduction-to-react)
- [Component (key concept)](https://github.com/qingqingqingli/ft_transcendence/wiki/React#component-key-concept)
- [JSX](https://github.com/qingqingqingli/ft_transcendence/wiki/React#jsx)
- [React project files setup](https://github.com/qingqingqingli/ft_transcendence/wiki/React#react-project-files-setup)
- [Prop](https://github.com/qingqingqingli/ft_transcendence/wiki/React#prop)
- [Handling event](https://github.com/qingqingqingli/ft_transcendence/wiki/React#handling-event)
- [State](https://github.com/qingqingqingli/ft_transcendence/wiki/React#state)
- [Hooks](https://github.com/qingqingqingli/ft_transcendence/wiki/React#hooks)
- [Event props](https://github.com/qingqingqingli/ft_transcendence/wiki/React#event-props)
- [Routing](https://github.com/qingqingqingli/ft_transcendence/wiki/React#routing)
- [Adding links & navigation](https://github.com/qingqingqingli/ft_transcendence/wiki/React#adding-links--navigation)
- [CSS modules](https://github.com/qingqingqingli/ft_transcendence/wiki/React#css-modules)
- [Outputting lists](https://github.com/qingqingqingli/ft_transcendence/wiki/React#outputting-lists)
- [Wrapper component](https://github.com/qingqingqingli/ft_transcendence/wiki/React#wrapper-component)
- [Form](https://github.com/qingqingqingli/ft_transcendence/wiki/React#form)
- [Preparing the APP for HTTP](https://github.com/qingqingqingli/ft_transcendence/wiki/React#preparing-the-app-for-http)
- [useEffect](https://github.com/qingqingqingli/ft_transcendence/wiki/React#useeffect)
- [The circle of component](https://github.com/qingqingqingli/ft_transcendence/wiki/React#the-circle-of-component)
- [Resource](https://github.com/qingqingqingli/ft_transcendence/wiki/React#Resource)

### Introduction to React

- It is a `client-side` JavaScript library for building user interfaces. We manipulate JavaScript in the browser after they are loaded. It allows us to build highly interactive modern interfaces.
- Context:
  - Mobile apps and desktop apps feel very `reactive`, as things happen instantly.
  - Traditionally, in web apps, you click a link and wait for a new page to load.
  - JavaScript allows the update of the Dom in the browser without making a new request to the server
- Why `React` over `pure JavaScript`?
  - With only JavaScript, developers need to write every single step that needs to be taken. It is `an imperative approach` as you need to describe every step and provide all the information. It is low-level and you will reinvent the wheel for common tasks.
  - React is all about splitting your application into small building blocks (`components`). React will do the heavy-lifting of rendering something on the screen, combining all the components. The low-level step-by-step instruction will be written by the React library. We can write code in a `declarative, component-focused way`.
- `React` vs. `Angular` vs. `Vue.js`

  - `Angular` is a complete component-based framework and a complete solution. It uses TypeScript, but can be overkill for smaller projects. For larger projects, you don't need to reply on the community that much.
  - `React` is a library.
    - It only takes care of rendering the `view` and making sure the view is in sync with the state.
    - That's why React itself is small, and other libraries are needed for other tasks (e.g. `routing`).
    - Advantage: you can decide on which libraries to use. Unlike Angular, you are fixed with the libraries, which can break from one version to another.
  - `Vue.js` is in between React and Angular. It is also a complete component-based UI framework. It includes more features (e.g. `routing`) than React but less than Angular.

- `Single page application`: React can be used to control the entire frontend of a web application, hence creating an SPA.

[![SPA](https://github.com/qingqingqingli/ft_transcendence/wiki/images/SPA.png)](https://github.com/qingqingqingli/ft_transcendence/wiki/React)

### Component (key concept)

- React embraces the concept of component as building blocks for user interface. A React component is a piece of UI. We can build the components in isolation and combine them to build complex UI.
- Every React application has at least one component (`root component`), and is essentially a tree of components.
- `virtual Dom`
  - React keeps a lightweight representation of a Dom element in memory.
  - Compared to the real Dom, the virtual Dom is cheaper to create. When we change the state of a component, we get a new React element. React will then compare this element and its children with the previous one. It figures out what is changed and then it will update a part of the real Dom to keep it sync with the virtual Dom.
- **React reacts to state changes**.
  - You don't work directly with the Dom. Any changes to the state of the component will automatically trigger React to update the Dom element to match to that state.
- **CAPITALIZED NAMING**: React differentiates custom elements and native HTML elements by casing. Naming of a component needs to start with a CAPITAL character, to be differentiated from the built-in html elements, otherwise React can't find the component.

```javascript
function Hello() {
  return <div>Hello!</div>;
}

export default Hello; // export to be available outside of the file
```

- Keep your component functions small and maintainable. The JSX code that belongs to a component shouldn't become too complex.

- A valid React component must be synchronous and must not return a promise. Instead, it needs to return `HTML` directly.

### JSX

- It is a `syntax extension` to JavaScript. JSX produces react "elements". It makes it easier to write HTML-like code to describe what the desired outcome is in React.

```javascript
// import an element from a file. Define in the render() where the App element will be rendered (in the root)
import App from "./App";
ReactDOM.render(<App />, document.getElementById("root"));
```

- Within the component JSX, things will be treated as html element or plain text

```javascript
function Todo(props) {
  return (
    <div className="card">
      <h2>props.text</h2> //-> props.text will show up as plain text
      <h2>{props.text}</h2> //-> anything between {} will be treated as JavaScript,
      therefore the value of props.text will be shown
      <div className="actions">
        <button className="btn">Delete</button>
      </div>
    </div>
  );
}

export default Todo;
```

- JSX elements looks like HTML elements, but they are essentially also React built-in components, which means you can add additional attributes that you can't add on HTML.

### React project files setup

- `/public/index.html`: It is the single html file that makes up the application (`SPA`). It defines a `root` div, where the created React element will be inserted into.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>React App</title>
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>
```

- `index.js`: It is the starting point of the application. It defines which element will be rendered where (e.g. `root`).

```javascript
import App from "./App";
ReactDOM.render(<App />, document.getElementById("root"));
```

- `app.js`: The App component is a function that returns JSX code. A React component must return something that can be rendered by the browser (e.g., `JSX code`)

```javascript
function App() {
  return <div>Hello!</div>;
}

export default App; // export to be available outside of the file
```

### Prop

- A Javascript object added on the element are available as key-value pairs in this props object.

```javascript
function Todo(props) {
  return (
    <div className="card">
      <h2>{props.text}</h2>
      <div className="actions">
        <button className="btn">Delete</button>
      </div>
    </div>
  );
}

export default Todo;
```

### Handling event

- React component allows the handling event process to be declarative, rather than imperative.

```javascript
function Todo(props) {
  // nested function inside a function
  function deleteHandler() {
    console.log("clicked here...");
    console.log(props.text);
  }

  return (
    <div className="card">
      <h2>{props.text}</h2>
      <div className="actions">
        {/* -> deleteHandler before should not include (), otherwise it will be executed immediately */}
        {/* -> we want to execute the function when the button is clicked */}
        <button className="btn" onClick={deleteHandler}>
          Delete
        </button>
      </div>
    </div>
  );
}

export default Todo;
```

### State

- The `State` of a component is an object that holds some information that may change over the lifetime of the component.
- Differences between `Props` and `State`:
  - `Props` are immutable (once set the props cannot be changed), while `State` is an observable object that is to be used to hold data that may change over time and to control the behavior after each change.
  - While `Props` are set by the parent component, `State` is generally updated by event handlers.

### Hooks

- A Hook is a special function that lets you “hook into” React features. For example, `useState` is a Hook that lets you add React state to function components. If you write a function component and realize you need to add some state to it, previously you had to convert it to a class. Now you can use a Hook inside the existing function component.

```javascript
import React, { useState } from "react";
function Example() {
  // Declare a new state variable, which we'll call "count"
  // The only argument to the useState() Hook is the initial state
  // It returns a pair of values: the current state and a function that updates it
  const [count, setCount] = useState(0);
}
```

- Normally, variables “disappear” when the function exits but state variables are preserved by React.

- Why `useState` and not `createState`? `Create` is not accurate as the state is only created the first time our component renders. During the next render, useState gives the current state. Otherwise, it wouldn't be `state` at all.

- **React hooks and can only be directly called within React functions.**

### Event props

- Custom components do not have built-in props (e.g. `onClick`), which means we need to include the event props ourselves.

- Functions are first-class objects. They can be passed as variables. So you can pass a function as a value/prop to another function.

```javascript
function Todo(props) {
  // react hooks and can only be directly called within React functions
  const [modalIsOpen, setModalIsOpen] = useState(false);

  function openModalHandler() {
    setModalIsOpen(true);
  }

  function closeModalHandler() {
    setModalIsOpen(false);
  }

  return (
    <div className="card">
      <h2>{props.text}</h2>
      <div className="actions">
        <button className="btn" onClick={openModalHandler}>
          Delete
        </button>
      </div>
      {/*pass handler functions to component*/}
      {modalIsOpen ? (
        <Modal onCancel={closeModalHandler} onConfirm={closeModalHandler} />
      ) : null}
      {modalIsOpen ? <Backdrop onClick={closeModalHandler} /> : null}
    </div>
  );
}

export default Todo;

// ========================================

function Backdrop(props) {
  // receive the function (sent through Prop) and add it to React component's onClick Prop
  return (<div className={'backdrop'} onClick={props.onClick}/>);
}

export default Backdrop;
```

### Routing

- A special tool that watches the changes in the URL, and changes what's visible on the screen based on the URL. It gives the users the impression of routing, while it is actually a SPA.
- With the tool `react-router-dom`, we need to let it know which component should be loaded as a page for which rout/url.

```javascript
// -> index.js

import { BrowserRouter } from "react-router-dom";

// an example of wrapping a component within another component
ReactDOM.render(
  <BrowserRouter>
    <App />
  </BrowserRouter>,
  document.getElementById("root")
);

// -> App.js
// Without Switch, react-router-dom checks all your paths and displays all matching paths
// Switch tells React Route only one route is correct. However, it stops as soon as one path matches
// To avoid a higher level route is matched first, add exact to the route
function App() {
  return (
    <div>
      <Switch>
        <Route path="/" exact={true}>
          <AllMeetupsPage />
        </Route>
        <Route path="/new-meetup">
          <NewMeetupPage />
        </Route>
        <Route path="/favorites">
          <FavoritesPage />
        </Route>
      </Switch>
    </div>
  );
}

export default App;
```

### Adding links & navigation

- Normally in HTML, an anchor tag is used to navigate to a link. When the link is clicked, it will send a request to the React server, which will result in a reload of the whole React app. To avoid an unnecessary reload of React elements, `Link` component from `react-route-dom` comes in handy.
- `Link` component will add a click listen to the link, parse the url before loading the relevant page component, instead of sending a new request.

```javascript
import { Link } from "react-router-dom";

function MainNavigation() {
  return (
    <header>
      <div>React Meetups</div>
      <nav>
        <ul>
          <li>
            <Link to={"/"}>All Meetups</Link>
          </li>
          <li>
            <Link to={"/new-meetup"}>Add New Meetups</Link>
          </li>
          <li>
            <Link to={"/favorites"}>My Favorites</Link>
          </li>
        </ul>
      </nav>
    </header>
  );
}

export default MainNavigation;
```

### CSS modules

- It is a good practice to scope the CSS modules to the components that they belong to. In this way, you can make sure that your styles do not clash with each other. For instance, for `MainNavigation` component, you can create a `MainNavigation.module.css`.
- Naming convention: CSS module files need to be named with `.module.css`, otherwise, React does not recognise it as a CSS module, hence cannot import it.

> `MainNavigation.module.css`

```css
.header {
  width: 100%;
  height: 5rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background-color: #77002e;
  padding: 0 10%;
}
```
> `MainNavigation.js`

```javascript
// you can define the import name of the CSS module
import { Link } from "react-router-dom";
import styles from "./MainNavigation.module.css";

function MainNavigation() {
  // CSS module allows you to avoid hard-coded value. Instead, you can use values from a separate CSS module
  return (
    <header className={styles.header}>
      <div>React Meetups</div>
      <nav>
        <ul>
          <li>
            <Link to={"/"}>All Meetups</Link>
          </li>
          <li>
            <Link to={"/new-meetup"}>Add New Meetups</Link>
          </li>
          <li>
            <Link to={"/favorites"}>My Favorites</Link>
          </li>
        </ul>
      </nav>
    </header>
  );
}

export default MainNavigation;
```

### Outputting lists

- React would complain about a list when it does not provide a unique key.
- `key` attribute can be used in any component (custom or React components).

```javascript
function MeetupList(props) {
  return (
    <ul className={styles.list}>
      {props.meetups.map((meetup) => (
        <MeetupItem
          key={meetup.id}
          id={meetup.id}
          image={meetup.image}
          title={meetup.title}
          address={meetup.address}
          description={meetup.description}
        />
      ))}
    </ul>
  );
}

export default MeetupList;
```

### Wrapper component
- `children` is a special `Prop` attribute that all components receive by default. It always holds the content that is passed between the opening and closing tags of the component.

> `Card.js`

```javascript
function Card(props) {
  return <div className={styles.card}>{props.children}</div>
}

export default Card;
```

> `MeetupItem.js`

```javascript
function MeetupItem(props) {
  return (
    <Card>
      <li className={styles.item}>
        <div className={styles.image}>
          <img src={props.image} alt={props.title} />
        </div>
        <div className={styles.content}>
          <h3>{props.title}</h3>
          <address>{props.address}</address>
          <p>{props.description}</p>
        </div>
        <div className={styles.actions}>
          <button>To Favorites</button>
        </div>
      </li>
    </Card>
  );
}

export default MeetupItem;
```

### Form
- With `input` field, the `required` attribute will perform input validation.

```javascript
// when users don't fill in url input for this field, a warning will be shown
  <div className={styles.control}>
    <label htmlFor={"image"}>Meetup Image</label>
    <input type={"url"} required id={"image"} />
  </div>
```

- In order to handle form submission, we need to:
    - Listen to the form submission
        - Add `onSubmit` to listen to submission event, otherwise this event is omitted by default.
    - Prevent the browser default (sends an HTTP request automatically and reload the page), but to handle the submission with React
        - All event listener including `onSumbit` has an `event` object, which can use JavaScript `preventDefault()` function to prevent the default
    - Read entered values from the user
        - `ref` is useful for reading input

### Preparing the APP for HTTP

- With React and SPA in general, you typically need a backend API to which you can send your request. A backend that will not send back html but expect data (in JSON format usually) and send back data (in JSON format usually). It exposes a couple of url, to which React can send requests to. Depends on different urls that React sends requests to, different things will happen.
- Frontend application is not being directly connected to a database itself, because of security. In order to access the database directly via frontend, you need to include all the credentials and queries in the frontend code, which is directly accessible via the browser. ([source](https://academind.com/tutorials/connect-to-database/))
- Therefore, any code that talks to a database is on a server, which is not accessible by users. The frontend part only sends HTTP requests to the backend server. The backend usually expose a REST API to the frontend.

### useEffect

- `useEffect` is a proper solution for running `side effects` (code that do not directly impact what is shown on the screen). It allows us to run a function based on whether something changed.
- Dependencies: If there are no external dependencies set to `useEffect`, the function included will only run once. If there are any external dependencies, they are usually set in dependencies when using `useEffect`. The exceptions are the state changing functions from `useState`, which are guaranteed to be the same.
- We cannot use an async function directly inside `useEffect`. If we ever want to call an async function, we need to define the function outside of `useEffect` and then call it within `useEffect`.

### The circle of component

- A component represents an element in the UI, which are virtual. When a component is inserted into the real DOM is called `mount`.
- The Component instance will also remain in memory. React will maintain it and make updates to it as the app state changes. As React detects that the user wants to see these changes reflected in-browser, it will flush changes out again to the real DOM. This is called an `update`.
- When React destroys the real DOM element, the Component representation is no longer in the browser view. It is called `unmount`.
- `React.Component` provides some lifecycle hooks as methods to implement during certain times during the lifecycle
	- `mount`
		- `constructor` - called before mount; optional; place to initialize component state
		- `componentWillMount` - called before mount; optional; use constructor instead, unless server-rendering
		- `render` - called during mount; required; returns Component contents to be mounted
		- `componentDidMount` - called after mount; optional; allows access to real DOM element from within Component
	- `unmount`
		- `componentWillUnmount` - called before unmount; optional; allows for cleanup of anything going on in-memory or in DOM before your Component’s day of work has passed


### Resource

- [React Crash Course for Beginners 2021](https://www.youtube.com/watch?v=Dorf8i6lCuk)
- [ReactJS | State in React](https://www.geeksforgeeks.org/reactjs-state-react/)
- [understanding react useEffect hook](https://dev.to/francodalessio/understanding-react-s-useeffect-hook-lbg)

