### HTTP basics
* Reading: [http basics](https://code.tutsplus.com/tutorials/http-the-protocol-every-web-developer-must-know-part-1--net-31177)
* stateless protocol -dipping from well analogy
* request/response communication 
### URL
* protocol- host-port-resource path-query
### request verbs
* GET: fetch
* POST: create
* PUT: update
* DELETE: delete
#### lesser used verbs:
* head: similar to get but without body, it retrieves server heads
* trace: retrieves the hops a request makes to round trip from server
* options: retrieves server capabilities
### Status Codes
* 1xx: Informational Messages
* 2xx: Successful
* 3xx: Redirection
* 4xx: Client Error
* 5xx Server Error
### request and response format messages
* Example:
```
message = <start-line>
          *(<message-header>)
          CRLF
          [<message-body>]

<start-line> = Request-Line | Status-Line 
<message-header> = Field-Name ':' Field-Value
```

### general headers
* example:
```
general-header = Cache-Control            
               | Connection        
               | Date              
               | Pragma            
               | Trailer           
               | Transfer-Encoding 
               | Upgrade           
               | Via               
               | Warning
```
### request headers
* example
```
request-header = Accept                   
               | Accept-Charset    
               | Accept-Encoding   
               | Accept-Language   
               | Authorization     
               | Expect            
               | From              
               | Host              
               | If-Match          
               | If-Modified-Since 
               | If-None-Match     
               | If-Range          
               | If-Unmodified-Since
               | Max-Forwards       
               | Proxy-Authorization
               | Range              
               | Referer            
               | TE                 
               | User-Agent
```
### response specific headers
* example
```
response-header = Accept-Ranges
                 | Age
                 | ETag              
                 | Location          
                 | Proxy-Authenticate
                 | Retry-After       
                 | Server            
                 | Vary              
                 | WWW-Authenticate
```
### entity headers
* example
```
entity-header  = Allow                    
               | Content-Encoding  
               | Content-Language  
               | Content-Length    
               | Content-Location  
               | Content-MD5       
               | Content-Range     
               | Content-Type      
               | Expires           
               | Last-Modified
```
### Tools to view HTTP traffic
#### examples:
* Chrome/Webkit inspector
* Fiddler
Using HTTP in web frameworks and libraries
* express -we've seen
* Ruby on rails
* jQuery AJAX -we've seen
### Summary from reading:

* So that sums up our quick tour of the HTTP protocol.

* We reviewed URL structure, verbs and status codes: the three pillars of HTTP communication.

* The request and response messages are mostly the same, except for the first line and message headers. Finally, we reviewed how you can modify the request and response headers in web frameworks and libraries.

* Understanding HTTP is crucial for having a clean, simple, and RESTful interface between two endpoints. On a larger scale, it also helps when designing your network infrastructure and providing a great experience to your end users.

### Watch:
* [HTTP and REST](https://www.youtube.com/watch?v=Q-BpqyOT3a8)
### Bookmark:
* [HTTP reference](https://code-maze.com/the-http-reference/)
* [REST reference](https://www.restapitutorial.com/lessons/httpmethods.html)