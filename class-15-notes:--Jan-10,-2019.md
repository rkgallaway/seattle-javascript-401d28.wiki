### Observer Pattern
#### Jared's Presentation
* subject
* observer 
* similar to queue but without tailored messages -this sends same message to all subscribed. 
* observe yes or no: receive subject yes or no
#### feedback
* healthy pauses
* good example -making sure things work before hand maybe
* audience interaction -dense subject matter help
### Lecture
* weatehr API / v1 router examples.  don't pollute the v1 router with custom work
* swagger docs: 
* `npm i swagger-ui-express`
* add new route below all the others in v1.js
* ` 
```
const swaggerDocs = require('../doc/swagger.json');
router.use('/api/v1/doc/swagger.json'); //bring in as dependency above and this goes above :model router bit
 // revist... need three lines of code??  easy swagger access
```
#### jsdoc notation:
* `app.use(    //need the 1 line of code
* `npm 1 -g jsdoc`
* `**/*.js  -d ./doc`

## Trees
* everything in a tree is a node
* node = 'thing' - doesn't matter what it is. it is carrier for the thing
* edge = link / conection
* LL: next
#### BT (binary tree): .left or .right
* root = 'top' tpo is a point of view -where you look at it from
* leaf: no children (no left or right) = childleaf
* height: max number of edges from root to leaf 
* depth: node --> root # edges
* unbalance: more than 1 edge difference  -important but not as important here
* recursion based on height -so balanced means half the recursion
* Big O always O(h)
* complete tree is a thing.  
#### BST (binary search tree)
* ordered -larger to the right
* typically no duplicates... if so then create rules. 
* example
function adTheRightWay a+b -example
recursion --infinite loop  dangers -"stack overflow"
if b === 0){return a+b;}
* example
```
'use strict';

class Node{
 constructor(value){
  this.value = value;
  this.left = null;
  this.right = null;
 }
}

module.exports = Node;
```
* example
```
'use strict';

const Node = require('./node.js');

class Tree {
 constructor(){
  this.root = null;
 }
//traversals
 
preOrder() {
  led nodes = [];
  
  let _walk = (node) => {  //base case
   nodes.push(node.value);    //put break point here in debugger
   if(node.left){ _walk(node.left); 
   if(node.right){ _walk(node.right);
  };
  return nodes;
 }

inOrder() {
  led nodes = [];
  
  let _walk = (node) => {  //base case
   nodes.push(node.value);
   if(node.left){ _walk(node.left); 
   nodes.push(node.value);  //all about when you evaluate  //put break point here in debugger
   if(node.right){ _walk(node.right);
  };
  return nodes;
 }
}

module.exports = Tree;
```
*example
```
let tree = new Tree();
let a = new Node('a');
let b = new Node('b');
let c = new Node('c');
let d = new Node('d');
let e = new Node('e');
let f = new Node('f');
a.left = b;
a.right = c;
c.left = f;
b.left = d;
b.left = e;
tree.root = a;

console.log(tree.preOrder());

