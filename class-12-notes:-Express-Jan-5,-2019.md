### Express
#### lab 11 review:
* note other routes / prefixes
* [json-server docs](https://github.com/typicode/json-server) -gives an example
* ` json-server --watch --routes <filepath> ./routes.json` anyone remember the full terminal command?
* routes.json file
```
{
  "/api/v1/* -> /$1
  "/api/v1/* -> /$1/$2
}
```
* in terminal:  `npm i json-server` install in node modules and access libraries
### In class repo / app folder contains our take-away tools:
* [simple API server](https://github.com/codefellows/seattle-javascript-401d28/tree/master/apps/q)
* Q server is there
* simple-api by end of week
### Lecture: Express Flow
* express --> event handling
`app.get('/foo', (req,res) => { ----}`
```
req
  body: {--}
  header: {--} //inbound inst(ance?)
  param: {--} /foo/:id
method: "-"
query: {--} /foo?id=1&....
```
### kind of just "dorked" around with Express stuff.... 
#### useful tidbits, 
* [watch class video](https://www.youtube.com/playlist?list=PLVngfM2hsbi-kJH9daenyDavZ-zErnhHL):
* takeaways:  `npm i express`
* dynamically call function / action
* middelware - a way to run other stuff before running your stuff
* every express route can take next `(req,res,next)`
* cors explanation:  `app.use(doTheThing);`
* always use `(req,res,next)` 
* also be aware of error handling throw 500 error code example
* middleware injects itself into anyhting that runs
* use case for `app.use(express.json());` seen it before, but magic better explained
* `next();` is a way of saying "I'm done" moves you along.  express.json has a next built into it.
* often used for:  fire events, verify logins, and to attach things to request object
  * ie all along the way your data can travel with you and you change it along the way
* HTTP status codes 1xx - 5xx 
* [::refrence::](https://restapitutorial.com/httpstatuscodes.html)
* 200, 300, 500 most useful
* to get out of a not found: rely on next functionality... if things don't happen `app.use('*', (req,res,next) =>{504.....`
### lab: refactor server
* file walk thru: figure out out and delete on our own
* supertest -tests server without it running
* testing server -- returns correct status code . not correct data - data and server is supposed to be disconnected
### design challenge
* watch video first
* design froms reading down
* form - fieldset- legend -seriesof labels: label- span- input type="text" name="name"


  
