### Reading: Authentication
#### Readings:
* [securing passwords](http://dustwell.com/how-to-handle-passwords-bcrypt.html)
* [basic auth](https://en.wikipedia.org/wiki/Basic_access_authentication)
* [intro to jwt](https://jwt.io/introduction/)
* [OWASP auth cheatsheet](https://www.owasp.org/index.php/Authentication_Cheat_Sheet)](
#### Bookmarks
* [bcrypt docs](https://www.npmjs.com/package/bcrypt)
* [jsonwebtoken docs](https://www.npmjs.com/package/jsonwebtoken)

* the fist reading gives bad, better(still bad), and good examples -note the use of python and dependencies
* examples:
```
sudo apt-get install libffi-dev libssl-dev
sudo pip install bcrypt
python -c "import bcrypt"   # did it work?
```
* more
```
from bcrypt import hashpw, gensalt
hashed = hashpw(plaintext_password, gensalt())
print hashed    # save this value to the database for this user
'$2a$12$8vxYfAWCXe0Hm4gNX8nzwuqWNukOkcMJ1a9G2tD71ipotEZ9f80Vu'
```
#### The reading is dense and not making much sense.  I will post class notes link as well