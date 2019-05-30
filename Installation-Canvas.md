
A simple guideline to step up new projects with Canvas Mobile by Mctekk.

## Must Have
* `local.properties`: the sdk path to compile to android.
* Protocolo security to release apps in Android
* Create `.env` to handle vulnerability information
* Enable upload key for android release.

## Steps
1. Clone the repository `git@github.com:Gewaer/mobile-canvas.git` (using SSH)
2. Use `react-native-rename` to change project name.
3. Create `Firebase` project to handle social logins
  3.1. For IOS, after get ready step up, download `GoogleServices.plist` and put inside root project `ios/` and add to workspace as a references.
  3.2. For Android, add to root project `google-services.json` file to `android/app/`
4. Use `Cocoapods` to install ios dependencies `pod install` inside ios folder.
5. Create sentry project to tracking errors in dev and prod environment.
6. Create project in Facebook App to use in social login
7, Let's coding! 


### More Information
* [How to get Local.properties](https://stackoverflow.com/a/54234228)
* [Key to release android](https://facebook.github.io/react-native/docs/signed-apk-android)
* [SSH docs](https://help.github.com/en/articles/connecting-to-github-with-ssh)
* [react-native-rename](https://github.com/junedomingo/react-native-rename)
* [Firebase docs](https://rnfirebase.io/docs/v5.x.x/installation/initial-setup)
* [Cocoapods docs](https://guides.cocoapods.org/using/getting-started.html)
* [Sentry docs](https://docs.sentry.io/clients/react-native/)
* [Publishing to Google Play Store](https://facebook.github.io/react-native/docs/signed-apk-android.html)
