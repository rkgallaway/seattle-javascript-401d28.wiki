### Siobhan's presentation:
* ATDD -Acceptance Test Driven Development
   
### code challenge
function takes in an array (of anything) and return all possible combination in that array

in: [1,2,3];
out: 1,2,3,12,13,21,23,31,32
huge O. exponential. O(2^n)
## Hash Table
```
object { //key:value
  set ();
  map();
}
```
* hashtable:
* good for transitional storage
* table / map -intercahngeable for us.  will also hear 'dictionary'
* 10 'buckets' -> N
* 0 - 
* 1 - 
* 2 - 
* 3 - John
### has get and add methods for monday T or F -if false on add, then its already there
* basic functions for `set();`  'has,get,add'
* hash tables can be used to determine uniqe values in an array
* worst possible is a single bucket with more dsa inside - can be anything inside. 

```
repl.it/@johncokos/hashmaps

class HashMap{
 constructor(size){
  this. size = size;
  this.map = new Array(size);
  }
// turn the key (can be anything) into a number
//that number will be 0 - this.size
 hash(key){
  let chars = key.split(''):
  let aggVal = chars.reduce((accumulator,value) => a + v.charCodeAt(0), 0) % this.size;
  return aggVal % this.size;
//return key.split('').reduce((accumulator,value) => a + v.charCodeAt(0), 0) % this.size;
  
 }

 set(key, value){
  let hash = this.hash(key);
  console.log(key, hash);
  if (! this.map[hash]){this.map[hash] = [];}
  this.map[hash].push({[key]:value});
 }

 has(value){
  let hash = this.value  //need more for solution  // remember ****only conceptual example
  return this.map[hash].contains
  (value)
}

let myHash = new HashMap(6);
myHash.set('John', 'Dad');
```

```
const list = () _> null;  //in class examples:

class App extends React.Componenet
```
### 3 types of props:
* value
* methods (function)
* children

```
const if = props => props.condition ? props.children

```
12:31 watch video... brain checked out. //modal  and if and cards/decks

### routing:
* add `react-router-dom`
* on index.js page ` 
```
import {BrowserRouter} from 'react-router-dom';
<BrowserRouter>
// just surround app  JAM stack (LAMP work $$$
// react if npm

* codesandbox.io/s/p5x007kym  -midal
* codesandbox.io/s/ymvir4r84z -card and deck
*  //map from starwars folks is an example to follow