# Who Da Thunk That . . .

That a 'thunk' is just a function BUT it is a function that is returned by another function. That seems wildly simple, doesn't it? Check out this code snippet:

```
function dinnerTime_function(){
  return function thunk() {
    console.log('Time to eat!');
  };
}
```
This is a super familiar pattern - we just have never thought about it as a 'thunk' because we did not know about 'thunk'.

## Thunk and Redux

We know that Redux uses 'actions', 'reducers', and 'middleware'. Actions are just objects and Redux mandates they have a 'type' property at the minimum. Other than that, you can contain whatever you want. Like 'meal' property because it is dinner time here and I am hungry. 

So actions are boring. Reducers are supposed to be 'pure' (like they DO NOT change anything outside their scope). What to do if we want to DO something?

We put the action inside a function.

The function is the 'thunk' and it loves to DO.

The most loveable thing about 'thunk'? Check out the entire redux-thunk library here (if there was ever a time for a code that brings a black curtain across the screen for a "Voila!" moment this is it):

```
function createThunkMiddlware(extraArgument) {
  return({ dispatch, getState }) => next => action => {
    //This gets called for every action dispatched
    //If it is a function, call it like you own it!
   if(typeof action === 'function') {
     return action(dispatch, getState, extraArgument);
   }
      //Otherwise, just continue processing this action as usual
   return next(action);
  };
}

const thunk = createThunkMiddleware();
thunk.withExtraArgument = createThunkMiddleware;

export default thunk;

```

Have you ever seen such a wee but powerful library!?!

There is one serious caveat that you must, MUST, **MUST** remember. Wrap ```thunk``` likes this ```applyMiddleware(thunk)``` or ```thunk``` just won't work. It belongs with ```applyMiddleware``` like peanut butter goes with bananas.

While you go dispatch functions to do whatever you need to your heart's abandon, I am going to get my grub on. 