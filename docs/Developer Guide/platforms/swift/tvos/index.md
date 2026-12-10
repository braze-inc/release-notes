# tvOS support

> Use the Braze Swift SDK to integrate with tvOS, Apple's operating system for Apple TV. This article covers the features the Swift SDK supports on tvOS and walks you through setting up the SDK in a tvOS app.

## Prerequisites

Before you start, make sure you have the following:

- tvOS 15.0 or later
- Xcode 26.0 or later
- A tvOS app project, or an existing iOS app that you're adding a tvOS destination to

## Supported features

The following table summarizes what the Braze Swift SDK supports on tvOS.

| Feature | Support |
|---|---|
| Analytics (sessions, custom events, purchases, and so on) | Supported |
| Feature Flags | Supported |
| In-app messages | [Modal and modal image messages](https://www.braze.com/docs/developer_guide/platforms/swift/tvos/in_app_messages) using the default UI. Other types aren't supported on tvOS. |
| Content Cards | [Headless UI](https://www.braze.com/docs/developer_guide/platforms/tv_and_ott#custom-ui) only |
| Banners | [Headless UI](https://www.braze.com/docs/developer_guide/platforms/tv_and_ott#custom-ui) only |
| Push notifications | Silent push notifications and badging only |
| Geofences | Not supported on tvOS |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Supported features" }

For a comparison with other TV and OTT platforms, see [TV and OTT integrations](https://www.braze.com/docs/developer_guide/platforms/tv_and_ott).

## Set up your tvOS app

Complete the following steps to connect your tvOS app to Braze, add the Braze Swift SDK, and initialize Braze.

### Step 1: Get your iOS app's API key

Your tvOS app uses the API key and SDK endpoint of an iOS app in Braze. If your iOS app already uses Braze, reuse its credentials. Otherwise, create a new iOS app.

**Warning:**


When you add your app in **Settings** > **App Settings**, select **iOS** as the platform. If you select **tvOS**, you can't customize in-app messages for tvOS.



1. In Braze, go to **Settings** > **App Settings**.
2. If your iOS app already uses Braze, select that app. Otherwise, create a new app:
   1. Select **Add App**.
   2. Enter a name for your app.
   3. Select **iOS** as the platform.
   4. Select **Add App**.
3. Take note of your app's API key and SDK endpoint. You'll use these to configure your app in Xcode.

### Step 2: Install the SDK

Add the **BrazeKit** and **BrazeUI** libraries to your tvOS target using Swift Package Manager or a manual integration, the same installation methods that iOS supports. BrazeUI provides the in-app message views for tvOS. For full installation steps, see [Integrating the Swift SDK](https://www.braze.com/docs/developer_guide/sdk_integration?sdktab=swift).

#### Add tvOS to an existing iOS integration

If your app already integrates the Braze Swift SDK for iOS, you don't need to reinstall the SDK. Instead, make BrazeKit and BrazeUI available to your tvOS target. The steps depend on how you integrated the SDK:

1. If you use Swift Package Manager, go to your target's **Frameworks, Libraries, and Embedded Content**. Confirm that **BrazeKit** and **BrazeUI** are listed and that their platform filter includes tvOS.
2. If you use a manual integration, add the `appletvos` and `appletvsimulator` slices of the BrazeKit and BrazeUI XCFrameworks to your tvOS target.

**Note:**


BrazeUI is available on tvOS starting with Braze Swift SDK 20.0.0. If your app uses an earlier version, update the SDK first. Swift SDK 20.0.0 and later aren't published to CocoaPods. If your app uses CocoaPods, [migrate to Swift Package Manager or a manual integration](https://www.braze.com/docs/developer_guide/sdk_integration?sdktab=swift) first. For more information, see the [CocoaPods deprecation announcement](https://github.com/braze-inc/braze-swift-sdk/issues/204).



### Step 3: Initialize Braze

In your `AppDelegate`, initialize Braze with your API key and endpoint.

```swift
import BrazeKit
import UIKit

class AppDelegate: UIResponder, UIApplicationDelegate {

  static var braze: Braze?

  func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    let configuration = Braze.Configuration(
      apiKey: "YOUR-APP-IDENTIFIER-API-KEY",
      endpoint: "YOUR-BRAZE-ENDPOINT"
    )
    let braze = Braze(configuration: configuration)

    AppDelegate.braze = braze
    return true
  }
}
```

Replace `YOUR-APP-IDENTIFIER-API-KEY` with the API key from [step 1](#step-1-get-your-ios-apps-api-key) and `YOUR-BRAZE-ENDPOINT` with your SDK endpoint.

#### Update initialization code shared with iOS

If your iOS and tvOS targets share the same initialization code, your tvOS target uses the same API key and endpoint as your iOS target, so you don't need platform-specific configuration. However, push notification actions aren't available on tvOS. For example, `Braze.Notifications.Payload.actionIdentifier` doesn't exist on tvOS, and notification service and content extensions are iOS-only. To make your shared code build for tvOS, wrap this code in `#if !os(tvOS)`.

## Next steps

Now that you've set up the Braze Swift SDK in your tvOS app, [display in-app messages on tvOS](https://www.braze.com/docs/developer_guide/platforms/swift/tvos/in_app_messages).
