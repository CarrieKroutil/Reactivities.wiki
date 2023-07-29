# Axios

Axios is a promise based HTTP client for the browser and node.js - https://github.com/axios/axios. Features advertised:

- Make [XMLHttpRequests](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest) from the browser
- Make [http](https://nodejs.org/api/http.html) requests from node.js
- Supports the [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) API
- Intercept request and response
- Transform request and response data
- Cancel requests
- Automatic transforms for [JSON](https://www.json.org/json-en.html) data
- 🆕 Automatic data object serialization to multipart/form-data and x-www-form-urlencoded body encodings
- Client side support for protecting against [XSRF](https://en.wikipedia.org/wiki/Cross-site_request_forgery) 

## Install

To install, `cd client-app` to install into the `package.json` file by running `npm install axios`. If at the root directory by mistake, a new  `package.json` file and `node-modules` folder will get created that would need to be deleted.

## Example

``` jsx
import React, { useEffect, useState } from 'react';
import logo from './logo.svg';
import './App.css';
import axios from 'axios';

function App() {
 // Hook: useState returns a stateful value, and a function to update it. 
 // More: https://react.dev/reference/react/useState
const [activities, setActivities] = useState([]);
// Note, the above [] inside useState gives our activities prop a default value of an empty list.

// In order to cause a side effect, when app/component is initiaized, need to tell app what to do when loading up. 
// More: https://react.dev/reference/react/useEffect
useEffect(() => {
  // All HTTP methods are available through axios.
  // The get returns a promise, which we need to tell it what to do by chaining on the "then" method,
  //  to put the response back from API into activities state variable.
  axios.get('http://localhost:5000/api/activities')
  .then(response => {
    console.log(response);
    setActivities(response.data)
  })
}, [])
// Note, the above [] empty list dependancy was used to not rerun effect indefinately and only if the list changes.

  return (
    <div className="App">
      <header className="App-header">
        <img src={logo} className="App-logo" alt="logo" />
        <ul>
          {activities.map((activity: any) => (
            <li key={activity.id}>
              {activity.title}
            </li>
          ))}
        </ul>
      </header>
    </div>
  );
  // Note, because activity is not an interface yet, need to define it as any type to resolve compile errors, beware it is not type safe.
}

export default App;
```

# CORS Policy

[Cross-origin resource sharing](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) (CORS) is a mechanism that allows restricted resources on a web page to be accessed from another domain outside the domain from which the first resource was served.

CORS keeps your site safe, and a response header is needed to inform your client app that it is allowed to load data from your API's response object.
