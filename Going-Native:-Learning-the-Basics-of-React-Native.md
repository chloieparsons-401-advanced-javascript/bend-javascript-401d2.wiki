# Going React Native And Not Lookin' Back!

Well the time has come for our inglorious journey to begin winding down. Today marks nine days left in the DevStation journey. We started with 198 days to go and here we are with 5% +/- to go. Time is slipping away oh so fast, senior-itis is running rampant, and everyone is getting ants in their pants to start with their apprenticeships and get some sweet moolah rolling in. Before we depart and run head-first into growing our careers in a new paradigm, let's wrap up with some interesting, fun, and new concepts - like React Native.

Before we start wailing at the thought of pushing more into our weary brains, let's first take a deep breath at this thought: React Native is just like React, but uses native components instead of web components as building blocks. Think React meets JSX meets CSS-like monikers. This is better with a visual, so here goes:

```
import React from 'react';
import { text, view } from 'react-native';

export default class HelloWorldHereWeCome extends Component {
  render(){
    return (
      <View style={{ flex: 1, justifyContent: "center", alignItems: "center", color: "orange" }}>
        <Text>Hello, World! Here we come!!!!</Text>
      </View>
    );
  }
}
```
That all looks so familiar, doesn't it? What?!? Not quite, you say? Well, that is true. See we are bringing the hint of CSS into our App.js (this file is App.js for our convo) code. However, where CSS uses hyphens, React Native employs camel-casing. If you are the type of person that sees your rendered code even as you type it up, this is so perfect for you! If you are one step ahead in your mind when it comes to styling your app, you can get it in the code base so A) you don't forget it and B) you don't waste precious brain space remembering it, and C) you don't have to slow down to go old school with pen and paper to record the idea. Could life get any better than that in this very moment? Maybe, but I am not 100% sure.

So to clarify. . . . This is part of the JavaScript standard, but not all browsers are on-board with it YET. 'Yet' is such a hopeful word, yes? In the meantime, know that (in React) JSX lets us write our markup language inside the code. It is not quite a 1:1 with HTML. For example, ```View``` is like a ```<div>``` or ```<span>``` and ```<Text>``` is a built-in component that displays some text. The documentation for all this stuff is quite solid. I encourage you to dive in - you won't regret it!

