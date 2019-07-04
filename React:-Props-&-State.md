# Free-falling Into React

Feeling a little Tom Petty today so this will be a controlled free-fall (oxymoronic, I know) into React's props and state. Sometimes a little less formal reading is nice, so here are some key takeaways in note format. Enjoy!

## setState
So you set up a state in React but need to change it. What is **the** best way to do that? Well, ```setState()``` of course. Let's look at this JavaScript snippet and it will become more clear.

```
import React, { Component } from 'react';

class Free extends Component {
  constructor(props) {
    super(props)

    state = {
       imFreeFalling: ''
    }
  }
}
```
In ```imFreeFalling```, we are passing an empty string (don't worry about ```props``` - it will be discussed in a bit). To update the state of ```imFreeFalling```, we have to call ```setState()```. It looks something like this (well, exactly, like this):

```
setState({ imFreeFalling: event.target.value })
```
Seems appropriate since the overarching idea here is that we are free falling and do not want to miss our target, or in other words miss changing our state. 

React is great because it takes that value and merges it to the object without any additional effort from us. Think of it as call/response, or x/y, or in/out, or mac/cheese, or parachute/freeFalling. In React, ```state``` and ```setState``` are linked together.

State seems so amazing on the surface and readily understood, but if we slow down about to really look at State we will see that it is wildly complex. It seems _almost_ banal, just exciting enough to keep it interesting, but when we look deeper into state we see that it is very busy doing a lot of heavy lifting while putting on a happy face. I strongly encourage you to study state more on your own, but in the meantime let me leave you with a few pointers on using state correctly.

1. Do NOT modify state directly
   - To modify state, use ```setState()``` as discussed above. Think of state as the frame and setState is how you 
     dress it up, change it, etc. Never mess with the frame. If you do the whole house, car, model, etc. will collapse. Do not be that person.

   - USE ```setState()```. Thank you.

2. States MAY update asynchronously 
   - React may batch multiple ```setState()``` calls into one update to be quick. BUT, since they can be done 
     asynchronously, one cannot rely on their values for calculating the next state.

3. State Updates are Merged 
   - React merges the object provided into the current state.

We did not get a chance to go into props. Props can be anything, they can be an object. One way I think about props is as a butler (it can still be anything, including an object, the butler is but one example). The butler wants to make sure everyone in the house has their needs met and are happy. The butler talks to the mother for the child, the grandparent for the mother, the child for the mother, and so on. The prop(er) butler can make it _seem_ like information is flowing up even though we all know that in React it always flows down. The prop(er) butler can carry objects, strings, arrays, data, primitive data types, and complex data types all without creasing their suit or mussing up those beautiful gloves.