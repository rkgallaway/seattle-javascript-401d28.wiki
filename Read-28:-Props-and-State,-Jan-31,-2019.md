### Read
* [setState explained](https://css-tricks.com/understanding-react-setstate/)
* [functional vs class components](https://medium.com/@Zwenza/functional-vs-class-components-in-react-231e3fbd7108)
* [handling events](https://reactjs.org/docs/handling-events.html)
* [forms](https://reactjs.org/docs/forms.html)
### Skim
* [state and lifecycle](https://reactjs.org/docs/state-and-lifecycle.html)
### Bookmark
* [components and props](https://reactjs.org/docs/components-and-props.html)

* thought example this was fun
```
function Clock(props) {
  return (
    <div>
      <h1>Hello, world!</h1>
      <h2>It is {props.date.toLocaleTimeString()}.</h2>
    </div>
  );
}

function tick() {
  ReactDOM.render(
    <Clock date={new Date()} />,
    document.getElementById('root')
  );
}

setInterval(tick, 1000);
```
* setState example:
```
import React, { Component } from 'react'

class Search extends Component {
  constructor(props) {
    super(props)

    state = {
      searchTerm: ''
    }
  }
}

//then later:

setState({ searchTerm: event.target.value })
```
* bind example:
```
class Toggle extends React.Component {
  constructor(props) {
    super(props);
    this.state = {isToggleOn: true};

    // This binding is necessary to make `this` work in the callback
    this.handleClick = this.handleClick.bind(this);
  }

  handleClick() {
    this.setState(state => ({
      isToggleOn: !state.isToggleOn
    }));
  }

  render() {
    return (
      <button onClick={this.handleClick}>
        {this.state.isToggleOn ? 'ON' : 'OFF'}
      </button>
    );
  }
}

ReactDOM.render(
  <Toggle />,
  document.getElementById('root')
);
```
