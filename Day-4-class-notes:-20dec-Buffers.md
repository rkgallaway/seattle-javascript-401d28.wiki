### Lab 03 ASYNC review:  
* [you tube recording](add-later)
* argv to import files in command line
* nested readOne callbacks
* util.promisify example shown -alternatively could create new Promise.
* promisify wraps a fn in a promise
* `promise.all` 'the cool part'
* `.catch` should be included but isn't in example
* `.trim()` gets rid of `\n`  --extra white space
* ` path && readOne(path, (err, data) => {...`  recursion w/ logic. it path exist then do the following.  if path doesn't exist, then do nothing 
* know how to test thrown `error expect(() => {...` google: expect in jest -look for `.toThrow(error)`

### Binary
* [you tube recording](add-later)
* easy as 1, 10, 11
* bit = 1, nibble 2-7 (incomplete byte), byte 8 bits
* Gulliver's travels reference -little Endian big Endian -'pointless arguement'
* UNICODE, ASCII -will also see UTF-8

### buffer examples
* [see video] (add later)
* `console.log( i.toString(2).padStart(4,'-') );` output shows --10, ---1
* `console.log( i.toString(2).padStart(4,0) );` output shows 0010, 0001
```
let buffer = Buffer.from('John is Bald');
console.log( buffer); 
```

```
let stringifyBuffer = buffer => {
  let str = '';
  for ( let char of buffer ) {
     console.log({char});  
     str += String.fromCharCode(char);
  }
  return str;
};

console.log(stringifyBuffer(buffer));
```
0xnumber puts you into hex 0x50 vs 80 vs P

### lab 04 -buffers
*write code that writes code by using only buffers
* #### 2 challenges 
  * assignment 1: code that writes code -sets you up to understand buffer
  * assignment 2: pair programming.txt.  pattern recognition -may have to add a new buffer

```
//write this array
let arr = [1, 2, 3];
for (let num of arr){ console.log(num):}

fs. writeFile('./thing.js', buffer, (err,data) => {
  if( err ){ throw err; }
    console.log(data);