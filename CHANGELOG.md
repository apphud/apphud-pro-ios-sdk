# Changelog

## [3.13.6] - Dec 3, 2026

- The package now exposes only its public API. Internal types that 3.13.5 showed in its interface by mistake, such as the analytics event types, are gone, so code that named one of them stops compiling. Nothing else changes for your app.
- To update, change the package version to 3.13.6.

## [3.13.5] - Dec 1, 2026

First release of Apphud Pro for iOS.

- Interstitials, ad pop-ups and native offers from AdMob, AppLovin MAX and LevelPlay, chosen and timed by remote configuration.
- Ad revenue reporting for every ad shown.
- Purchases through the bundled Apphud SDK, with offers hidden from users who own what the configuration says.
- Started with your Apphud API key alone.
