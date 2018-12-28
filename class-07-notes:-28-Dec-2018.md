### Code Review
* core.css --mobile first

```
* {
   box-sizing: border-box;
}

html, body {
   height: 100%;
) //establish body height so things don't ride up

body > * {
   border: 1px solid #111;
}

body > header, 
body > footer {
   background: #444;
```

##lab-06 review video #2 of class 07
```
//spy examples
let spy = jest.spyOn(console, 'log');
...
spy.mockRestore();
```

in test:
``` 
jest.mock('fs'); // see class at 11:01 am for mock file --class07 tests -- video name

### TCP -todays actual topic:
* HTTP -stateless it is the bucket / switch board operator
* GET is outside of envelope
* Post is the inside if the envelope.  only to and from is on the outside
#### TCp and streaming analogy