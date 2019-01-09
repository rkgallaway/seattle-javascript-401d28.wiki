### lightening talk: Michael George
* SOLID - D: Dependency Inversion Principle
  * should NOT depend on low level modules 
  * should rely on abstractions  (function) -should be able to have a high level conversation about it

### code challenge: NOT ME! -
### Code Review
* express.static explanation - public folder, finds 
* when to run next...  can't call next unless you tell it to 
  * don't call in get routes
  * was only input as param to show we could
  * next great for an else - basically use as a tool for error handling is why you'd use it -testing maybe?
  * res.end - redundant sometimes -if you call them one by one by one, then need end
* 'cannot set headers after they are sent to client' not catching error properly -server running still?
* lecture revisit at 9:56 am class 13
* middleware illustration!  gold!
### code review part 2
* router -thee approach
* routes folder 
  * demo is a bit janky for a sec.
  * pulling out app gets, leaving the `app.use`, place in folder,   
* two more dependencies - is  it good middleware?  how many downloads? how recent?
  * `npm cors morgan`
  * `const morgan require('morgan');`
  * `const cors require('cors( -can input users onlys)');`--must include for heroku to work
  * `const `
* Standard Apache common log output - morgan docs -common
* we'll use morgan docs -dev
* single invisible pixel ref.  used to track web traffic
* middleware folder
  * export functions:
  * ` modue.exports = //function from the 400 or 500 app.use` -quite literally assign exports to the function itself
  * `app.use('*', <variable name assigned to the required file>);`
#### note //custom middleware and 
#### //custom routes:  will act like the previous but without the next
```
const teamsRouter = require('
```
* big blocks of junk bad (possibly)
* setting route definitions and functions?
#### examples:
```
const router = express.Router //--magic that--makes the following work
router.get('api/v1/teams', getTeams);

router.get('api/v1/teams/:id', getTeam);

function getTeams (req,res,next){
  let count = db.length;
  let results = db;
  res.json(count, routes);
```

#### remember the //actual routes @11:am  on video
* //custom routes
 * `const teamsRouter = require('../routes/teams.js');` first bit to require -- don't forget the app.use
### data models:
* model manage data / schema
* `npm uuid` universally unique id number
```
const uuid = require('uuid/v4');

const schema = {
id: {required:true},
name: {required:true},
};

module.exports = Team;
cost Teams = require('../models/teams'); // add to ../routes/teams.js

class Team {
 constructor(){
  this.database = [];
 }
 get(id{
  let response = ? this.database.filter(record => record.id === id) : this.database;
  return response;
 }

 post(entry){ 
  entry.id = uuid();
  let record = this.sanitize(entry);
  if record.id){this.database.push(record);
  return record;
 }

 sanitize(data){
  let valid = true;
  let record = {};

  for (let key in schema){  //idea of sanitizing data is important
    if (schema[key].required){
     if(data[key]{
      record[key] = data[key];
     }
     else {
      valid = false;
     }
     else {
      record[key] = data[key];
     }
   }
  return valid ? record: undefined;
 }
```
### MONGO -great for content
* NOSQL database -doesn't solve all use cases
* saves in json
* written by devs for devs
* good for doc storage -anything in json
* NOT record store -items in a cash register
* `mongod --dp=/path/to/some/folder`
* `ps aux | grep mongo`
* mongo cheatsheet -will help navigate --for now its the basics. 
  * .db.teams.find().pretty();
### the mongo way for model:
* `npm i mongo mongoose` mongoose is the library that we use to talk to mongo db --constrains mongo
* mongoose is an ORM Object Relations Manager
* ref model/players-schema.js
```
 require mongoose= require('mongoose')

const players = mongoose.Schema({
 name: {type:String, required:true},
 position: {type:String, required:true, uppercase:true, enum: ['P', 'C', '1B', '2B', 'SS' ]},
//more in class demo -type faster Ryan---

module.exports = mongoose.model('players', players);  //what is syntax doing?  giving schema and file???
```
```
'use strict';
const playersModel = require('./players-schema.js);

class Players{
 constructor(){}

get(_id){
 //.find({_id:sdfgfd}); -returns the sone
 // .find({}) -returns all
 let queryObject = _id? {_id} : {};
 return playersModel.find(queryObject);  //promise!  so players route handle needs `.then(record => res.join(records[0])).catch(next);
}

post(record){
 let newRecord = newPlayersModel(record);
 return newRecord.save();  //that's it!!
 //players route on the post:  players.post(req,body).then(result => res.json(result[0]
}

put(id, entry){}

delete(id){}

}

module.exports = Players
```

* on index.js
* ` const MONGO = 'mongodb://localhost:27017/<name-of-database>;  //always 27017 default`
* mongoose.connect(MONGO); // quick n dirty -should be in ENV
```
* test in starter code
* supergoose.js -library used in test.... never have to look at it?
```
const supergoose = require('../supergoose.js')

beforeAll(supergoose.start.DB);
afterAll(supergoose.stop.DB);
```
### primary tasks
set up get/post etc and test. one with mongo, one without
```


