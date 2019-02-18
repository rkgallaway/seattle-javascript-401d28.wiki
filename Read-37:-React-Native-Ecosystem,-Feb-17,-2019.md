### Read
* [getting started](https://facebook.github.io/react-native/docs/getting-started)
* [react native basics (Tutorial)](https://facebook.github.io/react-native/docs/tutorial)
### Skim
* [ejecting](https://docs.expo.io/versions/latest/expokit/eject/)
### Bookmark
* [react native](https://facebook.github.io/react-native/)
* [expo](https://expo.io/)
* [expo snack](https://snack.expo.io/)
* Expo is the easiest way to start building a new React Native application. It allows you to start a project without installing or configuring any tools to build native code - no Xcode or Android Studio installation required (see Caveats).

* Assuming that you have Node 8+ installed, you can use npm to install the Expo CLI command line utility:

`npm install -g expo-cli`
* Then run the following commands to create a new React Native project called "AwesomeProject":
```
expo init AwesomeProject

cd AwesomeProject
npm start #you can also use: expo start
```
* This will start a development server for you.
### Running your React Native application
* Install the Expo client app on your iOS or Android phone and connect to the same wireless network as your computer. On Android, use the Expo app to scan the QR code from your terminal to open your project. On iOS, follow on-screen instructions to get a link.

### Modifying your app
* Now that you have successfully run the app, let's modify it. Open App.js in your text editor of choice and edit some lines. The application should reload automatically once you save your changes.


### Tutorial Example:
```
import React, { Component } from 'react';
import { Text, View } from 'react-native';

export default class HelloWorldApp extends Component {
  render() {
    return (
      <View style={{ flex: 1, justifyContent: "center", alignItems: "center" }}>
        <Text>Hello world!</Text>
      </View>
    );
  }
}
```
### What's going on here?
* Some of the things in here might not look like JavaScript to you. Don't panic. This is the future.

* First of all, ES2015 (also known as ES6) is a set of improvements to JavaScript that is now part of the official standard, but not yet supported by all browsers, so often it isn't used yet in web development. React Native ships with ES2015 support, so you can use this stuff without worrying about compatibility. import, from, class, and extends in the example above are all ES2015 features. If you aren't familiar with ES2015, you can probably pick it up just by reading through sample code like this tutorial has. If you want, this page has a good overview of ES2015 features.

* The other unusual thing in this code example is <View><Text>Hello world!</Text></View>. This is JSX - a syntax for embedding XML within JavaScript. Many frameworks use a special templating language which lets you embed code inside markup language. In React, this is reversed. JSX lets you write your markup language inside code. It looks like HTML on the web, except instead of web things like <div> or <span>, you use React components. In this case, <Text> is a built-in component that just displays some text and View is like the <div> or <span>.
