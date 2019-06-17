# Node Events - A quick guide to common terminology
### Or How to Impress During Those Networking Dinner Conversations

Today you will discover some Node.js terminology that will be helpful on your journey as a software developer. Let's do this!

## EventEmitter
* a node.js module that let's us include Event-Driven programming in our project ASAP
```
const EventEmitter = require('events').EventEmitter;
const myEventEmitter = new EventEmitter;
```
## Common Methods with Descriptions
* **addListener(event, listener)**
  - Adds a listener to the end of the listener's array for the specified event. 
  - Does NOT check to see if the listener has already been added (so multiple calls with the same combination of 
    event and listener = multiple listeners added)
  - Returns emitter so calls can be chained

* **on(event, listener)**
  - Adds a listener to the end of the listener's array for the specified event. 
  - Does NOT check to see if the listener has already been added (so multiple calls with the same combination of 
    event and listener = multiple listeners added).
  - Returns emitter so calls can be chained.

* **once(event, listener)**
  - Adds a one time listener to the event. 
  - Only invoked the next time the event is fired and is then removed.
  - Returns emitter so calls can be chained.

* **removeListener(event, listener)**
  - Removes a listener from the listener's array for the specified event. 
  - !!! removeListener changes the array indices in the listener array behind the listener.
  - If multiple listeners were added, then removeListener must be called multiple times to remove them.
  - Returns emitter so calls can be chained.

* **removeAllListeners([event])**
  - Removes all listeners or jus those of the specified event. 
  - !!! It is not a good idea to remove listeners added elsewhere in the code, _especially_ when it's on an 
    emitter you didn't create.
  - Returns emitter so calls can be chained.

* **setMaxListeners(n)**
  - Default prints a warning if more than 10 listeners are added for an event. 
  - This method allows that number to be increased or set to 0 for unlimited.

* **listeners(event)**
  - Returns an array of listeners for a specific event.

* **emit(event, [arg1], [arg2], [...])**
  - Execute each of the listeners in order with the supplied arguments
  - Boolean: returns tru if the event had listeners, false if not.
