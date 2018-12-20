##Reading outline: Node Buffer Basics
* [reading: 'node buffer basics'](https://medium.freecodecamp.org/do-you-want-a-better-understanding-of-buffer-in-node-js-check-this-out-2e29de2968e8)
* Binary is a simple set of 1's and 0's
* Each number in a binary (1 & 0) is called a bit
* Basic math representing numbers in a base-2 number system 
## Character Code / Sets
* "L".charCodeAt(0) = 76 in console
* Character Sets are defined rules of exact number character representations
* Examples:  Unicode ASCII
* Character Encoding: number of bits used to represent the number
* example:  `1100` represents the number 12, `01001100` represents 76

## Stream / Buffer
* in Node.js this is a sequence of data being moved from one place to another
* big data, broken down and sent in chunks
* data sent with intention to process but sends only so much at a time
* buffer is the 'waiting area
#### example of buffer creation
```
// Create an empty buffer of size 10. 
// A buffer that only can accommodate 10 bytes.
const buf1 = Buffer.alloc(10);
// Create a buffer with content
const buf2 = Buffer.from("hello buffer");
```
#### example of interaction with buffer
```
// Examine the structure of a buffer
buf1.toJSON()
// { type: 'Buffer', data: [ 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ] }
// an empty buffer
buf2.toJSON()
// { type: 'Buffer',
     data: [ 
       104, 101, 108, 108, 111, 32, 98, 117, 102, 102, 101, 114 
     ] 
   }
// the toJSON() method presents the data as the Unicode Code Points of the characters
// Examine the size of a buffer
buf1.length // 10
buf2.length // 12. Auto-assigned based on the initial content when created.
// Write to a buffer
buf1.write("Buffer really rocks!") 

// Decode a buffer
buf1.toString() // 'Buffer rea'
//oops, because buf1 is created to contain only 10 bytes, it couldn't accommodate the rest of the characters
// Compare two buffers
```