Welcome to the Beanconqueror wiki!

### Building for Android
To build a new version increase the version in `config.xml` and `package.json` then run the following steps:

```
ionic cordova build --prod --release android
cd platforms/android/build/outputs/apk/
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore ~/path/to/keystore android-release-unsigned.apk keyname
zipalign -v 4 android-release-unsigned.apk beanconqueror_0_0_x_beta.apk
```
