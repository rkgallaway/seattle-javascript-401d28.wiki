## Namespaces
[reading one](https://socket.io/docs/rooms-and-namespaces/)
#### default namespace `/`
```
// the following two will emit to all the sockets connected to `/`
io.sockets.emit('hi', 'everyone');
io.emit('hi', 'everyone'); // short form
```
#### custom namespaces
```
var nsp = io.of('/my-namespace');
nsp.on('connection', function(socket){
  console.log('someone connected');
});
nsp.emit('hi', 'everyone!');
```
#### client side:
`var socket = io('/my-namespace');`

#### rooms
* joining and leaving
```io.on('connection', function(socket){
  socket.join('some room');
});
```
* use `to` or `in`
#### Default room
```
io.on('connection', function(socket){
  socket.on('say to someone', function(id, msg){
    socket.broadcast.to(id).emit('my message', msg);
  });
});```
#### Disconnection
* simply `leave`
* sending messages from the outside world -also an option
