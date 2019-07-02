Due to the diversity of links, this will be a page of notes organized by link.

## Static Rendering API
* Enzyme's ```render``` function generates HTML from my React tree and analyzes the resulting HTML structure.

* ```render``` uses a 3rd party HTML traversal and parsing library called Cheerio.

* Cheerio parses and traverses HTML **very** well so to not use it would be like re-inventing the wheel. (ex. Cheerio's wrapper is analogous to React's wrapper and Shallow's wrapper)

### Example Usage
```
import React from 'react';
import { render } from 'enzyme';
import PropTypes from 'prop-types';

describe('<Foo />', () => {
  it('renders three `.foo-bar`s', () => {
    const wrapper = render(<Foo />);
    expect(wrapper.find('.foo-bar')).to.have.lengthOf(3);
  });

  it('rendered the title', () => {
    const wrapper = render(<Foo title="unique" />);
    expect(wrapper.text()).to.contain('unique');
  });

  it('renders a div', () => {
    const wrapper = render(<div className="myClass" />);
    expect(wrapper.html()).to.contain('div');
  });

  it('can pass in context', () => {
    function SimpleComponent(props, context) {
      const { name } = context;
      return <div>{name}</div>;
    }
    SimpleComponent.contextTypes = {
      name: PropTypes.string,
    };

    const context = { name: 'foo' };
    const wrapper = render(<SimpleComponent />, { context });
    expect(wrapper.text()).to.equal('foo');
  });
});
```

## Shallow Rendering API

* Useful to limit myself to testing a component as a unit
* Prevents tests from indirectly asserting on child components' behavior.
* Has numerous built-in dot functions, to name a few:
   -  ``` .find(selector) => ShallowWrapper ```
   -  ``` .findWhere(predicate) => ShallowWrapper ```
   -  ``` .contains(nodeOrNodes) => Boolean ```
   -  ``` .equals(node) => Boolean ```
   -  ``` ..childAt(index) => ShallowWrapper ```

  and _so many more_ ....

## Full Rendering API (mount(. . . ))

* Full DOM rendering
* Useful for cases where components may interact with DOM APIs or need to test components that are wrapped in higher order components
* **Requires** the full DOM API to be available at the global scope
* Must run in a mock browser environment
* Use ```mount``` if I do not want my tests to run inside of a browser
* jsdom is a headless browser implemented 100% in JS
* Mounts the component in the DOM (shallow and static rendering do NOT do this)
* Use ```.unmount()``` as cleanup when writing my tests.

### Example Usage
```
import { mount } from 'enzyme';
import sinon from 'sinon';
import Foo from './Foo';

describe('<Foo />', () => {
  it('calls componentDidMount', () => {
    sinon.spy(Foo.prototype, 'componentDidMount');
    const wrapper = mount(<Foo />);
    expect(Foo.prototype.componentDidMount).to.have.property('callCount', 1);
  });

  it('allows us to set props', () => {
    const wrapper = mount(<Foo bar="baz" />);
    expect(wrapper.props().bar).to.equal('baz');
    wrapper.setProps({ bar: 'foo' });
    expect(wrapper.props().bar).to.equal('foo');
  });

  it('simulates click events', () => {
    const onButtonClick = sinon.spy();
    const wrapper = mount((
      <Foo onButtonClick={onButtonClick} />
    ));
    wrapper.find('button').simulate('click');
    expect(onButtonClick).to.have.property('callCount', 1);
  });
});
```
Like Shallow Rendering, there are **many** dot functions for testing. Look at the [documentation](https://airbnb.io/enzyme/docs/api/) for reference.

## Snapshot Testing

* Useful to make sure my UI does not unexpectedly change
* For a mobile app, a snapshot of the UI component is compared to a reference snapshot file stored with the test. If the snapshots do not match the test fails.
* For React components, the snapshot is directly scoped to the data I render.
* Rendering the same component with different props in other snapshot tests will not affect the first one because tests do not know about each other.
 