# Namespaces

That's right! Socket.io allows you to namespace your sockets.

## What is Namespace?!?

I'm so glad you asked. Namespace is essentially assigning different endpoints or paths to your socket. This saves resources like TCP connections while at the same time separating concerns within the app by creating separation in communication channels. 

## Default Namespace

Default namespace is ```/``` and it is default socket.io client connection and where the server listens to by default. See the sample below for the namespace ```io```, note the two different forms. These will both do the same thing and emit all the sockets connected to ```/```.

```
io.sockets.emit('hello', 'hola'); //to be chatty
io.emit('hello', 'hola'); //to be succinct
```

Each namespace emits a ```connection``` event that receives each ```socket`` instance as a parameter, like this:

```
io.on('connection', function(socket) {
  socket.on('disconnect', function() { 
  });
});
```

## Customization
Isn't life just better with customization? I happen to think so. Socket.IO thinks so too. To set up a custom namespace you have to call out the ```of``` function on the server-side.

```
const makeItMine = io.of('/my-custom-namespace');
makeItMine.on('connection', function(socket) {
  console.log('connection made');
});

makeItMine.emit('hi', 'everyone!');
```

Then to complete the circuit, on the client-side tell Socket.io client to connect to the namespace you created.

```
const socket = io('/my-custom-namespace');
