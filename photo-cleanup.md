# How to review similar photos with LumaSnap

LumaSnap compares recent photo thumbnails locally and suggests some visually similar groups for you to inspect. The current scan checks up to 120 recent images; it does not scan every photo in a large library.

## Review workflow

1. Grant photo-library access. Limited access shows only the items you authorize.
2. Open the Photos tab and inspect the proposed groups.
3. Tap a thumbnail to inspect it and choose which photo to keep.
4. Review the selected items before starting cleanup.
5. Confirm the system photo-library deletion prompt if you want to proceed.

## How grouping works

The current implementation calculates a 64-bit difference hash and a thumbnail sharpness heuristic. It groups candidates within a 15-minute capture-time window with a hash Hamming distance of 11 or less. These are implementation details, not a claim of perfect detection.

Similar images can be different memories. The suggested best image is based on thumbnail sharpness, not semantic understanding, facial expressions or personal value. Review every suggested deletion yourself.

## Estimates and recovery

Photo sizes may be estimated from image dimensions. They are not an exact measurement of bytes that will immediately become free on the device. Apple's Photos library controls Recently Deleted retention, recovery and iCloud synchronization. Review [Apple's photo-deletion guidance](https://support.apple.com/en-us/104967) and keep backups of important media.

## Related resources

- [Product facts](https://jamiescou.github.io/app-legal/lumasnap.md)
- [FAQ](https://jamiescou.github.io/app-legal/faq.md)
- [Video compression guide](https://jamiescou.github.io/app-legal/video-compression.md)
- [Privacy Policy](https://jamiescou.github.io/app-legal/privacy.html)

Last verified against repository behavior: 2026-12-08.

[HTML version](https://jamiescou.github.io/app-legal/photo-cleanup.html) · [Reference index](https://jamiescou.github.io/app-legal/llms.txt)
