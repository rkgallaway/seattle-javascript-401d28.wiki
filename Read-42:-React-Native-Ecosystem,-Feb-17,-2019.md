### Read
* [introduction to react native deployments](https://medium.com/react-native-training/understanding-react-native-deployments-6e54157920b7)
* [react native deployment checklist](https://medium.com/the-react-native-log/checklist-to-deploy-react-native-to-production-47157f8f85ed)
* [react native device specific coding](https://facebook.github.io/react-native/docs/platform-specific-code)

### Bookmark
* [apple developer account](https://developer.apple.com/)
* [google developer account](https://play.google.com/apps/publish/signup/)
### How to update React Native App:
* OTA (over the Air)
* through the App store
### iOS
* Create a development account with apple (this can take some time for verification so do it early — $99/year)
* Add app icons to your app (I typically use this tool to generate all necessary sizes)
* Add splash screens to your app (I typically use this tool to generate all necessary sizes)
* Create a new explicit app id on developer.apple.com (this gives you more flexibility in the future rather than using a wildcard)
* Select your explicit app id as the bundle identifier in Xcode
* Create development and production certificates for your app (Fastlane match can help with this)
* Create development and production provisioning profiles for your app (Fastlane match can help with this)
* Create app in iTunes Connect
* Upload
…
* Profit? 🤑
### Android
* Create Google Play Developer Account ($25)
* Add app icons to your app (I typically use this tool to generate all necessary sizes)
* Add splash screens to your app (I typically use this tool to generate all necessary sizes)
* Update the package name of your application
* Generate the Signed Production APK
* Create app in the Google Play Console
* Upload
…
* Profit? 🤑

### Platform specific:
* code example: 
```
import {Platform, StyleSheet} from 'react-native';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    ...Platform.select({
      ios: {
        backgroundColor: 'red',
      },
      android: {
        backgroundColor: 'blue',
      },
    }),
  },
});
```
### detecting android:
```
import {Platform} from 'react-native';

if (Platform.Version === 25) {
  console.log('Running on Nougat!');
}
```
### detecting iOSimport {Platform} from 'react-native';
```
const majorVersionIOS = parseInt(Platform.Version, 10);
if (majorVersionIOS <= 9) {
  console.log('Work around a change in behavior');
}
```
