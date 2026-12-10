# tvOS in-app messages

> Starting with Braze Swift SDK 20.0.0, you can display modal and modal image in-app messages on tvOS, Apple's operating system for Apple TV. This article walks you through setting the in-app message presenter, presenting your first in-app message, and customizing the default tvOS design.

## Prerequisites

Before you start, make sure you have the following:

- Braze Swift SDK 20.0.0 or later
- The Braze Swift SDK set up in your tvOS app, including the BrazeUI library. For steps, see [tvOS support](https://www.braze.com/docs/developer_guide/platforms/swift/tvos).

## Set up in-app messages

Complete the following steps to set the in-app message presenter and confirm that in-app messages display on tvOS.

### Step 1: Set the in-app message presenter

In your `AppDelegate`, import `BrazeUI`. After you initialize Braze, create a `BrazeInAppMessageUI` and set it as the in-app message presenter.

```swift
import BrazeKit
import BrazeUI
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

    let inAppMessageUI = BrazeInAppMessageUI()
    braze.inAppMessagePresenter = inAppMessageUI

    AppDelegate.braze = braze
    return true
  }
}
```

Replace `YOUR-APP-IDENTIFIER-API-KEY` and `YOUR-BRAZE-ENDPOINT` with the API key and SDK endpoint from [tvOS support](https://www.braze.com/docs/developer_guide/platforms/swift/tvos#step-1-get-your-ios-apps-api-key).

#### Update in-app message code shared with iOS

If your iOS and tvOS targets share the same initialization code, you already create `BrazeInAppMessageUI` and set it as the presenter, so no additional presenter setup is needed. However, the iOS in-app message views, such as `ModalView`, `SlideupView`, `FullView`, and `HtmlView`, and their `Attributes` aren't available on tvOS. Wrap any code that references them, including `BrazeInAppMessageUIDelegate` customizations and subclasses, in `#if !os(tvOS)`. Use `TVModalView` and `TVModalImageView` for tvOS.

### Step 2: Send a test in-app message

Now that you've set the in-app message presenter, send a test in-app message to confirm that it displays on tvOS.

1. In Braze, create an in-app message campaign and choose **Modal** or **Modal Image** as the message type.
2. Target the iOS app whose API key your tvOS app uses.
3. Launch your tvOS app and trigger the campaign.

The message appears with the default tvOS design. Use the Siri Remote to move focus between buttons and select one. Press **Menu** to dismiss the message.

## Customize in-app messages

The tvOS modal views, `BrazeInAppMessageUI.TVModalView` and `BrazeInAppMessageUI.TVModalImageView`, expose an `Attributes` struct to customize layout, fonts, corner radius, button style, focus appearance, and the close button.

To apply a customization to every message of a type, modify that view's `Attributes.defaults` before presenting messages. Modal and modal image messages each have their own defaults:

```swift
BrazeInAppMessageUI.TVModalView.Attributes.defaults.cornerRadius = 32
BrazeInAppMessageUI.TVModalView.Attributes.defaults.closeButtonVisibility = .hidden

BrazeInAppMessageUI.TVModalImageView.Attributes.defaults.cornerRadius = 32
BrazeInAppMessageUI.TVModalImageView.Attributes.defaults.closeButtonVisibility = .hidden
```

When the close button is hidden, users can still dismiss the message with the **Menu** button on the remote.

For more customization options, including per-message customization and subclassing, see [In-App Message UI Customization](https://braze-inc.github.io/braze-swift-sdk/documentation/braze/in-app-message-customization).

## Limitations

The default tvOS in-app message UI has the following limitations:

- Only modal and modal image in-app messages are supported. Other message types, such as slideup, full, full image, and HTML, aren't displayed on tvOS and report a `BrazeInAppMessageUI.Error.unsupportedMessageType` error.
- tvOS modals don't scroll. Headers are truncated to one line, and long message text is truncated.
