# How video compression works in LumaSnap

On iOS, LumaSnap uses Apple's AVFoundation pipeline to create an HEVC-compressed copy of a selected video and save it to Photos. The original stays in the library until you choose deletion and confirm the system prompt.

## Basic workflow

1. Grant access to the video in your Photos library.
2. Choose a video from the large-video list. The free version scans the 40 most recent videos; PRO scans the whole visible library. Screen recordings and likely duplicate takes are listed separately.
3. Choose a space-saving preset or a target-size goal.
4. Start compression and wait for the saved result.
5. Inspect the new copy in Photos, including picture, audio, orientation, date and location.
6. Keep both copies or request deletion of the original.

Batch selection processes selected videos sequentially using the balanced preset and metadata preservation. The batch result reports successful and failed jobs separately. The free version compresses 2 videos per day; PRO removes the daily limit.

## Is compression lossless?

No. HEVC re-encoding is lossy. Quality, color, HDR behavior, audio and file size depend on the source and encoder settings. A smaller file does not imply that the content is unchanged. Back up important originals and inspect output before removing them.

## Does a target size mean an exact size?

No. A target is a goal, not a guarantee of a file at or below that size. Duration, audio bitrate, container overhead and codec constraints can change the output. See [compressing a video for sharing](https://jamiescou.github.io/app-legal/compress-video-for-sharing.md).

## What metadata is preserved?

When enabled, the metadata option copies the source asset's creation date and GPS location to the new Photos asset. It does not promise to preserve every metadata field. Check the result in Photos.

## Platform and connectivity

The native HEVC encoder is implemented for iOS. Android video compression is not currently implemented. Media conversion runs locally, but requesting an iCloud-only source can involve a download to the device.

## Related resources

- [Product facts](https://jamiescou.github.io/app-legal/lumasnap.md)
- [Compress a video for sharing](https://jamiescou.github.io/app-legal/compress-video-for-sharing.md)
- [FAQ](https://jamiescou.github.io/app-legal/faq.md)
- [Photo cleanup guide](https://jamiescou.github.io/app-legal/photo-cleanup.md)
- [Privacy Policy](https://jamiescou.github.io/app-legal/privacy.html)

App Store: https://apps.apple.com/app/id6844845422

Last verified against repository behavior: 2026-12-13.

[HTML version](https://jamiescou.github.io/app-legal/video-compression.html) · [Reference index](https://jamiescou.github.io/app-legal/llms.txt)
