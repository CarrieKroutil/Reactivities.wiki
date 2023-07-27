# Why React

- React was created by Facebook and is used across many companies and is highly loved by developers. 
- It is fast by using a virtual DOM, that maintains a representation of the DOM in memory. 
- As well as easy to learn as it is just a library, not a framework. 
    - The downside though is when needing to do something significant, like adding forms then you need to pull in a forms package of choice.
- Just returns Javascript or Typescript like this app's use case.

# React Concepts

Below are specific concepts that make React unique. 

## React Components

React believes that a component should be self-contained with all needed JS, HTML, and CSS to behave and look as desired which makes it very portable to be reused across the app. Each component can maintain its own state, which can be passed down as Props (properties) to child components. Functions can also be passed down to child components, which can affect the state in the parent component.

## Virtual DOM

DOM (domain object model) is represented as a tree data structure and any changes require it to all be re-rendered to take effect, like when using JQuery for example. However, React uses the concept of a virtual DOM, which is a representation of the UI kept in memory and synced with the real DOM by React. Code tells react what state to be in, which tells the virtual DOM, and only the changes (diffs) are applied to the actual DOM which is what makes it very fast.

## One-Way Binding

One-way binding means data can only flow from the react component to the virtual DOM to the DOM, and cannot flow in the opposite direction like other libraries can. The benefit to this is it is less error-prone and gives the developer more control over the data, as well as easier to debug by only needing to drill into the component itself and not the view of the data in the template where the HTML input on the form might be. To debug in React when a user is typing into an input field, can use the onchange event in React to track of the state for that particular input.

## JSX

Looks like HTML with a few differences, and is effectively Javascript. Basically, it is a sugar coating on Javascript to make it look like HTML, which makes it easy for devs to learn React if you already know Javascript.

## React Hooks

Function components that allow the ability to hook into React state and lifecycle events of a component. Older versions of React used classes, but the concept has been replaced with hooks.

- `useState()` hook tracks the state inside the component itself.
- `useEffect()` hook allows the ability to hook into the lifecycle events inside a component, used when mounted, initialized, or unmounted. 
    - This adds a side effect to function so that something happens when the component mounts
- `useWhateverWeWant()` hook for example is custom to reuse state and hooks between components.

``` jsx
import React, { useState } from 'react';

function Example() {
// Declare a new state variable, which we'll call "count"
const [count, setCount] = useState(0);

useEffect(() => {
// Update the document title using the broswer api
document.title = `You clicked ${count} times.`;
});

return (
  <div>
    <p>You clicked {count} times.</p>
    <button onClick{() => setCount(count + 1)}>
    Click me
    </button>
  </div>
}
```

# Typescript Concepts

- Strong typing, helps catch silly mistakes ahead of time.
- Object oriented
- Better intellisense (use VS Marketplace Link: https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-typescript-next)
- Access modifiers (removed when compiled into JS to just help at write time)
