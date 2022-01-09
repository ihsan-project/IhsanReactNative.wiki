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

## Apple certs
1. Login to developer.apple.com and create a developer account
1. Go to Identifiers and register an `App ID` that matches the iOS app bundle ID created in Firebase Console
1. Go to Certificates and create an `Apple Distribution` certificate and download the .cer file
1. Double click the .cer file to install it onto the Keychain.
1. In the Keychain App, go to Login keychains and My Certificates section, find the installed cert. You can match them in the Apple Developer account expiration date. Or open the .cer file in a text editor and by the Cert ID shown.
1. Dropdown the cert and select both the cert and the private key, and export 2 items as a .p12 file. Don't set a password.
1. In Apple Developer, navigate to Profiles and create an App Store provisioning profile using the created App ID and Distribution Cert. Download that file.
1. Create the AuthKey_<Key_id>.p8 file by going to [App Store Connect](https://appstoreconnect.apple.com/login), Users and Access, Keys, and Request Access. Generate an API Key with `Developer` role. This is also where you get the Issuer ID. Download the key, you may have to refresh the page.
1. Navigate to the main page of Apple Developer account, go to Membership. Take the Team ID there and populate the Team ID in the iOS app created in Firebase
1. In XCode, go to XCode -> Preferences. And in Account tab, sign in to your Apple ID.
1. In XCode, Choose the workspace on the right, Choose the main target, and then go to Signing & Capabilities. First un-check "Automatically manage signing", then choose the Apple ID you signed in for the Team.
1. Setup a new App in [App Store Connect](https://appstoreconnect.apple.com/login). Make sure to use the same bundle ID as the firebase app and the certs you've created
1. Go to App Information in the app and get the URL from "View on App Store". The last part of this will be a number that is your "App Store ID"
1. Go to Firebase and add your App Store ID to the iOS app