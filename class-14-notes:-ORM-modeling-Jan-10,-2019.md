### class 14 Reading
#### skim / bookmark
* [mongoose subdics](https://mongoosejs.com/docs/subdocs.html)
* [mongoose populate virtuals](https://mongoosejs.com/docs/populate.html#populate-virtuals)
* [mongoose middleware](https://mongoosejs.com/docs/middleware.html)

### keeping up on tech tricks --interview help
* medium
### class notes / code review / picking up where we left off yesterday
* convert teams to mongo -cut, paste, correct names for team.js file
* create team-schema.js ---only need name
```
const mongooseOptions = {
 useNewParser:true,
 useCreateIndex:true,
};
mongoose.connect(process.env.MONGODB_URI,, mongooseOptions);

require('./lib/server.js').start(process.env.PORT);
```

#### teams-schema.js -adding join
```
'use strict';

const players = require('./players-schema.js); //require to reference for join
const mongoose = require('mongoose')

const teams = mongoose.Schema({
 namae: {type:String, required:true},
}, {toObject:{virtuals:true}, toJSON:{virtuals:true}} );

teams.virtual('players', {
 ref: 'players', 
 localField: 'name', 
 foreignFIeld: 'team',
 justOne: false,
});

teams.pre('find', function() {  //join magic
 try{
  this.populate('players');
 }
 catch(e){conole.log('Find Eror', e);}
});

module.exports = mongoose.model('teams', teams);

///shchema for players -won't work because it loops the pres -circular loop
players.pre('find', function() {  //join magic
 try{
  this.populate('teams');
 }
 catch(e){conole.log('Find Eror', e);}
});

### teakeaways
* can kind of join stuff in mongo
* not completely scalable
* mongo calls them middleware, but use 'hooks' aka lifecycle hooks

* `router.params('model', (req,res,next) => {
 console.log(req
 



