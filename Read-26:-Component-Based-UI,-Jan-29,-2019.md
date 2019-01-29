### Read
* [react hello world](https://reactjs.org/docs/hello-world.html)
* [introducing JSX](https://reactjs.org/docs/introducing-jsx.html)
* [rendering elements](https://reactjs.org/docs/rendering-elements.html)
### Skim
* [sass](https://sass-lang.com/)
### Watch
* [title] --broken link
### Bookmark
* [sass meister](https://www.sassmeister.com/)
* [sass cheatsheet](https://devhints.io/sass)
* [react cheatsheet](https://devhints.io/react)
* [another react cheatsheet](another react cheatsheet)

#### code examples:
```
function formatName(user) {
  return user.firstName + ' ' + user.lastName;
}

const user = {
  firstName: 'Harper',
  lastName: 'Perez'
};

const element = (
  <h1>
    Hello, {formatName(user)}!
  </h1>
);

ReactDOM.render(
  element,
  document.getElementById('root')
);
```