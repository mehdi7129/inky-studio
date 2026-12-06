# Inky Studio for iPhone 1.0.1 (22)

The App Store update submitted on December 6, 2026 adds 11 interface localizations to the French launch. Inky Studio follows the iPhone’s preferred language in Arabic, English, French, German, Italian, Japanese, Korean, Portuguese, Simplified Chinese, Spanish and Traditional Chinese.

- Scan the frame’s QR and unlock access with Face ID or your iPhone passcode. Password-based pairing verifies the frame before sending the password over pinned HTTPS.
- Reconnect to a previously paired frame after a restart or a local address change when a verified address is available.
- Reopen the import screen to resume an interrupted upload. With PHOTO 0.5.0rc6, the frame records a receipt so retrying the same upload does not add a second queue item.

## Build and compatibility

Use iOS 18 or later and follow the [Xcode build guide](../../ios/README.md). For testing endpoint recovery and upload receipts together, use [PHOTO 0.5.0rc6](https://github.com/mehdi7129/inky-studio/releases/tag/imager-backend-0.5.0rc6), included in the [InkyOS rc4](https://github.com/mehdi7129/inkyOS/releases/tag/2026.11.27-rc4) and [inkyImager 0.1.6](https://github.com/mehdi7129/inkyImager/releases/tag/v0.1.6) previews.

The iOS runtime source used for Apple’s signed build is preserved in commit [`01e9c9a`](https://github.com/mehdi7129/inky-studio/commit/01e9c9aa09ac83d920e288ab2199a87139c7d20a). The archive was built with Xcode 27.2 (27B52) using `MARKETING_VERSION=1.0.1` and `CURRENT_PROJECT_VERSION=22`. The GitHub tag sets those version values in the project and includes the release documentation.

The release candidate passed the French and English iPhone Simulator suites, with 374 tests passed and one skipped in each language. The signed archive includes all 11 localizations. The full QR-to-display workflow on a physical frame still needs verification for this update.

[French App Store listing](https://apps.apple.com/fr/app/inky-studio/id6816637620) · [Earlier build 19](ios-v1.0.0-build19.md)
