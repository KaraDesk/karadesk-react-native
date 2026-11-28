# Changelog

All notable changes to the KaraDesk React Native package are documented here. This project follows [Semantic Versioning](https://semver.org).

## 1.4.0

- Integration cards are fully interactive, can open a page inside the messenger, and cards your team sends in a conversation now appear in the conversation.
- Requires KaraDesk iOS SDK 1.4.0 and Android SDK 1.4.0, which `pod install` and Gradle pick up automatically.

## 1.3.0

- Integration cards on the home screen. When a workspace adds an integration card in Settings → Messenger, like its Statuspage status, the messenger's home screen shows a live summary, and tapping it opens the full details in the messenger.
- Flows can turn off typing. When a flow step asks people to choose from buttons or a dropdown and has typing turned off, the message box is replaced with "Choose an option above to continue" until they choose.
- Requires KaraDesk iOS SDK 1.3.0 and Android SDK 1.3.0, which `pod install` and Gradle pick up automatically.

## 1.2.0

- Track what people do in your app with `KaraDesk.trackEvent(name, metadata)`, for example `KaraDesk.trackEvent('Placed order', { total: 49.99, items: [{ sku: 'A-100', quantity: 2 }] })`. Metadata can hold text, numbers, booleans, null, dates, arrays and objects. The native iOS and Android SDKs save events on the device and send them in batches, including events tracked offline once the connection comes back.
- Requires KaraDesk iOS SDK 1.2.0 and Android SDK 1.2.0, which `pod install` and Gradle pick up automatically.

## 1.0.1

- Works with React Native 0.76 or later. Version 1.0.0 needed React Native 0.80.

## 1.0.0

- First release. Brings the KaraDesk messenger to React Native apps by bridging the KaraDesk iOS SDK (1.1.1 or later) and Android SDK (1.1.1).
- Initialize with your space ID and an app ID for each platform, sign users in and out, and update their details. Sign-in errors have a `code`, such as `identity_verification_failed` or `network`.
- Open the messenger at its home, the list of conversations, a new conversation (optionally with a message filled in), a specific conversation, the help center or an article, with or without its tabs. Close it, or check whether it's open.
- Read the unread conversation count, listen for changes, or use the `useUnreadConversationCount()` hook.
- Register for push notifications with the APNs token on iOS or the Firebase Cloud Messaging token on Android, recognize KaraDesk notifications and hand them to the SDK. Tapping a notification opens its conversation unless you turn that off.
- Turn in-app message previews on or off.
- Requires React Native 0.80 or later with the New Architecture, iOS 17 and Android 8.0 (API 26). Works with Expo development builds.
