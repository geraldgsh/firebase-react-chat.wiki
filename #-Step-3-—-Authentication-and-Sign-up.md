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
