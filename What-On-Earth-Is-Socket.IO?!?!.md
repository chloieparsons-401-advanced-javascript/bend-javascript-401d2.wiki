# A Crash Course In Socket.IO

## WHAT Socket.IO is

Socket.IO is a JavaScript library for real-time web applications that enables real-time, two-way communication between web clients and servers. The two parts are the client-side library that runs in the browser and the server-side library for node.js. They have an identical API. Socket.IO is one of the most heavily depended on libraries on NPM.

What is real-time? Real-time applications function within a period that the user feels is immediate or current. Fpr real world exmaples, we can think of push notifications, instant messages, google docs, online gaming, Trello boards, GitHub, etc.

## WHAT Socket.IO isn't

Socket.IO is not a WebSocket implementation, it uses WebSocket as a transport when possible.

## WHY Socket.IO

Sockets are the traditional solution to the slower method of PHP. By providing two-way communication between the client and server the server is able to push messages to the client whenever an event occurs. It allows you to emit and create custom events like this one: 

```
// note, io(<port>) will create a http server for you
var io = require('socket.io')(80);

io.on('connection', function (socket) {
  io.emit('this', { will: 'be received by everyone'});

  socket.on('private message', function (from, msg) {
    console.log('I received a private message by ', from, ' saying ', msg);
  });

  socket.on('disconnect', function () {
    io.emit('user disconnected');
  });
});
```
