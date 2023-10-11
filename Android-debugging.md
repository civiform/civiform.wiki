Some issues may only arise when using CiviForm on a browser on an Android device. In order to set up an Android device that can connect to a local server, follow these steps:

1. Install [Android Studio](https://developer.android.com/studio).
1. [Start up an emulator](https://developer.android.com/studio/run/emulator#get-started) inside Android Studio. This emulator should look and feel like a real Android phone, and you navigate like how you would on a real phone (swipes, taps, etc.).
1. [Run the CiviForm server](https://github.com/civiform/civiform/wiki/Getting-started#running-a-local-server) like you typically would.
1. Open a browser app (Chrome should be automatically installed).
1. Navigate to the address `10.0.2.2:9000`. (Per [this SO post](https://stackoverflow.com/questions/5528850/how-do-you-connect-localhost-in-the-android-emulator), `10.0.2.2` is the correct address when using an emulator but needing to access your main machine.) Your local instance of CiviForm should load.