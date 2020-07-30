### 1. Checking for authentication

For transitional UI experiece, the app should show a loading indicator while users are being authenticated. Once verified, render the correct route that matches the URL. The routes are <strong><Home></strong>, <strong><Login></strong> and <strong><Signup></strong>. A private one called <strong><Chat></strong>.

The following logic checks for authenticated user.

```
./src/app.jsx

class App extends Component {
  constructor() {
    super();
    this.state = {
      authenticated: false,
      loading: true,
    };
  }
}

export default App;
```

Constructors sets initial state of the app. <strong>componentDidMount<strong> lifecycle hook checks if the user is authenticated. This should be added after contructor;

```jsx
./src/app.jsx

  componentDidMount() {
    auth().onAuthStateChanged(user => {
      if (user) {
        this.setState({
          authenticated: true,
          loading: false
        });
      } else {
        this.setState({
          authenticated: false,
          loading: false
        });
      }
    });
  }
```

Firebase provides an intuitive method called <strong>onAuthStateChanged</strong> that is triggered when the authenticated state changes. We use this to update our initial state. <strong>user</strong> is null if the user< is not authenticated. If the user is <strong>true</strong>, we update authenticated to <strong>true</strong>; else we set it to <strong>false</strong>. We also set loading to <strong>false</strong> either way.

## 2. Sign up with email and password

Users will be able to sign up through email and password. The <strong>helpers</strong> folder contains a set of methods to handle authentication logic. Inside this folder, let’s create a new file called <strong>auth.js</strong> and add this:

```jsx
./src/helpers/auth.js

import { auth } from "../services/firebase";
```

Import the auth module from the service.

```jsx
./src/helpers/auth.js

export function signup(email, password) {
  return auth().createUserWithEmailAndPassword(email, password);
}

export function signin(email, password) {
  return auth().signInWithEmailAndPassword(email, password);
}
```

There are two methods: signup and signin:

* <strong>signup</strong> will create a new user using their email and password. 
* <strong>signin</strong> will log in an existing user created with email and password.

Create our <strong><Signup></strong> page by creating a new file Signup.js file in the containers folder.

```jsx
./src/containters/Signup.js

import React, { Component } from 'react';
import { Link } from 'react-router-dom';
import { signup } from '../helpers/auth';

export default class SignUp extends Component {

  render() {
    return (
      <div>
        <form onSubmit={this.handleSubmit}>
          <h1>
            Sign Up to
          <Link to="/">Chatty</Link>
          </h1>
          <p>Fill in the form below to create an account.</p>
          <div>
            <input placeholder="Email" name="email" type="email" onChange={this.handleChange} value={this.state.email}></input>
          </div>
          <div>
            <input placeholder="Password" name="password" onChange={this.handleChange} value={this.state.password} type="password"></input>
          </div>
          <div>
            {this.state.error ? <p>{this.state.error}</p> : null}
            <button type="submit">Sign up</button>
          </div>
          <hr></hr>
          <p>Already have an account? <Link to="/login">Login</Link></p>
        </form>
      </div>
    )
  }
}
 
```

Form and input fields are bound to a method before the render():

```jsx
./src/containters/Signup.js

constructor(props) {
  super(props);
  this.state = {
    error: null,
    email: '',
    password: '',
  };
  this.handleChange = this.handleChange.bind(this);
  this.handleSubmit = this.handleSubmit.bind(this);
}
```