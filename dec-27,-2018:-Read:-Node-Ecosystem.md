### Node.js
* [Reading 1: Eloquent javascript ch 20](https://eloquentjavascript.net/Eloquent_JavaScript.pdf)
* npm install and require refrenced from ch 10
* packages.json will have version info -be mindful of potential with available versions
* fs module  exports functions for working with files and directories.
* http module provides functionality for running HTTP servers and making HTTP requests
* CH 20 summary: Node is a nice, small system that lets us run JavaScript in a nonbrowser context. It was originally designed for network tasks to play the role of a node
in a network. But it lends itself to all kinds of scripting tasks, and if writing
JavaScript is something you enjoy, automating tasks with Node works well.
NPM provides packages for everything you can think of (and quite a few
things you’d probably never think of), and it allows you to fetch and install
those packages with the npm program. Node comes with a number of built-in
modules, including the fs module for working with the file system and the http
module for running HTTP servers and making HTTP requests.
All input and output in Node is done asynchronously, unless you explicitly
use a synchronous variant of a function, such as readFileSync. When calling
such asynchronous functions, you provide callback functions, and Node will call
them with an error value and (if available) a result when it is ready.

### About Node.js
* [reading 2: about node.js](https://nodejs.org/en/about/)
* an asynchronous event driven JavaScript runtime
* code example:
```
const http = require('http');

const hostname = '127.0.0.1';
const port = 3000;
https://medium.com/sons-of-javascript/javascript-an-introduction-to-es6-1819d0d89a0f
const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello World\n');
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```
### Another guide to ES6
* [reading 3](https://medium.com/sons-of-javascript/javascript-an-introduction-to-es6-1819d0d89a0f)
* Arrow functions and let keyword
* Block scope
* Classes and inheritance
* Default parameters
* Destructured assignment
* Generators
* Iterators for..of
* Maps
* Promises
* Rest parameters
* Sets
* Spread operator
* Template literals

