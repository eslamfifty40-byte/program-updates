# program-updates
Update channel for the owner's fleet apps: `manifest.json` (version per package) +
release APKs under `apks/`. The apps check this manifest on open, download the APK
into their private cache only, verify SHA-256, and open the install prompt.
Contains binaries only — program sources live in the private `program` repo.
