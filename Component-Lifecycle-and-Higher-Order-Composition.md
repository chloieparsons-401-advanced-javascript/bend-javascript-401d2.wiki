Today is July 4th and I want to wish all who read this a happy Independence Day. As we celebrate our independence from Great Britain with friends, family, barbecue, fireworks, and parades, let us not forget those who are paving the way for our independence from analog technology. To that end, we will continue our discuss on React and will dive into Component Composition today.

Let's have a quick recap of what we have learned so far in React first.

## The Component Lifecycle

The component lifecycle details the life of a component, from birth to maturity to death. A very good diagram showing the component lifecycle can be found here:[Component Lifecycle](http://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/). 

A component can only be in one stage at a time, just like humans can only be in one stage at a time. The component starts with mounting, progresses into updating and lingers there doing its updating until is is removed from the virtual DOM. Then it goes into the unmounting phase and is removed from the DOM.

Component is written => component is mounted to the virtual DOM => it works and keeps working (updating continually) => gets unmounted from the virtual DOM => gets removed from the DOM

Because the component is a 'living' thing, the lifecycle methods allow us to run code at specific times in the the life of the component or to react to changes in its life. 

## Higher-Order Components (HOC)

From the React docs: 
    - A higher-order component is a function that takes a component and returns a new component

This is a bit different than what we are used to since we have not yet done the HOC cycle in any of our labs. This should be coming up shortly as it seems to be a bit more Redux related. Redux's ```connect``` function, for example, returns a HOC. Check out this code snippet (planting some seeds here. . . a deep understanding is not yet required)

```const hoc = connect(state => state)const WrappedComponent = hoc(SomeComponent)```

Calling ```connect``` gets us a higher-order component back that we can use to wrap a component - then we just pass the component to the HOC and start using the component the HOC returns. WOW!!!!

So WHY do we do this??? Well HOCs let us abstract shared logic between components into a single overarching component. Think of it as a family structure with hierarchy. The parents have, say 5 kids. The parents know about a trip to a noteworthy California theme park, but, to maintain peace in the home, do not tell the 5 kids of the trip until the day it happens. HOC lets us keep the regular component doing their simple thing yet still provides authentication for them. Checkout this code example:
```
class App extends React.Component {
  constructor(props) {
    super(props)
    
    this.state = {
      isLoggedIn: false
    }
  }
  
  toggleAuth = () => {
    this.setState((prevState, props) => ({ isLoggedIn: !prevState.isLoggedIn }))
  }

  
  render() {
    const { isLoggedIn } = this.state
    return (
      <div>
        <button onClick={this.toggleAuth}>{isLoggedIn ? 'Logout' : 'Login' }</button>
        <WrappedOne isLoggedIn={isLoggedIn} />
        <WrappedTwo isLoggedIn={isLoggedIn} />
        <WrappedThree isLoggedIn={isLoggedIn} />
      </div>
    );
  }
}

function AuthWrapper(WrappedComponent) {
  return class extends React.Component {
    render() {
      if (this.props.isLoggedIn) {
        return <WrappedComponent {...this.props} />
      }
      return <p>You're not logged in ☹️</p>
    }
  }
}

class RegularComponent extends React.Component {
  render() {
    return <p>hi</p>
  }
}

class OtherRegularComponent extends React.Component {
  render() {
    return <p>hello</p>
  }
}

const FunctionalComponent = () => (<p>Hi There</p>)

const WrappedOne = AuthWrapper(RegularComponent)
const WrappedTwo = AuthWrapper(OtherRegularComponent)
const WrappedThree = AuthWrapper(FunctionalComponent)

ReactDOM.render(
  <App />, 
  document.getElementById('app')
);
```

The ```AuthWrapper``` component lifts all authentication logic into a unifying component, uses a prop to verify log status, and returns the ```WrappedComponent``` or a tag based on where the log status is true or false.  Again, WOW!