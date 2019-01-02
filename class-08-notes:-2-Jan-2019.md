* [whiteboard resources -geeks for geeks:](https://www.geeksforgeeks.org/)
* [whiteboard resources -visualgo:](https://visualgo.net/en)
* linked list questions:  usually about the arrow
* remember the tortoise and hare or batman and robin analogy.  -move thru the fast with one iteration and/or delayed by k. when fast hits the end, the slow gives answer
* lab -07 review:
  * create a user constructor -'Client'- don't read to much into it not capitalized for purpose, also don't assume that its done -- so, modularize socketPool[id], user info
  * module for every bit of functionality
  * folder called actions, js file for each action
  * parser needs to be  a module
  * emit questions: think of emit as a function call.  throw it out there and hope it happens.  if happens its been called and it does its job
* user constructor -demoed in class
*socket pool module -demoed in class - 
* parser stays the same
* dispatch action:  new event/ eventEmitter
* convert all into being event driven
```
events.on('@all', sendToAll); 
function sendTOAll(data, UserId) { //format to follow -going from iterative code to event driven
for .... exact same thing}
```
* @ command and no listener example. 
* class demo breaks apart the lab-07 code very well.  -notice  ease of modularization and (initial) simplicity of modules
* ask yourself is anything listening?  is js required so it can listen?
* events.on call below arrow function... 
* npm require-directory
* `const actions = require('requireDirectory')(module, './actions');  //magic -should work -connects all in that folder`
* modularizing is great, but maybe make what needs to happen happen and then modularize
* test with fake socketPool -does the socket get 'this message' is all we care about lib/_mocks_/socket-pool.js
* __mocks__ needs to be on same level as the real one. 
* for assignment testing is optional -but how it works is interesting.  class demo gives examples -explains mocks
* jsdoc... creates readable documentation that you can read in browser -for now do this:
```
/**
*
* @param UUID -id used to ..
*/
```
### ok.. all that TCP - moving on and won't really use
#### tcp -threeway handshake 
* stateful because connection = stable until user leaves 
* data exchange because of this stability
#### http - lassi in well analogy  http uses tcp
* stateless grabs info and done
#### web sockets
* socket.io is a library that implements web sockets
* statelsss tcp connection - complex
* socket.io is a layer on top of native older (browser) that may not contain
### server
* listener .on()
* responder .emit()
#### clients attach when they want and disconnect
* w/ reference to web sockets  --marriage of tcp and event driven that are actually functional
* npm i socket.io vs npm i socket-client
* class demo -server demo:
```
const io = require('socket.io')(3000);
io.on('connection', (socket) => {
  console.log('New Connection', socket.id);
  socket.on('speak', () = > {
    console.log({payload});
    socket.broadcast.emit('message', payload);
  });
});
```
### client example

```
'use strict':

const IO = require('socket.io-client');

const socket = io.connect('http://localhost:3000);

socket.on('messgage', (payload) => {
  console.log('heard', (payload) ;
}); 
```
pretend this is like a database server:
```
'use strict':

const io = require('socket.io-client');
const socket = io.connect('http://loaclhost:3000')
const faker -= require('faker');

setInterval( () =>{
socket.emit('speak', faker.jacker.phrase());
}, 750);
```
* user -> update
  * www -> db -> emit (77: fred)
* Qserver
  * on(updates) - emt(change)
* Log serve
  * on(change) -> does it
* socket.io not sytactically difficult


### todays warmup:
* all here::

```
const LL = require('./linked-list.js');

let list = list.head;
list.add('john')
list. add('...');

let current = list.head;
while(current.next) {
  console.log(current.value);
  current = current.next;
}
console.log(current.value);
```
### design challenge
```
@mixin radius($homMuch)
-- steal the mixin posts // copy them in
//manufacture your own css library

