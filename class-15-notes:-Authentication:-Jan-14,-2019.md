### Fletcher's Presentation: Memento pattern:
* undo pattern -text editor as an example
* allows you to "go back in time"
* originator / state / memento
* mementos are manages by: caretaker
* rules / 
  * public key
  * private key

### code review:

#### UML: another layer of docs - essentially dataflow
* 1-14-19 at 10:46 am
### Authentication:
* who (you are)
### Authorization:
* what you can do
### -----------------------------------------
### Auth-server step 1
* 1. create an account   //note post/create relationship//
  * app.post('/signup', () =>{})
  * get good info:
    * username / password required
    * email - not required
#### passwords:
* hashing - BCRYPT + SALT bcrypt -->256 bit encryption 
* salt = secret
* MD5 - not great
* <-- token - JWT ("jawt")
### Auth-server step 2
* 2. sign-in
  * POST ('/signin', () =>{}) -because returning token "creates" a session
    * get username + password
    * validate  -----BCRYPT // "compare" true/false -- either start session or 
    * return token -creating a session
* server.js
  * stock
  * app.use(authROuter) post/signin post/signup
* router
* usermodel <----> schema
#### class video at 11:23 note diagram
* `app.get('money', auth, (---)` middleware (based on word "auth"`)
### today
* make: auth middleware


