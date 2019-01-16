### Required Reading links
* [intro to jwt](https://jwt.io/introduction/)
* [are jwts secure?](https://stackoverflow.com/questions/27301557/if-you-can-decode-jwt-how-are-they-secure)
### recommended bookmarks
* [jsonwebtoken docs](https://www.npmjs.com/package/jsonwebtoken)
#### JSON Web Tokens are useful for:
* Authorization
* Information Exchange
### structure:
* Header
```
{
  "alg": "HS256",
  "typ": "JWT"
}
```
* Payload
```
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true
}
```
* Signature
```
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret)
```
### jwt security
* not "secured" 
* uses secret to "sign"
* secret is confirmed before acceptance