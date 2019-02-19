### Class Notes
* code review until 10:13 am
* React Native discussion after
### to do list
* sign up for account at: https://expo.io/
* tools / snack: https://expo.io/tools#snack
### Read React Native docs!
* native components to pick from -pick and require what you need to use
* magic = tunnel

```
showContacts = async () => {
 this.setState({contacts: contacts.data})
 console.log('getting contacts');
};
 //not no onClick for button its onPress
```
* timestamp: 11:57 keyExtractor
### make call
```
makeCall = contact => {
let phoneNumber = contact.phoneNumbers[0].replace(/[\(\)\-\s+]/g, '');
}