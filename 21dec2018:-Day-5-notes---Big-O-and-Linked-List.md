### lab-04 code review
[watch video](add later)
* file doesn't rule match
* can sort/modify file before it goes in, then use it to do what you need
* point was to find out what to do with little instruction -RTFM
* two take aways: buffer is set size and you are always working with a buffer.  -just how your editor sees it
* possibly go over his solution to better understand what is going on

### Big O
* fancy way of measuring operational complexity
* TIME + SPACE - as few computations as possible, taking as little memory as possible
* determine big 0 after code... may be correct, but more correctly calculated after.
```
'use strict';

for( let i = 0; i<9; i++ ) {
  console.log(i);
}
```
this is constant so O(1) -constant time 

the following:
'''
function doTheThing(n) {
  for (let i = 1; i <n; i++) {
    console.log(i);
  }
}
```
this is O(n) executable code is run n times
remember 0 (iterative potential?)

* nested for loop will be initially be O(n*m), n*m is essentially irrelevant because one will be dominant.  so big O will be )(n)
*goal is always to have smallest big O
example of an array of people vs a people object
```
let listOfPeople = ['john', 'cathy']

let people = {
 'john': true,
 'cathy': true
};

//find easily with

people.cathy

//as opposed to cycling thru entire array