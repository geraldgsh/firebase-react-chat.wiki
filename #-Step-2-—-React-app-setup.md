## Generate boilerplate

### 1. Use <u>create-react-app</u> to bootstrap a new React project. This downloads and installs the necessary packages required for a React application. 

```
$ npm add firebase-react-chat
```

### 2. Git init and push project to repository

```
firebase-react-chat$ git init
firebase-react-chat$  git add .
firebase-react-chat$ git commit -m "First commit"
firebase-react-chat$ git remote add origin remote repository URL
firebase-react-chat$ git push origin master
```

### 3. <u>cd</u> into the project itself and add packages for React Router and Firebase.

```
$ npm add react react-router-dom firebase react-scripts
> core-js@3.6.5 postinstall /mnt/d/Google_Drive/Microverse/6.React/firebase-react-chat/node_modules/@firebase/polyfill/node_modules/core-js
> node -e "try{require('./postinstall')}catch(e){}"

Thank you for using core-js ( https://github.com/zloirock/core-js ) for polyfilling JavaScript standard library!

The project needs your help! Please consider supporting of core-js on Open Collective or Patreon:
> https://opencollective.com/core-js
> https://www.patreon.com/zloirock

Also, the author of core-js ( https://github.com/zloirock ) is looking for a good job -)


> core-js@2.6.11 postinstall /mnt/d/Google_Drive/Microverse/6.React/firebase-react-chat/node_modules/babel-runtime/node_modules/core-js
> node -e "try{require('./postinstall')}catch(e){}"


> core-js@3.6.5 postinstall /mnt/d/Google_Drive/Microverse/6.React/firebase-react-chat/node_modules/core-js
> node -e "try{require('./postinstall')}catch(e){}"


> core-js-pure@3.6.5 postinstall /mnt/d/Google_Drive/Microverse/6.React/firebase-react-chat/node_modules/core-js-pure
> node -e "try{require('./postinstall')}catch(e){}"


> protobufjs@6.10.1 postinstall /mnt/d/Google_Drive/Microverse/6.React/firebase-react-chat/node_modules/protobufjs
> node scripts/postinstall

+ react-router-dom@5.2.0
+ firebase@7.17.1
added 544 packages from 204 contributors, removed 146 packages, updated 1400 packages and audited 1953 packages in 391.073s

$ npm add firebase

+ firebase@7.17.1
removed 11 packages, updated 7 packages and audited 1952 packages in 28.167s
```

### 4. Start the app with the following command;

```
npm start
```

### 5. The page should load like below;

