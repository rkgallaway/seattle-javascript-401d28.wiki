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
