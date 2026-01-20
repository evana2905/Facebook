# facebook

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

## Firebase Auth Setup (Email/Password + Google)

Follow these steps to use Firebase Authentication for this app while keeping existing Supabase data features intact:

1. Create Firebase project and app IDs

- Go to https://console.firebase.google.com → Add project.
- Add apps you target: Android, iOS, Web (and optionally macOS/Windows).

2. Configure Flutter with FlutterFire CLI

- Install CLI: `dart pub global activate flutterfire_cli`
- From the project root, run:

```
flutterfire configure
```

- Select your Firebase project and target platforms. This generates `lib/firebase_options.dart`.

3. Enable auth providers

- In Firebase Console → Build → Authentication → Sign-in method:
  - Enable Email/Password
  - Enable Google

4. Android specifics

- In Firebase Console → Project settings → Your apps → Android, add your app package (e.g. `com.example.facebook`).
- Add SHA-1 and SHA-256 (required for Google Sign-In):

```
./android/gradlew signingReport  # or use Android Studio Gradle task
```

- Download `google-services.json` and place it at `android/app/google-services.json` (already present).
- Ensure `com.google.gms.google-services` plugin is applied (FlutterFire CLI handles this automatically).

5. iOS specifics

- In Xcode, add the downloaded `GoogleService-Info.plist` to `Runner` target.
- Add URL type with the reversed client ID from the plist (for Google Sign-In).
- Ensure minimum iOS version meets Firebase requirements.

6. Web specifics

- In Firebase Console → Authentication → Settings, add your web domain (e.g. `http://localhost:5000` for local, your deployed origin for prod).
- Ensure Authorized domains include your dev and prod hosts.

7. App initialization

- `lib/main.dart` initializes Firebase using `DefaultFirebaseOptions.currentPlatform` (keeps existing Supabase init for DB/storage).

8. Using the AuthService

- Email/password:
  - Sign in: `AuthService().signIn(email, password)`
  - Sign up: `AuthService().signUp(email, password, fullName)`
- Google:
  - `AuthService().signInWithGoogle()` (web uses popup; mobile uses GoogleSignIn SDK)
- Listen for auth changes: `AuthService().authStateChanges`.

Notes

- This project still uses Supabase for data/storage. Firebase is used for authentication only.
- If you want to migrate data to Firebase entirely, additional work is required to update database and storage calls.
