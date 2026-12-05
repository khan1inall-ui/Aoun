# Aoun - setup steps

1. Firebase: console.firebase.google.com > Add project > Build > Firestore Database > Create (production mode) > Rules tab > paste firestore.rules > Publish.
2. Project settings > Your apps > Web (</>) > register app > copy the firebaseConfig values into firebase-config.js (replace PASTE_HERE).
3. Host the folder online (HTTPS needed): Netlify Drop (app.netlify.com/drop) or Firebase Hosting. Open the link on your phone and test: register a worker, check that another phone sees it.
4. Play Store: create a Play Developer account (play.google.com/console), then go to pwabuilder.com, enter your site link, choose Android, download the package and upload the .aab to Play Console. Add a privacy policy page, screenshots and app description.
5. Improve later: phone OTP login, ratings, categories, payments - based on what users ask for.
