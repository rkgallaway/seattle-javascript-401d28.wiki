### Class notes:

#### Code Review:
* mock login examples
* added code examples just for the purpose of testing
* records test : wrap in store.
* wrap whole is system in fake context time stamp: 9:22 am
* http://codesandbox.io/s/qqzwkyx2n9 -examples / login - auth solution
* TDD for back end.  'TAD' 'TWD' 
* lots of testing!!!!!!  jasmine and mocha -jest is fairly new
* test runners and executers mocha v chai
* checkout atlassian.com -testing Jira -private github?
  * sign up -learn. confluence = 
### whiteboard exam:
* Big O:  'runtime complexity' is what we call it and discuss in depth AFTER algorithm.  
* know binary search tree 
### presentations:
* Suspense:  Michael and Heather
* Hooks: Becca and I
###  today's leture:
#### weekend lab build out:  Q-server
* connect API server / Q server / Logger or React
* remember that multiple things have to be running time stamp:  11:01
* set up Q server that only cares about 'create' in database
### first part of lab get api server working and q server working.  listen to more than just create.  time stamp 11:33
* restart  11:49
* https://codesandbox.io/s/18k1ovrqx7 yesterday's lab -augmented for today's lab (lab 39)
* https://codesandbox.io/s/n0ow8xyzp0 -solution code from yesterday? / reference
* remember chart from 201 . chart react app?  weekend project?
* react connects to the q-server --- UML at 12:08 pm
#### recommend:  get api working locally, q server working locally and logger working locally
* demo code posted? not yet -  will be posted --good luck
#### UML at 12:17 pm
* API --> heroku  on heroku use config vars in place of .env
* .env has Q_SERVER=
* Q-server --> heroku  (in server.js)  needs to create 'bananas' and monitor CRUD -the rest in api server / lib folder
   * try to use our own q-server.  worst case use John's -part of the exercise i two have two servers out tehre running independently
* REACT APP --> AWS after all is working.  .env REACT_APP_Q_Server
* final look is totally up to us.  vomit of data!  big part is getting it to wire up.

