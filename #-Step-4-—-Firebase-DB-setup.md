## 1. Reading data from Firebase

Firebase has two types of databases: A product they call Realtime Database and another called Cloud Firestore. Both databases are NoSQL-like databases, meaning the database is structured as key-value pairs. The app will use the Realtime Database.

![](https://i0.wp.com/css-tricks.com/wp-content/uploads/2020/03/BGJK2cZo.png?w=987&ssl=1)

This is the structure for the app. It have a root node chats with children nodes. Each child has a content, timestamp, and user ID. One of the tabs is Rules which to set permissions on the contents of the database.

![](https://i2.wp.com/css-tricks.com/wp-content/uploads/2020/03/JXdxou3Q.png?w=979&ssl=1)

Firebase database rules are defined as key-value pairs. Here, set rules to allow only authenticated users to read and write to the chat node.

Write code to read from the database. First, create a new file called Chat.js  in the pages  folder and add this code to import React, Firebase authentication, and Realtime Database:

```jsx
/src/pages/Chat.js

import React, { Component } from "react";
import { auth } from "../services/firebase";
import { db } from "../services/firebase"
```

Define the initial state of the app:

```jsx
/src/pages/Chat.js

export default class Chat extends Component {
  constructor(props) {
    super(props);
    this.state = {
      user: auth().currentUser,
      chats: [],
      content: '',
      readError: null,
      writeError: null
    };
  }
  async componentDidMount() {
    this.setState({ readError: null });
    try {
      db.ref("chats").on("value", snapshot => {
        let chats = [];
        snapshot.forEach((snap) => {
          chats.push(snap.val());
        });
        this.setState({ chats });
      });
    } catch (error) {
      this.setState({ readError: error.message });
    }
  }
}
```

The real main logic takes place in <strong>componentDidMount. db.ref("chats")</strong> is a reference to the chats path in the database. We listen to the value event which is triggered anytime a new value is added to the chats node. What is returned from the database is an array-like object that we loop through and push each object into an array. Then, we set the chats state variable to our resulting array. If there is an error, we set the <strong>readError</strong> state variable to the error message.

One thing to note here is that a connection is created between the client and Firebase database because we used the <strong>.on()</strong> method. This means any time a new value is added to the database, the client app is updated in real-time which means users can see new chats without a page refresh.

After <strong>componentDidMount</strong>, render chats like so:

```jsx
/src/pages/Chat.js

render() {
  return (
    <div>
      <div className="chats">
        {this.state.chats.map(chat => {
          return <p key={chat.timestamp}>{chat.content}</p>
        })}
      </div>
      <div>
        Login in as: <strong>{this.state.user.email}</strong>
      </div>
    </div>
  );
}
```
This renders the array of chats. It render the email of the currently logged in user.

## 2 . Writing data to Firebase

At the moment, users can only read from the database but are unable to send messages. A form is needed with an input field that accepts a message and a button to send the message to the chat.

Modify the markup like so:

```jsx
/src/pages/Chat.js

return (
    <div>
      <div className="chats">
        {this.state.chats.map(chat => {
          return <p key={chat.timestamp}>{chat.content}</p>
        })}
      </div>
      {# message form #}
      <form onSubmit={this.handleSubmit}>
        <input onChange={this.handleChange} value={this.state.content}></input>
        {this.state.error ? <p>{this.state.writeError}</p> : null}
        <button type="submit">Send</button>
      </form>
      <div>
        Login in as: <strong>{this.state.user.email}</strong>
      </div>
    </div>
  );
}
```

A form with an input field and a button was added. The value of the input field is bound to state variable <strong>content</strong> and call <strong>handleChange</strong> when its value changes.

```jsx
/src/pages/Chat.js

handleChange(event) {
  this.setState({
    content: event.target.value
  });
}
```

<strong>handleChange</strong> gets the value from the input field and sets state variable. To submit the form, call <strong>handleSubmit</strong>:

```jsx
/src/pages/Chat.js

async handleSubmit(event) {
  event.preventDefault();
  this.setState({ writeError: null });
  try {
    await db.ref("chats").push({
      content: this.state.content,
      timestamp: Date.now(),
      uid: this.state.user.uid
    });
    this.setState({ content: '' });
  } catch (error) {
    this.setState({ writeError: error.message });
  }
}
```

Set any previous errors to <strong>null</strong>. We create a reference to the chats node in the database and use <strong>push()</strong> to create a unique key and pushed the object to it.

As always, bind methods to the component:

```jsx
/src/pages/Chat.js

constructor(props) {
  // ...
  this.handleChange = this.handleChange.bind(this);
  this.handleSubmit = this.handleSubmit.bind(this);
}
```