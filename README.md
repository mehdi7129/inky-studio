# Inky Studio

Send photos from an iPhone to an Inky e-paper frame on your local network. Scan the frame’s QR, unlock with Face ID or your iPhone passcode, then choose, crop and send a photo. You can also manage the queue, history and display schedule, and share access with another iPhone.

[Build and fork the iPhone app](ios/README.md) · [PHOTO API](docs/PHOTO-API.md) · [Screenshots](docs/ios/screenshots/README.md) · [MIT license](LICENSE)

## Get started

| Component | Download or source |
| --- | --- |
| iPhone app | [Inky Studio on the App Store](https://apps.apple.com/fr/app/inky-studio/id6816637620) (France), iOS 18 or later. [1.0.1 (22) source for Xcode](https://github.com/mehdi7129/inky-studio/releases/tag/ios-v1.0.1-build22). |
| Frame system | [InkyOS 2026.11.27-rc3](https://github.com/mehdi7129/inkyOS/releases/tag/2026.11.27-rc3), a Raspberry Pi image with PHOTO service 0.5.0rc4. |
| Mac SD writer | [inkyImager 0.1.5 Universal (.dmg)](https://github.com/mehdi7129/inkyImager/releases/download/v0.1.5/inkyImager-0.1.5-Universal.dmg), macOS 14 or later, Intel and Apple Silicon. |

1. For a new frame, check the [display compatibility matrix](https://github.com/mehdi7129/inkyOS/blob/main/docs/DISPLAY-COMPATIBILITY.md) and prepare an SD card with inkyImager. The writer erases the selected card.
2. Put the frame and iPhone on the same local network. Open **Scan a QR code** and allow camera and local network access.
3. Scan the frame’s QR within five minutes and confirm the iPhone unlock. If the initial QR has expired, restart the frame to display a new invitation. Choose a photo, crop it to the panel and add it to the display queue.
4. To share the frame, open **Settings → Share frame** on an authorized iPhone. The invitation is single-use and expires after five minutes.

This is a free, independent project for compatible hardware. You buy the screen and Raspberry Pi separately. Photos travel directly between the iPhone and frame on the LAN, with no cloud account.

## GitHub and App Store versions

Inky Studio **1.0.0 (19)** launched on the French App Store. The **1.0.1 (22)** update submitted to Apple on December 6, 2026 follows the iPhone’s preferred language across 11 localizations.

The update verifies the frame before sending a pairing password over pinned HTTPS. It can reconnect to a previously paired frame and resume an interrupted photo upload. For testing the full recovery workflow, use [PHOTO 0.5.0rc6](https://github.com/mehdi7129/inky-studio/releases/tag/imager-backend-0.5.0rc6). The frame and Mac downloads above use PHOTO 0.5.0rc4.

See the [build 22 release notes](docs/releases/ios-v1.0.1-build22.md) for the exact App Store source commit, compatible frame software and test coverage.

## Build and contribute

- [iPhone app and pinned TLS dependency](ios/README.md). Fork the SwiftUI app with your own bundle ID and Apple signing team.
- [PHOTO API](docs/PHOTO-API.md) for writing a new client. The [LAN runtime documentation](docs/IMAGER-LAN.md) explains the InkyOS QR, service configuration and invitation roles.
- [Python backend](server/README.md) for a local mock display and backend tests. The earlier React web interface and its installer remain available in this repository.
- [Ecosystem guide](docs/ECOSYSTEM.md) for source tags and licenses across all three projects.

Community contributions are welcome via GitHub issues and pull requests. Please test with synthetic QR and photo data.

## Thanks to Pimoroni

I started making these photo frames as gifts using Inky Impression displays. Thanks to the Pimoroni team for the encouragement and for adding Inky Studio to the community projects in the Inky library README. It means a lot to see this little project listed there. [Pimoroni’s Inky library](https://github.com/pimoroni/inky#other-resources)

## Support and license

[Support](https://inky-studio.netlify.app/support.html) · [Privacy](https://inky-studio.netlify.app/confidentialite.html) · [Security reports](SECURITY.md)

The project is [MIT licensed](LICENSE). Bundled dependencies retain their licenses and [third-party notices](ios/InkyStudio/Resources/ThirdPartyNotices.txt).
