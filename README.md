# AuraCare

A Flutter app for tracking the menstrual cycle. It predicts the next period, ovulation and the fertile window, shows the cycle on a calendar, logs symptoms and mood, and sends reminders. Accounts and cycle records are kept in Firebase so they follow the user across devices.

## In short

- Who it is for: anyone who wants a simple cycle tracker; also a worked example of Flutter with Firebase Auth and Firestore.
- Platforms: Android, iOS and web from one Flutter code base. `index.html` is a separate browser-only demo that needs no account.
- Where data goes: sign-in uses Firebase Authentication, and each user's periods and settings are stored in Firestore under their own account. The rules in `firestore.rules` let a signed-in user read and write only their own records.
- Not medical advice: predictions are estimates from past cycles.

## Run it

Requirements: Flutter with Dart 3.7 or newer, and a Firebase project with Authentication (email and password) and Firestore enabled.

1. Connect the app to your Firebase project. This regenerates `lib/firebase_options.dart`.

   ```bash
   dart pub global activate flutterfire_cli
   flutterfire configure
   ```

2. Publish the security rules.

   ```bash
   firebase deploy --only firestore:rules
   ```

3. Install packages and run.

   ```bash
   flutter pub get
   flutter run
   ```

To try only the interface, open `index.html` in a browser.

## Project layout

```
lib/main.dart          App start, Firebase set-up, notifications
lib/screens/           Sign-in, registration, home calendar, account settings
lib/services/          Authentication and period records (Firestore)
lib/providers/         App state
lib/utils/             Date maths and notification scheduling
firestore.rules        Who can read and write what
index.html             Browser-only demo
```

## Licence

GNU General Public License v3.0. See [LICENSE](LICENSE).
