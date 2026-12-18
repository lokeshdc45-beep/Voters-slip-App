# VoterSlip Android App — v1.8.4

## Changes in v1.8.4

- Admin imports the voter CSV on the admin phone as before.
- Admin explicitly taps **Upload / Update shared voter data** to publish the current voter list to Firebase.
- An approved helper does **not** receive voter records automatically.
- A helper opens Settings → Voter data and taps **Download voter data** when ready.
- The helper confirms before replacing the local voter list. Existing local print history and member-number marks are retained for matching voters.
- Download reads from the latest published Firebase snapshot. It does not create a background listener or automatic voter-data download.
- Uploads are written as a new version and the current version pointer changes only after all batches finish, avoiding partial voter lists being published.

## Firebase collections used by this feature

- `voterSets/{version}/records/{memberNumber}` — immutable uploaded voter snapshot.
- `voterMeta/current` — points to the latest completed snapshot and stores its record count.

The existing Firebase project in `app/google-services.json` is retained. The Firestore rules for this project must allow authenticated (anonymous Firebase Auth is used by this app) devices to read `voterMeta/current` and the selected `voterSets/{version}/records` documents, and allow the admin app to write those paths. Merge the following matches into the existing Firestore rules; **do not replace the existing rules file with only this snippet**, because the app also uses other collections:

```javascript
match /voterMeta/{doc} {
  allow read, write: if request.auth != null;
}
match /voterSets/{version}/records/{doc} {
  allow read, write: if request.auth != null;
}
```

These simple rules permit any signed-in app instance to read/write these paths. The current app uses anonymous authentication and its admin/helper role is stored locally, so these rules are not strong server-side role enforcement. Do not treat the local admin screen as a security boundary for sensitive production data.

## Build APK for free

The repository's GitHub Actions workflow builds the debug APK when you push or manually run the workflow. It uses Java 17 and Gradle 8.7. The resulting artifact is named `VoterSlip-apk`.

You can also open the extracted `VoterSlip` folder in Android Studio and build with **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

## Important

Keep `app/voter.p12` and its password private. Do not publish this repository publicly while it contains the signing keystore. The project uses the existing Firebase configuration and app signing setup.
