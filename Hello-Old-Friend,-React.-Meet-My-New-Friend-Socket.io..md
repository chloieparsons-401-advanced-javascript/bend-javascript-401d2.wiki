# Darling, React, please answer the call from Server

When we don't want to rely on cache storage or local storage and may want to, say perhaps, stream then the server will stream data down to the client as soon as it is ready. It is a push to the client instead of a pull from the client.

To get React and Socket.io working together, first one must install one and then the other. I know that may seem like a total "Duh!"moment, but if this is late-night reading then that is my gift to your tired brain. Just like we import useState or useReducer in React, we import our socket.io emitted API at the top of our React JavaScript files. 

## When Would I Want To Use This
Well, right now I am working with a couple of guys on a project that uses a sensor, a server, a database, and user authorization. We are wanting to record real-time data from our sensor for our client. What if we could use Socket.IO to emit a message every 10 seconds and our client listens for and stores that message? That is completely possible when we wire up the ExpressJS server to Socket.IO. That code snippet for the timed recording of data would look something like this: 

```
let interval;
io.on("connection", socket => {
  console.log("New client connected");
  if (interval) {
    clearInterval(interval);
  }
  interval = setInterval(() => getApiAndEmit(socket), 10000);
  socket.on("disconnect", () => {
    console.log("Client disconnected");
  });
});
```
Then we would mount that data to our DOM and database with something along the lines of:

```
import React, { Component } from "react";
import socketIOClient from "socket.io-client";
class App extends Component {
  constructor() {
    super();
    this.state = {
      response: false,
      endpoint: "http://127.0.0.1:4001"
    };
  }
  componentDidMount() {
    const { endpoint } = this.state;
    const socket = socketIOClient(endpoint);
    socket.on("FromAPI", data => this.setState({ response: data }));
  }
  render() {
    const { response } = this.state;
    return (
        <div style={{ textAlign: "center" }}>
          {response
              ? <p>
                The temperature in Florence is: {response} °F
              </p>
              : <p>Loading...</p>}
        </div>
    );
  }
}
export default App;
``` 
