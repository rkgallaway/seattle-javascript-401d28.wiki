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
```
### TCP -todays actual topic:
* HTTP -stateless it is the bucket / switch board operator
* GET is outside of envelope
* Post is the inside if the envelope.  only to and from is on the outside

#### TCp and streaming analogy
 * class code -chatroom
```
const dispatchAction = (userid, buffer) => {
  let entry = parse(buffer);
  console.log(entry);
  if(entry && typeof commands[entry.command] === 'function') {
    commands[entry.command](entry, userid);
};
const parse = (buffer) => {
  let text = buffer.toString()trim();
  if( ! text.startsWith('@') ) {return null; }
  let [command, payload] = text.split(/\s+(.*)/);
  let [target, message] = payload.split(/\s+(.*)/);
return {command, payload, target, message};
};


commands['@all'] = (data, userid) {
  for ( let connection in socketPool ){
    let user = socketPool[connection]:
    user.socket.write(`<${socketPool[userid].nickname}>: ${data.payload} \n`);
  }
  console.log(data);
  console.log(userid);
};

commands[@nick] = (data, userid) => {
  socketPool[userid].nickname = data.target;
  socketPool[userid].socket.write(`you are now known as ${data.target}\n`);
};

//people will talk
  //consume packets of data
  //interpret what they meant
```

###lab today:
* refactoring again
* modularize. folder full of actions
