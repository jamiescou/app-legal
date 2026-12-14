# How to review similar photos with LumaSnap

LumaSnap compares photo thumbnails locally and suggests groups of similar photos, exact duplicates, old screenshots and large photos for you to inspect. The free version scans the most recent 120 photos; LumaSnap PRO scans the whole visible library.

## Review workflow

1. Grant photo-library access. Limited access shows only the items you authorize.
2. Open the Photos tab and choose Similar, Categories, Junk or Swipe.
3. Tap a thumbnail to inspect it and choose which photo to keep.
4. Review the selected items before starting cleanup.
5. Confirm the system photo-library deletion prompt if you want to proceed.

## How grouping works

The current implementation calculates a 64-bit difference hash and a thumbnail sharpness heuristic. It groups candidates within a 15-minute capture-time window with a hash Hamming distance of 11 or less. Duplicate copies, such as an image saved twice or shared back from a chat app, are matched by an identical visual fingerprint regardless of capture time; the oldest copy or a favorite is kept by default. These are implementation details, not a claim of perfect detection.

Similar images can be different memories. The suggested best image is based on thumbnail sharpness, not semantic understanding, facial expressions or personal value. Review every suggested deletion yourself.

## Favorites and screenshots

Photos marked as Favorites in Apple Photos are never pre-selected for deletion. Screenshots older than 30 days are pre-selected in the Junk view because they are often no longer needed; you can deselect any of them.

## Estimates and recovery

Photo sizes may be estimated from image dimensions. They are not an exact measurement of bytes that will immediately become free on the device. Deleted items move to Recently Deleted in Photos, where Apple controls retention and recovery. Empty Recently Deleted to free the space sooner. Review [Apple's photo-deletion guidance](https://support.apple.com/en-us/104967) and keep backups of important media.

## Related resources

- [Free up iPhone storage](https://jamiescou.github.io/app-legal/free-up-iphone-storage.md)
- [Product facts](https://jamiescou.github.io/app-legal/lumasnap.md)
- [FAQ](https://jamiescou.github.io/app-legal/faq.md)
- [Video compression guide](https://jamiescou.github.io/app-legal/video-compression.md)
- [Privacy Policy](https://jamiescou.github.io/app-legal/privacy.html)

App Store: https://apps.apple.com/app/id6844845422

Last verified against repository behavior: 2026-12-13.

[HTML version](https://jamiescou.github.io/app-legal/photo-cleanup.html) · [Reference index](https://jamiescou.github.io/app-legal/llms.txt)
