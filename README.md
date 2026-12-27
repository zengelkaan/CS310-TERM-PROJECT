# PetConnect

**Flutter · Dart · Firebase**  
CS310 Mobile Application Development · Sabancı University

We built PetConnect as a team of five. Pet owners can keep track of vaccinations, find pets available for adoption, arrange playdates and message other owners. They can also share feeding points for stray animals.

## My contribution · Hilal Öngel

I worked on the **Vaccination Reminders** screen. A pet owner might have several pets with different vaccination schedules, so I grouped records by pet. I built the form for adding a vaccine and its date, added a way to mark a dose as complete and connected the screen to the app’s navigation.

[My first implementation](https://github.com/zengelkaan/CS310-TERM-PROJECT/commit/a558f6dea128a0320a46c10dae7c175512c04485) · [Navigation changes](https://github.com/zengelkaan/CS310-TERM-PROJECT/commit/ec010ef8096c14ef40de88b8e08b4405d9e804f9) · [Final team implementation](lib/screens/reminder_screen.dart)

### Try the vaccination flow

1. Add a pet under **Profile**, then open **Reminders**.
2. Select **+ Add Vaccination** on that pet’s card, enter a vaccine and date, and turn on the warning.
3. Mark the vaccination as complete. The warning disappears while the record stays on the card.

Reminders appear inside the app. The app does not send push notifications.

## How the app works

The final version uses Firebase Authentication for email sign-in, Provider for app state and Cloud Firestore for shared data. Each pet has its own vaccination records under `pets/{petId}/vaccinations`. The [reminders screen](lib/screens/reminder_screen.dart) listens for changes to that collection, so each card updates as records change.

The feeding point screen uses static map images. Pet photos come from bundled assets.

## Run locally

Use Flutter with Dart compatible with [pubspec.yaml](pubspec.yaml) (`^3.9.2`) and an Android emulator or iOS simulator.

```sh
git clone --branch final https://github.com/hilalongel/PetConnect.git
cd PetConnect
flutter pub get
```

For independent testing, use your own Firebase project with email/password sign-in and Cloud Firestore. Follow the [FlutterFire setup guide](https://firebase.google.com/docs/flutter/setup) to generate your local Firebase configuration before running the app. Use test accounts and fictional pet details.

```sh
flutter run
```

Run the four [model tests](test/model_test.dart) for pets and feeding points with `flutter test test/model_test.dart`.

## Team

Fatma İrem Ulusal, Kaan Zenğel, Mehmet Salcan, Necati Emir Özyeşil and Hilal Öngel.

This is my fork of the [original CS310 team project](https://github.com/zengelkaan/CS310-TERM-PROJECT/tree/final). The `final` branch contains our course submission with an updated README for this fork.
