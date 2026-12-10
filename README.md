# Connect Plus G1 - Android app

A Trusted Web Activity (TWA) wrapper around the Connect Plus PWA at
https://reda-hello-school.github.io/connect-plus/ , opening on the units page
(https://reda-hello-school.github.io/connect-plus/drawn2/nav.html).

- Package: com.reda.connectplusg1, version 1.0 (versionCode 1)
- App name and launcher icon: "Connect Plus G1", the app's own icon
- Only permission: INTERNET (normal, no prompt)
- Built and signed in GitHub Actions. The signing key is stored encrypted
  (`signing/keystore.jks.enc`); the passphrase is the repository secret
  `KEYSTORE_PASS`.
- Digital Asset Links are served from
  https://reda-hello-school.github.io/.well-known/assetlinks.json
  (package com.reda.connectplusg1).

The build workflow publishes a release asset named Hello-School-1.0.apk; the
copy handed to Reda is published as Connect-Plus-G1-1.0.apk in
reda-hello-school/connect-plus-apk.
