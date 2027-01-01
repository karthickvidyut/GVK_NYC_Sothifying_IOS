# Karthik NYC Tour — iPhone TestFlight setup

This update adds an iOS build and TestFlight publishing workflow while retaining the existing Android workflow and Flutter app source. The Android app code and Android workflow are not intentionally changed.

## What is included

- A Codemagic workflow named `ios-testflight` using a macOS build machine.
- Cloud generation of the iOS Runner/Xcode project from the existing Flutter app.
- iOS permission descriptions for foreground location, microphone and speech recognition.
- iOS launcher icon generation using the existing app icon asset.
- App Store distribution signing configuration and TestFlight upload configuration.
- Existing Android workflow retained.

## Required Apple and Codemagic setup (before the first iOS build)

1. Enroll in the Apple Developer Program. A free Apple ID alone is not sufficient for TestFlight distribution.
2. In Apple Developer, register this Bundle ID exactly: `com.karthickvidyut.karthik_nyc_tour`. Do not change it after the app record is created.
3. In App Store Connect, create an app record with the same Bundle ID and the name `Karthik NYC Tour`.
4. Create an App Store Connect API key with **App Manager** access. In Codemagic, connect it under Team settings → Integrations → Developer Portal.
5. In Codemagic, configure iOS code signing for the exact Bundle ID using an Apple Distribution certificate and an App Store provisioning profile. Upload the signing assets under Code signing identities if they are not already available to the workflow.
6. Open this file, `codemagic.yaml`, and replace `YOUR_APP_STORE_CONNECT_API_KEY_NAME` with the exact integration reference name shown by Codemagic. This is required; it is deliberately a placeholder because the user's private integration name is not available in the repository.
7. Commit and push the project. In Codemagic, select the `ios-testflight` workflow and start a build.

## After upload

- Codemagic uploads the signed IPA to App Store Connect and requests TestFlight distribution.
- Apple processes the build; processing can take time.
- Open App Store Connect → Apps → Karthik NYC Tour → TestFlight. Add yourself as an internal tester, then install Apple's TestFlight app on your iPhone and accept the invitation.

## Permissions

The iOS build asks for location only while using the app. It also declares microphone and speech-recognition permission descriptions for the existing voice assistant. No background-location capability is added in this update.

## Verification status

The ZIP archive is integrity-checked. This environment does not have Flutter, Xcode, an Apple signing certificate, a provisioning profile, or the user's App Store Connect API key. Therefore an iOS compile, signed IPA, TestFlight upload, and on-device feature test have **not** been performed here. The first Codemagic build is the compile/signing verification step. The same Flutter source is shared by Android and iOS; device-specific behavior (GPS, speech recognition, map tiles, external links, and local storage) still needs testing on a real iPhone.
