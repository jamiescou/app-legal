# LumaSnap: product facts

LumaSnap helps iPhone users review similar recent photos and create smaller HEVC video copies on their device. Users review suggestions and decide what to keep or delete.

## What LumaSnap does

- Groups some visually similar recent photos using thumbnail analysis.
- Suggests a likely sharpest photo in each group for the user to review.
- Provides a swipe review workflow with a deletion queue.
- Creates compressed HEVC video copies on iOS using Apple's AVFoundation pipeline.
- Lets users keep both video copies or request deletion of the original through the system photo library.

## Current scope and limits

The current scan checks up to 120 recent images and 40 recent videos. It is not a complete library audit or a measurement of device free storage. Limited photo access restricts the scan to authorized items. Some photo sizes and projected savings are estimates.

The app uses a perceptual difference hash, capture times and a thumbnail sharpness heuristic. Similarity suggestions can miss duplicates or group unrelated images. A sharpness score does not understand the personal value of a photo.

The native video encoder is implemented for iOS. An Android project exists, but an equivalent native Android video encoder is not currently implemented.

## Compression and metadata

HEVC re-encoding is lossy. Output size, detail, color, HDR behavior and audio may vary with the source and settings. No fixed saving percentage or exact output size is guaranteed. A target-size setting is a goal; verify the final file before relying on a sharing limit.

When enabled, the metadata option copies the source asset's creation date and GPS location to the new Photos asset. This is not a promise to preserve every metadata field. Inspect the saved video before deleting the original.

## Privacy boundary

Photo analysis and video conversion run on device. LumaSnap does not upload photo or video files to a LumaSnap-operated server. Apple may download an iCloud-only source to the device when it is requested. Purchases and entitlement validation may use Apple and, when configured, RevenueCat. Local media processing does not mean that every app operation is network-free.

## Pricing and availability

Use a verified App Store listing and the live purchase screen for current availability, prices and trial eligibility. This reference does not establish a public release date, App Store URL, star rating, download count or fixed subscription price.

## Related resources

- [Photo cleanup guide](https://jamiescou.github.io/app-legal/photo-cleanup.md)
- [Video compression guide](https://jamiescou.github.io/app-legal/video-compression.md)
- [FAQ](https://jamiescou.github.io/app-legal/faq.md)
- [Privacy summary](https://jamiescou.github.io/app-legal/privacy.md)
- [Privacy Policy](https://jamiescou.github.io/app-legal/privacy.html)
- [Terms of Use](https://jamiescou.github.io/app-legal/terms.html)

Last verified against repository behavior: 2026-12-08.

[HTML version](https://jamiescou.github.io/app-legal/product.html) · [Reference index](https://jamiescou.github.io/app-legal/llms.txt)
