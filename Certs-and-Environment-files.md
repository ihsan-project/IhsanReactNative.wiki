These are the instructions to create the files that are downloaded when running the `yarn presetup` (which also runs first when doing `yarn setup`).

These are what the project admin creates and sets up an AWS S3 bucket with the appropriate files:
- google-services.json
- GoogleService-Info.plist
- Config-staging.xcconfig
- .env

## google-service.js and GoogleService-Info.plist
1. Create an app in the [Google Firebase Console](https://console.firebase.google.com/)
    - Make sure the **Android Package Name** matches the package name of the Android project
    - **IMPORTANT:** Make sure that there's a value for `Support Email` or you'll get a "A non-recoverable sign in failure occurred."
1. Navigate to Settings->Project Settings and then the General tab
1. Scroll down to **Your Apps** and create an app for Android and iOS. 
    - Don't need to add an SHA fingerprint certificate just yet. These will be added as client developers run the `yarn android-fingerprint` and send them to the admins.
1. Download the `google-service.js` and `GoogleService-Info.plist` files

## Config-staging.xcconfig

Find the value for the `REVERSED_CLIENT_ID` key in the `GoogleService-Info.plist`, then create a file named `Config-staging.xcconfig` that contains the following:
```
GOOGLE_SSO_REVERSE_URL=<value from GoogleService-Info.plist>
```

## .env
Create a `.env` that contains the following keys:
```
GOOGLE_WEB_CLIENT_ID=<this is the client_id value from google-service.js where the client_type is 3>
API_KEY=<Generate a random key. Can use https://passwordsgenerator.net/>
API_BASE_URL=https://<domain and host>/api/
```
The `GOOGLE_WEB_CLIENT_ID` can be found in the `google-service.js` in two places:
- The `client_id` value from the `oauth_client` where the `"client_type": 3`
- The `client_id` value from the `services.appinvite_service.other_platform_oauth_client` where `"client_type": 3`