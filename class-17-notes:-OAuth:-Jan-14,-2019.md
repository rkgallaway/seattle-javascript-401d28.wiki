### Caity's Presentation: Facade Pattern
* a structural design pattern
* simple interface for a complex system
* example: driver class given control of many smaller moving parts
### Whiteboard -Brent
### Binary Search Trees
* depth first search O(h) h=height
* breadth first search 0(w) w = width
  * done with queue -start at root
  * push
  * while (queue.length)
  * shift() -do some work
  * queue  - L/R
## Oauth2
* lightweight
* process -enormous
* logging in AND giving access
* app that you log into is now you.  -spotify example. 
* authentication (who) vs authorization (what[you can do])
* OAUTH = both
* ownership of capability important -doesn't transfer server or session
* doesnt matter to system if you or the app you have authorized
### process
* class @10:26 am
* Ally -> our server -> google login ->pop up(she says yes) -> google-start handshake process ->our server -w/ google code -our server sends to[GTS] -> google -confirms code -> sends token to our server -> send our token ? query- to service "+" -> if token valid, service returns info to our server -gts=google token server
* single use tokens -only valid once then renewed/changed for next request/use

#### Auth Server
* 3 types 
  * basic auth : username / password
  * oauth: request => token
  * bearer auth - token
* route to server /oauth (get) does handshake stuff
* www.server -> create a link to popup or login formpoints to route to server - permissions
* today get token and gives same response as yesterdays lab
#### class demo
* use localhost:8080
* also localhost:3000/oauth
* shown the google way -we will need to find out how to do for ours
* note options -tells us all the things we need
* QueryString -magic in index.html that creates query string
* returns code -we then superagent request GTS
### for lab
* reshape object as necessary to send in for oauth
