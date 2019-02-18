### Read
* [async actions](https://redux.js.org/advanced/async-actions)
* [redux thunk](https://alligator.io/redux/redux-thunk/)
* [suspense (alpha/beta)](https://blog.logrocket.com/async-rendering-in-react-with-suspense-5d0eaac886c8)
### Watch
* [dan abramov on suspense](https://www.youtube.com/watch?v=6g3g0Q_XVb4)
### Bookmark
* [thunk middleware](https://github.com/reduxjs/redux-thunk)
### Lecture Notes:  not a lot, but some good examples in sandboxes
* [lecture notes](https://github.com/rkgallaway/seattle-javascript-401d28/wiki/class-32-notes:--Dynamic-Forms,-Feb-05,-2019)

### Actions:
* important moment with API: when you make call
* and when you receive answer (or a timeout)

#### Each of these two moments usually require a change in the application state; to do that, you need to dispatch normal actions that will be processed by reducers synchronously. Usually, for any API request you'll want to dispatch at least three different kinds of actions:

* #### An action informing the reducers that the request began.

  * The reducers may handle this action by toggling an isFetching flag in the state. This way the UI knows it's time to show a spinner.

* #### An action informing the reducers that the request finished successfully.

  * The reducers may handle this action by merging the new data into the state they manage and resetting isFetching. The UI would hide the spinner, and display the fetched data.

* #### An action informing the reducers that the request failed.

  * The reducers may handle this action by resetting isFetching. Additionally, some reducers may want to store the error message so the UI can display it.
#### Apply middleware code example:
```
import React from 'react';
import ReactDOM from 'react-dom';
import { createStore, applyMiddleware } from 'redux';
import { Provider } from 'react-redux';
import thunk from 'redux-thunk';

import rootReducer from './reducers';
import App from './App';

// use applyMiddleware to add the thunk middleware to the store
const store = createStore(rootReducer, applyMiddleware(thunk));

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```
### Redux Thunk:
* The most common use-case for Redux Thunk is for communicating asynchronously with an external API to retrieve or save data. Redux Thunk makes it easy to dispatch actions that follow the lifecycle of a request to an external API.

* code example:
```
import { connect } from 'react-redux';
import { addTodo } from '../actions';
import NewTodo from '../components/NewTodo';

const mapDispatchToProps = dispatch => {
  return {
    onAddTodo: todo => {
      dispatch(addTodo(toto));
    }
  };
};

export default connect(
  null,
  mapDispatchToProps
)(NewTodo);
```
