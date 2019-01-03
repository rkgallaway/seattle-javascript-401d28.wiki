### namespace

* http: localhost:3000/
* / = default namespace
* * http: localhost:3000/codefellows
* above: namespace = codefellows
* codefellows could be a folder on system, or rooms for student, instructor

### Lab
```
const codefellows.on('connection', (socket) => {
```
* different messaging for different rooms
* `of` is the namespace and `in` is the room
  * write namespace for number and a room for negative numbers
  * namespace for letters and a room for negative numbers
