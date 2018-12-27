## EDD - Event Driven Development
* style / pattern / architecture
* if an event isn't heard? what do we do?
* require that I get heard
## TDD = Test Driven Development
* 'unit testing' --does this function ALWAYS work the way I expect?
* 'integration testing' --does my module work with other modules?
* 'acceptance testing' -- does the app work as intended?
## BDD = Behavior Driven Development
## ATDD = Acceptance Test Driven Development

## EDD - Event Driven Development
* been doing it for a while... 201 and 301
* `document.getElementById ....`
* `$('span').on ('click', function(e){
});`
* `app.get('/content', (req, res) => {
});`
* note diff ways to modularize. possibly one file for event listeners and one for all the "doers/worker functions"
* pattern recognition and easier to read code
* modularization allows for tests -good practice to seperate the functions from the in-line callbacks
* event driven code written with knowledge that it won't trigger until something happens
* event driven stuff === offload responsibility
* 10:53 am example of EE
```
'use strict';

const EE = require('events');

const events = new EE();
console.log('In the spp');

events.on('wake-up', wakeMeUp);
events.emit('wake-up', {time: '6am'});

function wakeMeUp(payload){
 console.log('I am awake');
 console.log({payload});
}
```
* systems grow quickly with modularity
```
'use strict';
const events = require('./events.js');
const logger ...
events.emit('wake-up', {time: new Date()}
```
* modules can do one thing and not be tied to other functions
* with this, you can test just that the one thing happened