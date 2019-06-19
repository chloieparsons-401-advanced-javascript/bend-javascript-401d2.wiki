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
And of course we all know how cool cheatsheets are and why ever would I not include such sweet bonus content? Without further ado. . . 

```
io.on('connect', onConnect);

function onConnect(socket){

  // sending to the client
  socket.emit('hello', 'can you hear me?', 1, 2, 'abc');

  // sending to all clients except sender
  socket.broadcast.emit('broadcast', 'hello friends!');

  // sending to all clients in 'game' room except sender
  socket.to('game').emit('nice game', "let's play a game");

  // sending to all clients in 'game1' and/or in 'game2' room, except sender
  socket.to('game1').to('game2').emit('nice game', "let's play a game (too)");

  // sending to all clients in 'game' room, including sender
  io.in('game').emit('big-announcement', 'the game will start soon');

  // sending to all clients in namespace 'myNamespace', including sender
  io.of('myNamespace').emit('bigger-announcement', 'the tournament will start soon');

  // sending to a specific room in a specific namespace, including sender
  io.of('myNamespace').to('room').emit('event', 'message');

  // sending to individual socketid (private message)
  io.to(`${socketId}`).emit('hey', 'I just met you');

  // WARNING: `socket.to(socket.id).emit()` will NOT work, as it will send to everyone in the room
  // named `socket.id` but the sender. Please use the classic `socket.emit()` instead.

  // sending with acknowledgement
  socket.emit('question', 'do you think so?', function (answer) {});

  // sending without compression
  socket.compress(false).emit('uncompressed', "that's rough");

  // sending a message that might be dropped if the client is not ready to receive messages
  socket.volatile.emit('maybe', 'do you really need it?');

  // specifying whether the data to send has binary data
  socket.binary(false).emit('what', 'I have no binaries!');

  // sending to all clients on this node (when using multiple nodes)
  io.local.emit('hi', 'my lovely babies');

  // sending to all connected clients
  io.emit('an event sent to all connected clients');

};
```
Lastly, I leave this blog with a final thought. Words have power. They can be sharper than a two-edged sword. They can be kind. They can be explicit. Remember that certain event names are reserved because they have explicit meaning and should not be used as event names in the application being created. 
* error
* connect
* disconnect
* disconnecting
* newListener
* removeListener
* ping
* pong
