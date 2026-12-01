# Apphud Pro SDK for iOS

Apphud Pro adds ad monetization and offers to an app that sells subscriptions with Apphud. It shows interstitials and
other offers at the right moments, fills native ad slots in your screens, and reports ad revenue, while Apphud keeps
handling purchases. Which offers a user sees, and when, is configured remotely by the Apphud team, so your code only
starts the SDK and tells it which screen the user is on.

Apphud Pro includes the Apphud SDK. Your Apphud API key is the only credential it needs.

## Requirements

- iOS 15 or later, Xcode 15 or later.
- Swift Package Manager. CocoaPods is not supported.
- `-ObjC` in **Other Linker Flags** of your app target. The ad networks inside the package load parts of themselves by
  name at run time; without the flag they fail at launch, not at build time.
- Your app's own `GoogleService-Info.plist` in the app bundle, as for any Firebase app. The SDK reports analytics
  through Firebase and configures it from that file; without it, nothing reaches Firebase.

## Installation

In Xcode, choose **File → Add Package Dependencies…**, enter

```
https://github.com/apphud/apphud-pro-ios-sdk
```

pick the latest version and add the `ApphudProSDK` product to your app target. Then add `-ObjC` to **Build Settings →
Other Linker Flags**.

In `Package.swift`:

```swift
.package(url: "https://github.com/apphud/apphud-pro-ios-sdk", exact: "3.13.5")
```

with `.product(name: "ApphudProSDK", package: "apphud-pro-ios-sdk")` in your target's dependencies.

## Setup

Start the SDK once, as early as possible, from `application(_:didFinishLaunchingWithOptions:)`:

```swift
import ApphudProSDK

ApphudPro.Builder()
    .setApiKey("<your Apphud API key>")
    .setAdmob(AdmobConfiguration(isEnabled: true))
    .setApplovin(AppLovinConfiguration(sdkKey: "<your AppLovin SDK key>"))
    .setIronSource(IronSourceConfiguration(key: "<your LevelPlay app key>", isDebug: false))
    .build()
```

Configure only the ad networks you use. Each one still needs its own setup in `Info.plist` as its documentation
describes, such as `GADApplicationIdentifier` for AdMob and the `SKAdNetworkItems` of every network you serve.

If your app uses scenes, forward scene connections and URLs from your scene delegate:

```swift
func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
    ApphudPro.scene(scene, willConnectTo: session, options: connectionOptions)
}

func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
    ApphudPro.scene(scene, openURLContexts: URLContexts)
}
```

`ApphudPro.didFinishInitialization` is called once the SDK is ready.

## Don't start Apphud yourself

Apphud Pro starts the Apphud SDK with your API key. Remove any `Apphud.start(...)` call from your app: Apphud accepts
one start per launch, so a second one is ignored and whichever runs first decides how Apphud is configured.

## Purchases

Sell and check access through Apphud, exactly as before. Apphud runs in its normal mode: it makes and finishes
purchases.

```swift
import ApphudSDK

let result = await Apphud.purchase(product)
let isPremium = Apphud.hasPremiumAccess()
```

Apphud Pro reads what the user owns from Apphud, so offers set up to be hidden from subscribers stay hidden from
them, including right after a purchase.

## Telling the SDK where the user is

Offers are triggered by screens. Report each screen as the user reaches it:

```swift
ApphudPro.screenView(name: "home")
```

Use the screen names agreed with the Apphud team. Custom events go through `ApphudPro.logEvent(name:properties:)`.

## Native offers

To fill a slot in your own layout, load an offer for its placement and add the returned view:

```swift
ApphudPro.loadStaticOffer(
    for: "<placement id>",
    viewController: self,
    onOfferLoaded: { container in
        slot.addSubview(container.view)
        slotHeight.constant = container.height
    }
)
```

For feeds, `loadRepeatingOffers(for:contentItemCount:viewController:onOffersLoaded:)` returns one offer per position
the configuration assigns, and `loadNextRepeatingOffers` continues as the user scrolls. Placement ids come from the
Apphud team.

## Users

If your app has accounts, identify the user after sign-in and log them out on sign-out. Apphud is identified with the
same id.

```swift
ApphudPro.setUserID(uid: "<your user id>")
ApphudPro.logoutUser()
```

## Privacy

`ApphudPro.requestTrackingAuthorization()` shows the App Tracking Transparency prompt; add
`NSUserTrackingUsageDescription` to `Info.plist` first. If the user refuses analytics in your consent flow, call
`ApphudPro.optOutAnalytics()`; `ApphudPro.optInAnalytics()` turns it back on.

## Revenue reported twice

If you pass an AppsFlyer configuration with `setAppsFlyer`, AppsFlyer records purchase revenue from the device. If you
also have Apphud's AppsFlyer integration switched on in the Apphud dashboard, the same purchase can be counted twice
in AppsFlyer. Use one or the other for purchase revenue.

## Release notes

See [CHANGELOG.md](CHANGELOG.md) and the [releases](https://github.com/apphud/apphud-pro-ios-sdk/releases).
