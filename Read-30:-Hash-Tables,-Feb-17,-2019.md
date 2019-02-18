### Readings
#### Read 
* [Intro to Hash Tables](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-20/resources/Hashtables.html)
* [basics of hash tables](https://www.hackerearth.com/practice/data-structures/hash-tables/basics-of-hash-tables/tutorial/)
#### Watch 
* [what is a hash table?](https://www.youtube.com/watch?v=MfhjkfocRR0)
#### Skim 
* [hash table wiki](https://en.wikipedia.org/wiki/Hash_table)

#### Lecture Notes:
* [lecture notes](https://github.com/rkgallaway/seattle-javascript-401d28/wiki/class-28-notes:--Routing-and-Composition,-Jan-31,-2019)

### Terminology:

1. Hash - A hash is the result of some algorithm taking an incoming string and converting it into a value that could be used for either security or some other purpose. In the case of a hashtable, it is used to determine the index of the array.
2. Buckets - A bucket is what is contained in each index of the array of the hashtable. Each indicie is a bucket. An indicie could potentially contain multiple key/value pairs if a collision occurs.
3. Collisions - A collision is what happens when more than one key gets hashed to the same location of the hashtable.

### Why do we use them?
* Hold unique values
* Dictionary
* Library
### how they work:
* stored as key / value pairs
* )(1) look up.  -assuming you know the index of the key
* O(n) because we have to look through all of N things.  (number of things unknown)
### Structure
#### Hashing
* Basically, a hash code turns a key into an integer. It’s very important that hash codes are deterministic: their output is determined only by their input. Hash codes should never have randomness to them. The same key should always produce the same hash code.

#### Creating a Hash
* A hashtable traditionally is created from an array. I always like the size 1024. this is important for index placement. After you have created your array of the appropriate size, do some sort of logic to turn that “key” into a numeric number value. 

##Internal Methods
#### Add()
* When adding a new key/value pair to a hashtable:
  * send the key to the GetHash method.
  * Once you determine the index of where it should be placed, go to that index
  * Check if something exists at that index already, if it doesn’t, add it with the key/value pair.
  * If something does exist, add the new key/value pair to the data structure within that bucket.
#### Find()
* The Find takes in a key, gets the Hash, and goes to the index location specified. Once at the index location is found in the array, it is then the responsibility of the algorithm the iterate through the bucket and see if the key exists and return the value.

#### Contains()
* The Contains method will accept a key, and return a bool on if that key exists inside the hashtable. The best way to do this is to have the contains call the GetHash and check the hashtable if the key exists in the table given the index returned.

#### GetHash()
* The GetHash will accept a key as a string, conduct the hash, and then return the index of the array where the key/value should be placed.