# The Node Cheat Sheet Part Two!

Yesterday we talked about how to make you look super suave (or geeky, take your pick) at a swanky dinner for programmers with our first installment of the Node Cheat Sheet.  Today, we are going to look at Class Methods, Events, drop some example code, and blow your mind. If time permits, we may even toss in a few bonus Node paths specific to Class: EventEmitter. Doesn't that sound drool worthy? Let's do this thing!

## Class Methods with Descriptions
* **listenCounter(emitter, event)**
  - Returns the number of listeners for a given event. (That sounds useful!)

## Events with Descriptions
* **newListener(event, listener)**
  - Event = a string noting the event name
     - Emitted any time a listener is added
     - When triggered, the listener may not have been added yet to the array of listeners for the event
  - Listener = the event handler function
     - Not always added to the array of listeners for the event _before_ the event is triggered

* **removeListener(event, listener)**
  - Event = a string noting the event name
     - Emitted any time a listener is removed
     - When triggered, the listener may not have been removed yet to the array of listeners for the event
  - Listener = the event handler function
     - Not always removed from the array of listeners for the event _before_ the event is triggered

Before we move onto a few bonus Node Emitter properties, take a look at this swanky bit of example code. You will need read yesterday's blog post for an explanation of properties that are not listed above. 

```
var events = require('events');
var eventEmitter = new events.EventEmitter();

// listener #1
var listner1 = function listner1() {
   console.log('listner1 executed.');
}

// listener #2
var listner2 = function listner2() {
   console.log('listner2 executed.');
}

// Bind the connection event with the listner1 function
eventEmitter.addListener('connection', listner1);

// Bind the connection event with the listner2 function
eventEmitter.on('connection', listner2);

var eventListeners = require('events').EventEmitter.listenerCount
   (eventEmitter,'connection');
console.log(eventListeners + " Listner(s) listening to connection event");

// Fire the connection event 
eventEmitter.emit('connection');

// Remove the binding of listner1 function
eventEmitter.removeListener('connection', listner1);
console.log("Listner1 will not listen now.");

// Fire the connection event 
eventEmitter.emit('connection');

eventListeners = require('events').EventEmitter.listenerCount(eventEmitter,'connection');
console.log(eventListeners + " Listner(s) listening to connection event");

console.log("Program Ended.");
```
Now say you name this file nodeCheatSheet.js, then you would run the file using:
```
$ node nodeCheatSheet.js
```
And you can see the output from the code you ran.
```
2 Listner(s) listening to connection event
listner1 executed.
listner2 executed.
Listner1 will not listen now.
listner2 executed.
1 Listner(s) listening to connection event
Program Ended.
```
### Bonus Content
Take this event property and look it up on nodejs.org. Post your thoughts below!

* **emitter.once(eventName, listener)**
  - Returns the event emitter so it can be chained
  - Adds a one time listener function to the event named ```eventName```
  - When ```eventName``` is trigger, the listener is removed and then invoked

