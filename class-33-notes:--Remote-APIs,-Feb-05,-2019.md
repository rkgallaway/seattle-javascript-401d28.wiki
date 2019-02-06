### Code Review
* https://codesandbox.io/s/3x4llr063q solution code build out
* players rename all to record --effort to make more generic 
* player.js in component to record.js
``` initialState {
  players: [],
  teams: [],
};
```
* create record folder in components
* move actions and reducers into this folder
* https://codesandbox.io/s/mmqmrw3r1y -working here: recap of lab 32 with generic model
* at 11:10 'when I have a model, do the records thing'
* get wired up with console logs
* FML redux....
 
### today's lab
* codesandbox.io/s/o4lqlnjk16
* wrap thunk 12:09. -put's a watcher on state
* my forked copy:  https://codesandbox.io/s/v7vl0yz63
* thunk middleware intercepts the action
` https://codesandbox.io/s/7oxwx9mq10 ` *working with players
* li on click show the persons details