![](https://css-tricks.com/wp-content/uploads/2020/03/m0f3daT8-1000x590.png)

### 6. Default folder structure looks like below;

![](https://css-tricks.com/wp-content/uploads/2020/03/vc0fDMX8.png)

### 7. New folder structure should look like this;

![](https://css-tricks.com/wp-content/uploads/2020/03/logku1nk-2.png)

* <strong>/components</strong>: contains reusable widgets used in different pages
* <strong>/helpers</strong>: a set of reusable functions
* <strong>/containers</strong>: the app views
* <strong>/services</strong>: third-party services that we’re using (e.g. Firebase)
* <strong>App.js</strong>: the root component

```
firebase-react-chat
├── node_modules
├── public
│   ├── favicon.ico
│   ├── index.html
│   └── manifest.json
├── src
│   ├── assets
│   │   └── styles.css
│   ├── components
│   │   ├── Footers.jsx
│   │   └── Header.jsx	
│   ├── containers
│   │   ├── Chat.jsx
│   │   ├── Home.jsx
│   │   ├── Login.jsx
│   │   └── Signup.jsx
│   ├── helpers
│   │   ├── auth,.sx
│   │   └── db.jsx
│   ├── reducers
│   │   └── firebase.js
│   ├── App.jsx
│   ├── index.jsx
│   ├── service.Worker.js
│   └── setupTest.js
│
├── .eslintrc.json
├── .gitignore
├── .stickler.yml
├── README.md
├── package.json
└── firebase.json
```

### 8. Anything else in the folder is unnecessary for this project and can safely be removed.

### 9. Import and initialize Firebase using the configuration details from Firebase dashboard. Then, export the authentication and database modules.

```jsx
./src/services/firebase.jsx

import firebase from "firebase/app";
import "firebase/auth";
import "firebase/database";
const config = {
  apiKey: <key>,
  authDomain: "<app-name>.firebaseapp.com",
  databaseURL: "https://<app-name>.firebaseio.com"
};

firebase.initializeApp(firebaseConfig);
firebase.analytics();

export const auth = firebase.auth;
export const db = firebase.database();
```

### 10. Import our dependencies in src/App.js

```jsx
src/App.js

import React, { Component } from "react";
import {
  Route,
  BrowserRouter as Router,
  Switch,
  Redirect
} from "react-router-dom";
import Home from "./containers/Home";
import Chat from "./containers/Chat";
import Signup from "./containers/Signup";
import Login from "./containers/Login";
import { auth } from "./services/firebase";
import './assets/styles.css';
```

Block above are ES6 imports. React imports and other packages needed to build out the app. Containers are also imported to be configured in router later.

### 11. Set up routes

The app will have public routes (accessible without authentication) and a private route (accessible only with authentication). Since React doesn’t provide a way to check the authenticated state, create higher-order components (HOCs) for both types of routes.

HOCs will:

* wrap a <Route>,
* pass props from the router to the <Route>,
* render the component depending on the authenticated state, and
* redirect the user to a specified route if the condition is not met
* Let’s write the code for our <PrivateRoute> HOC.

<strong><PrivateRoute><strong> HOC as below;

```jsx
src/App.js

function PrivateRoute({ component: Component, authenticated, ...rest }) {
  return (
    <Route
      {...rest}
      render={props =>
        authenticated === true ? (
          <Component {...props} />
        ) : (
            <Redirect
              to={{ pathname: "/login", state: { from: props.location } }}
            />
          )
      }
    />
  );
}
```

It receives three props: the component to render if the condition is true, the authenticated state, and the ES6 spread operator to get the remaining parameters passed from the router. It checks if authenticated is true and renders the component passed, else it redirects to <strong>/login</strong>.

```jsx
src/App.js

function PublicRoute({ component: Component, authenticated, ...rest }) {
  return (
    <Route
      {...rest}
      render={(props) => authenticated === false
        ? <Component {...props} />
        : <Redirect to='/chat' />}
    />
  )
}
```

The <strong><PublicRoute></strong> is pretty much the same. It renders public routes and redirects to the <strong>/chat</strong> path if the authenticated state becomes true. Uuse the HOCs in render method with App function:

```jsx
src/App.js

render() {
  return this.state.loading === true ? <h2>Loading...</h2> : (
    <Router>
      <Switch>
        <Route exact path="/" component={Home}></Route>
        <PrivateRoute path="/chat" authenticated={this.state.authenticated} component={Chat}></PrivateRoute>
        <PublicRoute path="/signup" authenticated={this.state.authenticated} component={Signup}></PublicRoute>
        <PublicRoute path="/login" authenticated={this.state.authenticated} component={Login}></PublicRoute>
      </Switch>
    </Router>
  );
}

```

### 11. Hide API Keys

When create a React app with create-react-app, env variables will become a part of the build.

#### a. Create a file called .env in the root of your project’s directory.

Here’s the app’s tree:

```
- firebase-react-chat
  - node_modules
  - public
  - src
  - .env         <-- create it here
  - .gitignore
  - package-lock.json
  - package.json
```

#### b. Inside the .env file, `create an API key name of choice and assign it.

** Prefix REACT_APP_ is mandatory

```
// .env

REACT_APP_API_KEY=your_api_key  <-- yes!
// Example:
// REACT_APP_API_GKEY=123456 <-- without "" or ''
```

#### c. Add the .env file to .gitignore file.

```
// .gitignore

# api keys
.env       <-- add this line
```

#### d. Add variable in target file

```
./src/services/firebase.jsx

.
.
const config = {
  apiKey: process.env.REACT_APP_API_GKEY,
.
.

```