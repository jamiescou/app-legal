# LumaSnap: product facts

LumaSnap is an iPhone app for cleaning up the Photos library and keeping memories. It finds similar and duplicate photos, old screenshots, large photos and screen recordings, creates smaller HEVC copies of videos, and turns an album or selected photos into a short memory video. Analysis and rendering run on the device. Users review suggestions and decide what to keep or delete.

## What LumaSnap does

- Groups visually similar photos and duplicate copies (the same image saved or downloaded more than once), and suggests a likely sharpest photo in each group for the user to review.
- Lists screenshots, Live Photos, large photos (6 MB or more), documents and other categories for quick review.
- Never pre-selects photos marked as Favorites in Photos; favorites in a similar group are kept by default.
- Provides a swipe review workflow with a deletion queue and a single system confirmation.
- Finds large videos, screen recordings and likely duplicate video takes.
- Creates compressed HEVC video copies on iOS using Apple's AVFoundation pipeline, with space-saving presets or a target-size goal.
- Makes a vertical 1080×1920 memory video from an album or selected photos, with slow zoom-and-pan motion, crossfades and an optional title, and saves it to Photos. In December and January, a year recap card on the overview screen builds the same kind of video from photos taken during the year. See the [memory video guide](https://jamiescou.github.io/app-legal/memory-video.md).
- Magic Eraser marks faces, portrait avatars, phone numbers, email addresses, street addresses, ID-like numbers, QR codes and text in a photo, fills the selected areas on device, and saves the result as a new copy. See [how to hide private info in photos](https://jamiescou.github.io/app-legal/hide-private-info.md).
- Shows device storage, space freed so far, and an optional monthly recap notification.

## Free and PRO

The free version scans the most recent 120 photos and 40 videos, and allows a daily amount of cleanup (currently 15 photo deletions and 2 video compressions per day). Free memory videos use up to 20 photos and carry a small "Made with LumaSnap" watermark. Magic Eraser and the other creative tools share 3 free runs per day.

LumaSnap PRO scans the whole visible photo library (Photos excludes Hidden and Recently Deleted items), removes the daily limits, and makes memory videos with up to 150 photos and no watermark. PRO is available as an auto-renewing subscription or a one-time lifetime purchase. Current prices and trial eligibility are shown on the App Store and on the in-app purchase screen.

## Limits

Similarity uses a perceptual difference hash, capture times and a thumbnail sharpness heuristic. It can miss duplicates or group different moments. A sharpness score does not understand the personal value of a photo. Some photo sizes and projected savings are estimates, not a measurement of free device storage.

The native video encoder and memory video renderer are implemented for iOS. An Android project exists, but equivalent Android encoders are not implemented.

## Compression and metadata

HEVC re-encoding is lossy. Output size, detail, color, HDR behavior and audio may vary with the source and settings. No fixed saving percentage or exact output size is guaranteed. When enabled, the metadata option copies the source's creation date and GPS location to the new Photos asset; it does not promise to preserve every metadata field.

## Privacy boundary

Photo analysis, video conversion and memory video rendering run on device. LumaSnap does not upload photo or video files to a LumaSnap-operated server and does not require an account. Apple may download an iCloud-only source to the device when it is requested. Purchases and entitlement validation may use Apple and, when configured, RevenueCat.

## Related resources

- [Free up iPhone storage](https://jamiescou.github.io/app-legal/free-up-iphone-storage.md)
- [Photo cleanup guide](https://jamiescou.github.io/app-legal/photo-cleanup.md)
- [Video compression guide](https://jamiescou.github.io/app-legal/video-compression.md)
- [Memory video guide](https://jamiescou.github.io/app-legal/memory-video.md)
- [How to choose a photo cleaner](https://jamiescou.github.io/app-legal/choosing-a-photo-cleaner.md)
- [Hide private info in photos](https://jamiescou.github.io/app-legal/hide-private-info.md)
- [FAQ](https://jamiescou.github.io/app-legal/faq.md)
- [Privacy summary](https://jamiescou.github.io/app-legal/privacy.md)

App Store: https://apps.apple.com/app/id6844845422

Last verified against repository behavior: 2026-12-13.

[HTML version](https://jamiescou.github.io/app-legal/product.html) · [Reference index](https://jamiescou.github.io/app-legal/llms.txt)
