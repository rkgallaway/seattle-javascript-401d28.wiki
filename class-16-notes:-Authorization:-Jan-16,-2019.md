### Hannah's Presentation: Singleton Design Pattern
* conforms to a creational design pattern
* modularization benefits
* appropriate for one instance of class
* server already running example
### JWT 
* how to test servers. 
* `http post :3000/signing -a username:password`
* remember switch case: 'basic' vs 'bearer'
```
`case 'bearer':
  
```
* in middelware, function call same as basic, but authenticating bearer
* in user-model, function to authenticate token
### JWT security improvement
* expiration date / time
* rotating secret 'tokenseed'
* one time use -invalid after use
* token has IP or other stuff 
* session collection