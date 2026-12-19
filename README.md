VoterSlip Android App — v1.8.5

Changes in v1.8.5

• Permanent admin ID: Settings → Admin login lets the admin sign in with a Firebase email/password user. The admin keeps the same Firebase UID after any reinstall, so members/{uid} (role admin) only has to be created once.
• Update new APKs over the old app (same signing key, higher versionCode) to keep data and Sync ID. Do not uninstall first.
• After a reinstall: activate with the admin key, then Settings → Admin login → sign in. No new Firebase entry is needed.
• Helpers still use the anonymous Sync ID and need admin approval.

Firestore rules

Use the project's existing role-based rules (members / pending / marks / colors / config / log / public / voterMeta / voterSets). Voter data requires an approved member to read and an admin to write. Do not replace them with a looser "any signed-in user" snippet.

Changes in v1.8.4

• Admin imports the voter CSV on the admin phone as before.
• Admin explicitly taps Upload / Update shared voter data to publish the current voter list to Firebase.
• An approved helper does not receive voter records automatically.
• A helper opens Settings → Voter data and taps Download voter data when ready.
• The helper confirms before replacing the local voter list. Existing local print history and member-number marks are retained for matching voters.
• Download reads from the latest published Firebase snapshot. It does not create a background listener or automatic voter-data download.
• Uploads are written as a new version and the current version pointer changes only after all batches finish, avoiding partial voter lists being published.

Firebase collections used by this feature

• voterSets/{version}/records/{memberNumber} — immutable uploaded voter snapshot.
• voterMeta/current — points to the latest completed snapshot and stores its record count.

The existing Firebase project in app/google-services.json is retained.

Build APK for free

The repository's GitHub Actions workflow builds the debug APK when you push or manually run the workflow. It uses Java 17 and Gradle 8.7. The resulting artifact is named VoterSlip-apk.

You can also open the extracted VoterSlip folder in Android Studio and build with Build → Build Bundle(s) / APK(s) → Build APK(s).

Important

Keep app/voter.p12 and its password private. Do not publish this repository publicly while it contains the signing keystore. The project uses the existing Firebase configuration and app signing setup.
