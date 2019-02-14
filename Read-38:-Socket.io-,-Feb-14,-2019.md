### Read
* [socket.io + react](https://medium.com/dailyjs/combining-react-with-socket-io-for-real-time-goodness-d26168429a34)
* [socket.io with react and express](https://www.valentinog.com/blog/socket-io-node-js-react/)

### Bookmark
* [socket.io docs](https://socket.io/)
* [socket.io client library](https://www.npmjs.com/package/socket.io-client)
* [socket.io react library](https://www.npmjs.com/package/socket.io-react)

### Combining React with Socket.io
* happens in 'real-time'
* Data gets pushed to the client from the server, instead of being pulled from the client.
the first reading gives step by tep directions to set up socket.io server and client in an effort to give example.  I haven't walked thru the demo myself, but will revisit.  a good learning example.

### The WebSocket protocol, Node.js and Socket.IO
* WebSocket is basically an internet communication protocol with a relevant interesting feature: it provides a full-duplex channel over a single TCP connection.
* remember: Socket.IO works mostly by the means of Node.js events
#### code example:
```
const express = require("express");
const http = require("http");
const socketIo = require("socket.io");
const axios = require("axios");
const port = process.env.PORT || 4001;
const index = require("./routes/index");
const app = express();
app.use(index);
const server = http.createServer(app);
const io = socketIo(server);
io.on("connection", socket => {
  console.log("New client connected"), setInterval(
    () => getApiAndEmit(socket),
    10000
  );
  socket.on("disconnect", () => console.log("Client disconnected"));
});
const getApiAndEmit = async socket => {
  try {
    const res = await axios.get(
      "https://api.darksky.net/forecast/PUT_YOUR_API_KEY_HERE/43.7695,11.2558"
    );
    socket.emit("FromAPI", res.data.currently.temperature);
  } catch (error) {
    console.error(`Error: ${error.code}`);
  }
};
server.listen(port, () => console.log(`Listening on port ${port}`));
```
