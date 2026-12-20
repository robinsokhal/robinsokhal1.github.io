# Robin's Arcade — mobile app project

Candy Pop Arcade shared project for iOS and Android using Capacitor.

## Project status

This is the native-wrapper project scaffold. The web game hub is hosted at:
https://robinsokhal.github.io/robinsokhal1.github.io/arcade.html

Before native builds, copy the tested arcade website and its assets into `www/` (including `arcade.html`, `flappy.html`, `manifest.webmanifest`, `service-worker.js`, and the four approved character sprite sheets). Then run:

```sh
npm install
npx cap add ios
npx cap add android
npx cap sync
npx cap open ios
npx cap open android
```

Build and sign iOS with Xcode on macOS; build Android with Android Studio. Test touch controls, safe areas, offline behavior, audio, orientation, and privacy disclosures before submission.

## Store release

Apple App Store and Google Play submission require developer accounts, signing credentials, store listings, privacy/data-safety disclosures, age ratings, and review approval. An adult parent/guardian must own/manage the developer accounts and accept store agreements for this teen developer.

This repository scaffold does not itself create signed binaries or submit either store listing.
