# React, React, Oh Mighty React!

### What Is React?

React is a JavaScript library. If you have heard how React was created by Facebook and are a huge Facebook fan, please do not dive right into React out of fandom. You really should have a working knowledge of Javascript so that you save yourself from the serious frustration of trying to learn two things at the same time.

### How Does React Pull Off Looking Both Like JavaScript and HTML?

```
const element = <h1>Hello, world!</h1>;
```
This variable declaration is an example of what React looks like. It is actually called JSX and is a syntax extension of JavaScript. So it is, in plain speaking, JavaScript syntax extended to describe what the user interface should look like. JSX is still full throttle JavaScript.

See, React is inclusive. It recognizes that rendering logic is inherently coupled with other user interface (UI) logic. React considers how events are handled, how the state changes over time, and how the data is being setup for rendering. Instead of separating technologies, React separates _concerns_. When it separates concerns, it does so with components - a loose coupling link between the markup and logic.

Please do not be mislead. React does not require JSX to function properly, but JSX is a good visual when working with UI inside JS code. JSX also empowers React to show more useful error and warning messages. 

### JSX and Curly Braces

Any valid JS expression can go inside curly braces in JSX. Look at these to examples:
```
const name = 'Chloie May Parsons';
const element = <h1>Hello, {name}</h1>;

ReactDOM.render(
  element,
  document.getElementById('root')
);
```
```
function formatName(user) {
  return user.firstName + ' ' + user.lastName;
}

const user = {
  firstName: 'Harper',
  lastName: 'Perez'
};

const element = (
  <h1>
    Hello, {formatName(user)}!
  </h1>
);

ReactDOM.render(
  element,
  document.getElementById('root')
);
```
Technically, the ```const element``` script could be in one line, but by spreading JSX over multiple lines readability is improved and the parenthesis avoid pitfalls like automatic semicolon insertion. Oh, and also know that the JS expression written in JSX is **still** an expression.

Well, that is all I have today folks. Tune into the next installment for more exciting adventures in React! See you next time.