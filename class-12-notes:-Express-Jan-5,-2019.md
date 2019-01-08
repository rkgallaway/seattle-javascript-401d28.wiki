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
####useful tidbits, 
* [watch class video](https://www.youtube.com/playlist?list=PLVngfM2hsbi-kJH9daenyDavZ-zErnhHL):
* takeaways:  `npm i express`
* dynamically call function / action
* middelware - a way to run other stuff before running your stuff
* every express route can take next `(req,res,next)`
* cors explanation:  `app.use(doTheThing);`

  
