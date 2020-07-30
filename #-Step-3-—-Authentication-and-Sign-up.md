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

Constructors sets initial state of the app. <strong>componentDidMount</strong> lifecycle hook checks if the user is authenticated. This should be added after contructor;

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

Set the initial state of the container. Bind the handleChange and handleSubmit methods to the component’s this scope.

```jsx
./src/containters/Signup.js

handleChange(event) {
  this.setState({
    [event.target.name]: event.target.value
  });
}
```

Add the <strong>handleChange</strong> method that input fields are bound to. The method uses computed properties to dynamically determine the key and set the corresponding state variable.

```jsx
./src/containters/Signup.js

async handleSubmit(event) {
  event.preventDefault();
  this.setState({ error: '' });
  try {
    await signup(this.state.email, this.state.password);
  } catch (error) {
    this.setState({ error: error.message });
  }
}
```

For handleSubmit, default behavior for form submissions (which simply reloads the browser, among other things) is prevented. Method also clears up the error state variable, then using the signup() method imported from helpers/auth to pass the email and password entered by the user.

If the registration is successful, users get redirected to the /Chats route. This is possible with the combination of onAuthStateChanged and the HOCs. If registration fails, set the error variable which displays a message to users.

### 3. Authenticating users with email and password

The login page is identical to the signup page. The only difference is the the <strong>signin</strong> method from the helpers. That said, create another new file in the pages directory, this time called <strong>Login.js</strong>, with the following code:

```jsx
./src/pages/Login.js

import React, { Component } from "react";
import { Link } from "react-router-dom";
import { signin, signInWithGoogle, signInWithGitHub } from "../helpers/auth";

export default class Login extends Component {
  constructor(props) {
    super(props);
    this.state = {
      error: null,
      email: "",
      password: ""
    };
    this.handleChange = this.handleChange.bind(this);
    this.handleSubmit = this.handleSubmit.bind(this);
  }

  handleChange(event) {
    this.setState({
      [event.target.name]: event.target.value
    });
  }

  async handleSubmit(event) {
    event.preventDefault();
    this.setState({ error: "" });
    try {
      await signin(this.state.email, this.state.password);
    } catch (error) {
      this.setState({ error: error.message });
    }
  }

  render() {
    return (
      <div>
        <form
          autoComplete="off"
          onSubmit={this.handleSubmit}
        >
          <h1>
            Login to
            <Link to="/">
              Chatty
            </Link>
          </h1>
          <p>
            Fill in the form below to login to your account.
          </p>
          <div>
            <input
              placeholder="Email"
              name="email"
              type="email"
              onChange={this.handleChange}
              value={this.state.email}
            />
          </div>
          <div>
            <input
              placeholder="Password"
              name="password"
              onChange={this.handleChange}
              value={this.state.password}
              type="password"
            />
          </div>
          <div>
            {this.state.error ? (
              <p>{this.state.error}</p>
            ) : null}
            <button type="submit">Login</button>
          </div>
          <hr />
          <p>
            Don't have an account? <Link to="/signup">Sign up</Link>
          </p>
        </form>
      </div>
    );
  }
}
```

When the user successfully logs in, they’re redirected to /chat.

## 4. Authenticating with a Google account

Firebase allows us to authenticate users with a valid Google account. Add a new method to <strong>helpers/auth.js</strong> to handle Google authentication.

```jsx
./src/helpers/auth.jsx

export function signInWithGoogle() {
  const provider = new auth.GoogleAuthProvider();
  return auth().signInWithPopup(provider);
}

```
Here is an instance of the <strong>GoogleAuthProvider</strong>. Then call <strong>signInWithPopup</strong> with the provider as a parameter. When this method is called, a pop up will appear and take the user through the Google sign in flow before redirecting them back to the app. 

Import the method;

```jsx
./src/containers/login.jsx

import { signin, signInWithGoogle, signInWithGitHub } from "../helpers/auth";

```

Add a button to trigger the method, just under the Sign up button:

```jsx
./src/containers/login.jsx

<p>You can also log in with any of these services</p>
<button className="btn btn-danger mr-2" type="button" onClick={this.googleSignIn}>
  Sign in with Google
</button>
```

Add the onClick handler:

```jsx
./src/containers/login.jsx

async googleSignIn() {
  try {
    await signInWithGoogle();
  } catch (error) {
    this.setState({ error: error.message });
  }
}
```

Bind the handler to the component:

```jsx
./src/containers/login.jsx

constructor() {
  // ...
  this.githubSignIn = this.githubSignIn.bind(this);
}

```

When the button is clicked, it takes users through the Google sign in flow and, if successful, the app redirects the user to the chat route.

## 5. Authenticating with a GitHub account

Add a new method to <strong>helpers/auth.js</strong>:

```jsx
./src/helpers/auth.js 

export function signInWithGitHub() {
  const provider = new auth.GithubAuthProvider();
  return auth().signInWithPopup(provider);
}
```

Similar to the Google sign in interface,create a <strong>GithubAuthProvider</strong>. Then, we’ll call <strong>signInWithPopup</strong> with the provider.

In <strong>pages/Signup.jsx</strong>, we update our imports to include the <strong>signInWithGitHub</strong> method:

```jsx
./src/containers/Signup.js

import { signup, signInWithGoogle, signInWithGitHub } from "../helpers/auth";
```

Add a button for GitHub sign up:

```jsx
./src/containers/Signup.js

<button className="btn btn-secondary" type="button" onClick={this.githubSignIn}>
  Sign up with GitHub
</button>
```

Add a click handler for the button which triggers the GitHub sign up flow:

```jsx
./src/containers/Signup.js

async githubSignIn() {
  try {
    await signInWithGitHub();
  } catch (error) {
    this.setState({ error: error.message });
  }
}
```

Bind the handler to the component:

```jsx
./src/containers/Signup.js

constructor() {
  // ...
  this.githubSignIn = this.githubSignIn.bind(this);
}

```