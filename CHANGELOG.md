# Changelog

## [3.14.0] - Dec 8, 2026

- **A small native offer is now 150pt tall, up from 100pt.** Its card gained a 120×120 media view, which Google requires for full monetization, and it now shows Meta Audience Network and InMobi ads with their impressions counted. If your layout sizes the slot to a fixed 100pt, the card is clipped: size it from the container's height instead.
- Native feeds: an offer that fails to load (no fill, an image that didn't download) no longer pushes the rest of the feed down, and pages now arrive in the order they were requested.
- A `null` value in an offer flow's configuration no longer turns off every offer in that flow.
- With logging enabled, the SDK logs each feed offer it planned but couldn't show, with the position and the reason.
- Fewer analytics events are lost: events are sent before the app is suspended, also before the configuration has loaded and on launches in the background, and start-up events carry the session again on the UIScene lifecycle.
- Events carry the Firebase app instance ID and the AppsFlyer ID.
- To update, change the package version to 3.14.0.

## [3.13.6] - Dec 3, 2026

- The package now exposes only its public API. Internal types that 3.13.5 showed in its interface by mistake, such as the analytics event types, are gone, so code that named one of them stops compiling. Nothing else changes for your app.
- To update, change the package version to 3.13.6.

## [3.13.5] - Dec 1, 2026

First release of Apphud Pro for iOS.

- Interstitials, ad pop-ups and native offers from AdMob, AppLovin MAX and LevelPlay, chosen and timed by remote configuration.
- Ad revenue reporting for every ad shown.
- Purchases through the bundled Apphud SDK, with offers hidden from users who own what the configuration says.
- Started with your Apphud API key alone.
