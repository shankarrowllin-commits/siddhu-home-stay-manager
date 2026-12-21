Siddhu Home Stay Manager — Native Android starter source

This ZIP is an Android Studio project, not a ready-made APK.
It uses native Android Java and SQLite for offline storage.

Build the APK:
1. On a computer, install Android Studio.
2. Extract this ZIP and open the SiddhuHomeStayAndroid folder in Android Studio.
3. Let Gradle sync and install the Android SDK version it requests.
4. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
5. The debug APK is normally at app/build/outputs/apk/debug/app-debug.apk.
6. Transfer the APK to Android and install it. Allow installs from the file manager if prompted.

Features in this starter:
- Offline SQLite database
- 3 private rooms and 16-person dormitory
- Guest booking creation and list
- Food order entry
- Jeep safari entry
- JSON backup and restore for moving records between phones

Important:
- This is an initial starter build and has not been compiled/tested on a physical phone here.
- APK installation on multiple phones shares the app, not the records. Use Reports > Export backup on the old phone and Import backup on the new phone.
- Test with sample data before using for real guest operations.
