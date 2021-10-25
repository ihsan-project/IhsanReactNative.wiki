These are the instructions to create the files that are downloaded when running the `yarn presetup` (which also runs first when doing `yarn setup`).

These are what the project admin creates and sets up an AWS S3 bucket with the appropriate files:
- google-services.json
- GoogleService-Info.plist
- Config-staging.xcconfig

## google-service.js and GoogleService-Info.plist
1. Create an app in the [Google Firebase Console](https://console.firebase.google.com/)
1. Navigate to Settings->Project Settings and then the General tab
1. Scroll down to **Your Apps** and create an app for Android and iOS. Don't need to add a SHA fingerprint certificate just yet.
1. Download the google-service.js and GoogleService-Info.plist files

## Config-staging.xcconfig
