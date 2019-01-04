###  ASYNC
* [fs module docs](https://nodejs.org/dist/latest-v6.x/docs/api/fs.html)
* [understanding error first callbacks](http://fredkschott.com/post/2014/03/understanding-error-first-callbacks-in-node-js/)
### error-first callbacks
* node relies on ASYNC to stay fast
* error-first callback takes in 2 arguments
  * 1st is the error object
  * 2nd is successful response data
* code example:
``` 
fs.readFile('/foo.txt', function(err, data) {
  // TODO: Error Handling Still Needed!
  console.log(data);
});
```
another
```
fs.readFile('/foo.txt', function(err, data) {
  // If an error occurred, handle it (throw, propagate, etc)
  if(err) {
    console.log('Unknown Error');
    return;
  }
  // Otherwise, log the file contents
  console.log(data);
});
```
* callbacks can be in parallel, queue, serial or any other combination

### Async and Performance
* [ydkjs - Promises](https://github.com/getify/You-Dont-Know-JS/blob/master/async%20%26%20performance/ch3.md)
*  [mdn - async/await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
### Mocking
* [jest mocks](https://medium.com/@rickhanlonii/understanding-jest-mocks-f0046c68e53c)
* Mocking is a technique to isolate test subjects by replacing dependencies with objects that you can control and inspect. A dependency can be anything your subject depends on, but it is typically a module that the subject imports.
