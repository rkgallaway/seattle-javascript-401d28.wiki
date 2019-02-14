## Context and Hooks
#### Read
* [context api](https://reactjs.org/docs/context.html)
* [hooks api](https://reactjs.org/docs/hooks-overview.html)
#### Skim
* [global state management with hooks](https://blog.usejournal.com/global-state-management-with-react-hooks-5e453468c5bf)
#### Watch
* [making sense of hooks](https://medium.com/@dan_abramov/making-sense-of-react-hooks-fdbde8803889)
#### Bookmark
* [hooks list ](https://github.com/rehooks/awesome-react-hooks)
* [hooks api reference ](https://reactjs.org/docs/hooks-reference.html)
* [react context links](https://github.com/diegohaz/awesome-react-context)
### Context:
* context designed to share "global" data
* context allows us to avoid sending props through intermediate elements
* note the .provider wrapper
```
// Context lets us pass a value deep into the component tree
// without explicitly threading it through every component.
// Create a context for the current theme (with "light" as the default).
const ThemeContext = React.createContext('light');

class App extends React.Component {
  render() {
    // Use a Provider to pass the current theme to the tree below.
    // Any component can read it, no matter how deep it is.
    // In this example, we're passing "dark" as the current value.
    return (
      <ThemeContext.Provider value="dark">
        <Toolbar />
      </ThemeContext.Provider>
    );
  }
}
```
### Hooks
* hooks are very cool
* linked is the presentation Becca and I have been working on.  Becca has worked out the code and I put together the first version of the slide show... she has since edited with some animations etc.  
* [hooks presentation](https://docs.google.com/presentation/d/14KxYFVZ12PR2UCt-bfwon0yfSteYS4FUCg1T-jfZaEU/edit?usp=sharing)

