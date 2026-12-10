# Hello English G1 - Android app

A Trusted Web Activity (TWA) wrapper around https://reda-hello-school.github.io/english-grade-1/

- Package: com.reda.englishgrade1, version 1.1 (versionCode 2)
- App name and launcher icon: "Hello English G1", boy-and-girl icon (same artwork as the site icons)
- Built and signed in GitHub Actions; the signing key is stored encrypted (`signing/keystore.jks.enc`), the passphrase lives in the repository secret `KEYSTORE_PASS` and in Reda's vault.
- Digital Asset Links are served from https://reda-hello-school.github.io/.well-known/assetlinks.json
