# Hooks Save The Day!

The is a pretty bold statement, I know, but let's face it - hooks hold keys, cups, backpacks, pictures, coats, gloves, and a myriad of other things. Well, hooks in React work just as hard because React hooks help us manage huge components, duplicated logic, and complex patterns. They do this mighty work by letting us organize the logic inside a component into reusable bits.

## How Does A Hook Do This?

Hooks maintain the top-down structure and composition of React _inside_ a component. Say, what?!?!?!? Yep, inside the component instead of between the components. Let's see this in action.

```

import { useState } from 'react';

export const store = {
  state: {},
  setState(value) {
    this.state = value;
    this.setters.forEach(setter => setter(this.state));
  },
  setters: []
};
  
// Bind the setState function to the store object so 
// we don't lose context when calling it elsewhere
store.setState = store.setState.bind(store);

// this is the custom hook we'll call on components.
export function useStore() {
  const [ state, set ] = useState(store.state);
  if (!store.setters.includes(set)) {
    store.setters.push(set);
  }

  return [ state, store.setState ];
}
```
See that ```useState```? That is how Hooks powerfully organize the logic inside the component. Without hooks, this code would be quite verbose and quite likely a bear to test - and everyone knows the first step in getting devs to write tests is to _make it easy_!

You may have noticed that this code differs from the usual React code because there is an absence of a class and a render function. Hooks actually reduce the number of concepts we have to juggle while writing React apps. They let us always use functions so there is less (ahem) to remember.

One last WOW factor for hooks: their order is the same on every render!