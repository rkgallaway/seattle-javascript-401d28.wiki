### Socket iO
* doable with basic knowledge of HTML, JavaScript, and Node.js
* Real-time application: functions within a period the user senses as immediate/current
* examples: IM, push notifications, gaming, collabortion apps
* -use express for our example
* [setup instructions](https://www.tutorialspoint.com/socket.io/socket.io_environment.htm)
* code example:
```
var app = require('express')();
var http = require('http').Server(app);
var io = require('socket.io')(http);

app.get('/', function(req, res) {
   res.sendfile('index.html');
});

//Whenever someone connects this gets executed
io.on('connection', function(socket) {
   console.log('A user connected');

   //Whenever someone disconnects this piece of code executed
   socket.on('disconnect', function () {
      console.log('A user disconnected');
   });
});

http.listen(3000, function() {
   console.log('listening on *:3000');
});
```
* sockets are event based
* broadcasting means sending message to all connected clients
* `socket.broadcast.emit`
* call join method handle connectToRoom events -some examples
* fallbacks -underlying transport mechanisms
* username setup example:
```
var app = require('express')();
var http = require('http').Server(app);
var io = require('socket.io')(http);

app.get('/', function(req, res) {
   res.sendfile('index.html');
});

users = [];
io.on('connection', function(socket) {
   console.log('A user connected');
   socket.on('setUsername', function(data) {
      if(users.indexOf(data) > -1) {
         users.push(data);
         socket.emit('userSet', {username: data});
      } else {
         socket.emit('userExists', data + ' username is taken! Try some other username.');
      }
   })
});

http.listen(3000, function() {
   console.log('listening on localhost:3000');
});
```


