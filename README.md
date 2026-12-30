# HelioSpeak Android releases

Public Android release channel for **HelioSpeak**, by SIDI TECH.

- App: https://sidi-speak-ai.vercel.app
- App Library: SIDI TECH App Library
- Android package: `com.siditech.heliospeak`
- Minimum Android: 7.0 (API 24)
- Distribution: signed Trusted Web Activity (TWA)

## Downloads

The latest release is published as a GitHub Release. The machine-readable `version.json` is consumed by the SIDI TECH App Library.

Do not upload APKs manually or overwrite a published release asset. Each release must use a new monotonically increasing `versionCode`, a new version name, a new immutable tag and APK filename.

## Build

The GitHub Actions workflow builds the TWA from the production PWA manifest using Bubblewrap, signs the APK with the protected repository Actions secrets, checks the package/version/certificate, publishes an immutable GitHub Release, then updates `version.json`.

The release signing keystore is not stored in this repository. Keep a separate offline backup of the original keystore and its credentials. Losing the key means future updates cannot be installed over this app.

## Website association

The website publishes Digital Asset Links at:

`https://sidi-speak-ai.vercel.app/.well-known/assetlinks.json`

That statement binds the website to the package and release signing certificate.
