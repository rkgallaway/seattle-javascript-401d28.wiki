### Brent's Presentation: Proxy Pattern

### class::: ACL or RBAC
* account
* login basic
* do stuff via token
### protects routes / data / system
`app.delete('/...', auth(delete), (res,req,net) =>{}`
* ACL -access control list
  * public -read
  * editore - c, r, u,=
  * admin - c, r, u, d
* RBAC -role based access control
#### user model
#### role model: user object??
* role (admin)
* cababilities: [--,--,--]
#### middleware
* see capabilities
* mw is a funciton that takes words that returns a function that uses those words -currying
```
//201 way
function mw(words){
 return function realmw(res,req,next){
   req.words = 'hi';
///more

const mw = (res,req,next) =>{ //old way
 req.words = 'hi';
 next();
};
const mw = (words) => {  //new way  //currying --it has been 'curried' unique to javaScript
 return (res,req,next) =>{ 
 req.words = words;
 next();
};

const mw = (word) => (res,req,next => {  //pretty current 401 way
 req.words = word;
 next();
};

app.get('/og, mw, (req,res,next) =>{
 res.status(200).send(req.words);
});  ///stacked learning example


app.get('/test, mw('hello world', (req,res,next) =>{  //crashes server //magic is in the const mw --see old and new
 res.status(200).send(req.words);
}); 
```
* `auth` changes from a function reference to an actual function call.  change to `auth()`
```
### roles model
```
'use strict';

const mongoose = require('mongoose');

cnost rolesSChema = new Mongoose.Schema({
 role: {type:String, required:true}
 capabilities: { type: [String]. required:true},
});

module.exports ....
```
jsdoc ---- in scripts.  api in apps folder in class repo
jsdoc.config.json
`npm run jsdoc`
you tube label:  
/** Class .... */ -to doc class

