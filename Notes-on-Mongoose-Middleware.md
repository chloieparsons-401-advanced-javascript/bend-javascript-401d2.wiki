## My notes on Middleware for future reference

### **Pre & Post Hooks**
* middleware functions that are passed control during async function execution
* good for complex validation, removing dependent docs, async defaults, and async tasks that a certain action triggers

**Pre Hooks**
* execute one after another _when_ each middleware calls next(); 
* if no next(); then use return pattern to stop execution
* Example 

```var schema = new Schema(..);
schema.pre('save', function(next) {
  if (foo()) {
    console.log('calling next!');
    // `return next();` will make sure the rest of this function doesn't run
    /*return*/ next();
  }
  // Unless you comment out the `return` above, 'after next' will print
  console.log('after next');
});
```
## _Errors in Pre-Hooks_
* If a pre hook throws an error, mongoose will not execute either that hooked function or any subsequent middleware.
* To cover errors, mongoose passes an error to the callback and/or reject the returned promise. This is an example: 

```
schema.pre('save', function(next) {
  const err = new Error('something went wrong');
  // If you call `next()` with an argument, that argument is assumed to be
  // an error.
  next(err);
});

schema.pre('save', function() {
  // You can also return a promise that rejects
  return new Promise((resolve, reject) => {
    reject(new Error('something went wrong'));
  });
});

schema.pre('save', function() {
  // You can also throw a synchronous error
  throw new Error('something went wrong');
});

schema.pre('save', async function() {
  await Promise.resolve();
  // You can also throw an error in an `async` function
  throw new Error('something went wrong');
});

// later...

// Changes will not be persisted to MongoDB because a pre hook errored out
myDoc.save(function(err) {
  console.log(err.message); // something went wrong
});
```
## **Post Hooks **
* post is executed after the hooked method and all of the pre hooks have completed
* post can take parameters and if there are at least 2, mongoose assumes the second parameter is a next() to call to trigger the next middleware in the sequence
Ex.
 
```
// Takes 2 parameters: this is an asynchronous post hook
schema.post('save', function(doc, next) {
  setTimeout(function() {
    console.log('post1');
    // Kick off the second post hook
    next();
  }, 10);
});

// Will not execute until the first middleware calls `next()`
schema.post('save', function(doc, next) {
  console.log('post2');
  next();
});
```
