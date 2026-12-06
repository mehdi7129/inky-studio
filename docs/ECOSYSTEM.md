# Inky ecosystem

| Project | What to use |
|---|---|
| [Inky Studio](https://github.com/mehdi7129/inky-studio) | SwiftUI iPhone app and local PHOTO service. [iOS build and fork guide](ios/CURRENT-RELEASE.md) |
| [InkyOS](https://github.com/mehdi7129/inkyOS) | Raspberry Pi image builder, first boot, Wi-Fi and e-paper integration. [Generic image 2026.11.27-rc3](https://github.com/mehdi7129/inkyOS/releases/tag/2026.11.27-rc3) |
| [inkyImager](https://github.com/mehdi7129/inkyImager) | macOS 14+ SD writer. [Universal DMG 0.1.5](https://github.com/mehdi7129/inkyImager/releases/download/v0.1.5/inkyImager-0.1.5-Universal.dmg) |

inkyImager 0.1.5 contains InkyOS 2026.11.27-rc3 with PHOTO service 0.5.0rc4.
Prepare a new card with inkyImager, boot the frame and scan its QR on an iPhone
on the same network. Review the [display compatibility matrix](https://github.com/mehdi7129/inkyOS/blob/main/docs/DISPLAY-COMPATIBILITY.md)
before installing on a new screen. The generic image is a prerelease.

## Source versions

| Component | Released source | License for project code |
|---|---|---|
| SwiftUI app 1.0.1 (22) | [Public source prerelease](releases/ios-v1.0.1-build22.md) | [MIT](../LICENSE) |
| PHOTO service 0.5.0rc6 | [Backend source and wheel](https://github.com/mehdi7129/inky-studio/releases/tag/imager-backend-0.5.0rc6) | [MIT](../LICENSE) |
| SwiftUI app 1.0.1 (20) and PHOTO service 0.5.0rc5 | [Public source prerelease](releases/ios-v1.0.1-build20.md) | [MIT](../LICENSE) |
| SwiftUI app 1.0.0 (19) | [iOS source snapshot](https://github.com/mehdi7129/inky-studio/tree/ios-v1.0.0-build19/ios) with [build provenance](releases/ios-v1.0.0-build19.json) | [MIT](../LICENSE) |
| PHOTO service 0.5.0rc4 | [Backend source snapshot](https://github.com/mehdi7129/inky-studio/tree/imager-backend-0.5.0rc4/server) | [MIT](../LICENSE) |
| InkyOS 2026.11.27-rc3 | [Image assembly sources](https://github.com/mehdi7129/inkyOS/tree/2026.11.27-rc3) | [MIT](https://github.com/mehdi7129/inkyOS/blob/main/LICENSE) |
| inkyImager 0.1.5 | [Mac app sources](https://github.com/mehdi7129/inkyImager/tree/v0.1.5) | [MIT](https://github.com/mehdi7129/inkyImager/blob/main/LICENSE) |

InkyOS rc3 and inkyImager 0.1.5 bundle PHOTO 0.5.0rc4. To test the full recovery workflow in build 22, use the [InkyOS rc4 preview](https://github.com/mehdi7129/inkyOS/releases/tag/2026.11.27-rc4) or the [inkyImager 0.1.6 preview](https://github.com/mehdi7129/inkyImager/releases/tag/v0.1.6), which bundle PHOTO 0.5.0rc6.

The projects use separate repositories and release tags. The iPhone app and
the frame communicate over the PHOTO API. The Mac app embeds a pinned InkyOS
image. You can replace the iPhone app or build your own client against a
compatible frame without changing the Mac installer or rebuilding the OS.

Third-party components keep their own licenses. Follow the iOS guide for the
pinned Mbed TLS build, and keep the upstream notices when distributing a fork.
