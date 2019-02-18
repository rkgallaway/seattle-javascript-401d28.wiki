### Read
* [building forms in react](https://www.codementor.io/blizzerand/building-forms-using-react-everything-you-need-to-know-iz3eyoq4y)

### Watch
* [Luke W modern form design](https://channel9.msdn.com/Events/MIX/MIX10/EX03)
* [form design](https://www.youtube.com/watch?v=hPS7LUW7SlA)
### Skim
* [redux-form](https://redux-form.com/8.1.0/)
* [json-schema-form](https://github.com/mozilla-services/react-jsonschema-form)
### Bookmark
* [json-schema-form playground](https://mozilla-services.github.io/react-jsonschema-form/)


### Creating a Form — Controlled Component vs. Uncontrolled Component
* The form data is usually handled by the component rather than the DOM
* usually implemented using controlled components
* remember handleSubmit and handleClearForm exapmles
* You can create custom components for <input>, <textarea>, <select>, etc. and reuse them to compose a FormContainer component.
#### code example:
```
class NameForm extends Component {
  constructor(props) {
    super(props);
    this.handleSubmit = this.handleSubmit.bind(this);
  }

  handleSubmit(e) {
    alert('The value is: ' + this.input.value);
    e.preventDefault();
  }

  render() {
    return (
      <form onSubmit={this.handleSubmit}>
        <label>
          Name:
          <input type="text" ref={(input) => this.input = input} />
        </label>
        <input type="submit" value="Submit" />
      </form>
    );
  }
}
```
#### more examples:
```
import React, { Component } from 'react';  
import './styles.css';  
import FormContainer from './containers/FormContainer';

class App extends Component {  
  render() {
    return (
      <div className="container">
        <h3>React Form</h3>
        <FormContainer />
      </div>
    );
  }
}

export default App; 
```
#### more
```
import React, {Component} from 'react';  

/* Import Components */
import CheckBox from '../components/CheckBox';  
import Input from '../components/Input';  
import TextArea from '../components/TextArea';  
import Select from '../components/Select';
import Button from '../components/Button'

class FormContainer extends Component {  
  constructor(props) {
    super(props);

    this.state = {
      newUser: {
        name: '',
        email: '',
        age: '',
        gender: '',
        expertise: '',
        about: ''

      },

      genderOptions: ['Male', 'Female', 'Others'],
      skillOptions: ['Programming', 'Development', 'Design', 'Testing']

    }
    this.handleFormSubmit = this.handleFormSubmit.bind(this);
    this.handleClearForm = this.handleClearForm.bind(this);
  }

  /* This life cycle hook gets executed when the component mounts */

  handleFormSubmit() {
    // Form submission logic
  }
  handleClearForm() {
    // Logic for resetting the form
  }
  render() {
    return (
      <form className="container" onSubmit={this.handleFormSubmit}>

        <Input /> {/* Name of the user */}
        <Input /> {/* Input for Age */} 
        <Select /> {/* Gender Selection */}
        <CheckBox /> {/* List of Skills (eg. Programmer, developer) */}
        <TextArea /> {/* About you */}
        <Button /> { /*Submit */ }
        <Button /> {/* Clear the form */}
      </form>
    );
  }
}

export default FormContainer;
}
```
### `<Input />`
* The <Input /> component displays a one-line input field. The input type could be either text or number. Let's have a look at the props that we need to create an <Input /> component.

  * type — The type prop determines whether the input field rendered is of type, text, or number. For instance, if the value of type is equal to number, then <input type="number" /> will be rendered. Otherwise, <input type="text" /> gets rendered.
  * title — The value of the title prop will be displayed as a label of that particular field.
  * name — This is the name attribute for the input.
  * value — The value (either text or number) that should be displayed inside the input field. You can use this prop to give default value.
  * placeholder — An optional string that you can pass so that the input field displays a placeholder text.
  * handleChange — A control function that gets triggered when the input control element's value changes. The function then updates the state of the parent component and passes the new value through the value prop.

###  visit the first link - many great reference examples!