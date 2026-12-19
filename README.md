VoterSlip Android App — v1.8.8

Changes in v1.8.8

• Colour lock across all helpers: once any helper (or the admin) sets a colour on a voter, no helper can change that colour or its note. Only the admin can. The lock is shared through a small flag in the marks document (helpers learn that a voter is coloured, never which colour).
• A helper's note is saved together with the colour he confirms. Write the note first, then pick the colour.
• Admin: Settings → Lock existing colours for helpers (run once after updating) locks voters that were coloured before this version.

v1.8.7

• Helpers can print a voter only once. After a confirmed print, the Print button is locked for helpers. Only the admin can print again (and can reset the status).
• Helpers can set a colour only once. After a helper picks a colour, the picker is locked and only the admin can change it. Helpers now see the actual colour dots in the picker and confirm before saving.
• Admin behaviour is unchanged (unlimited prints, any colour change).

Optional Firestore hardening (enforces the same rules on the server)

Replace the marks and colors blocks in the Firestore rules with:

match /marks/{id} {
  allow read: if approved();
  allow create: if approved() && stamped();
  allow update: if approved() && stamped() && (admin()
    || resource.data.get('p', []).size() == 0
    || request.resource.data.get('p', []) == resource.data.get('p', []));
}
match /colors/{id} {
  allow read: if admin();
  allow create, update: if approved() && stamped() && (admin()
    || !exists(/databases/$(database)/documents/marks/$(id))
    || get(/databases/$(database)/documents/marks/$(id)).data.get('cl', false) != true);
}

Earlier: v1.8.6

v1.8.6

• Reset printed status (admin only): open a printed voter and tap Reset printed status. After confirmation the voter becomes "Not printed" on the admin phone and, through sync, on all helper phones. The reset is recorded in the admin activity report.

Earlier: v1.8.5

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
