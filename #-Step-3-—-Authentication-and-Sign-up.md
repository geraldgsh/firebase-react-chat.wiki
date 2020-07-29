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


