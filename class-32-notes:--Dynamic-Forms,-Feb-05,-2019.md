### Code Review -class start at 9:40
### redux form
### json schema form -less wiring
* 11:08 
* http://codesandbox.io/s/v8n3y171j3
* get a boiler plate setup and use this on start to get started

```
import {createStore, ....
import {reducer as formReducer } from 'redux-form'

import reporter from './middleware/reporter.js';
import playersReducer from './players-reducer.js';

let reducers = combineReducers({
 players: playerReducer,
form: formReducer,
});

```
* check out docs. 
* react from https://codesandbox.io/s/o96lll0nz6
* react table  https://codesandbox.io/s/z38nnmvyll
* weekend project ref 12:38 pm
----------------------------------------------------------
* don't worry about patch for lab 32
* DO UML!!
* as stretch wire up to the api / live server
------------------------------
players/schema to add to the heroku 
