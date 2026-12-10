# How video compression works in LumaSnap

On iOS, LumaSnap uses Apple's AVFoundation pipeline to create an HEVC-compressed copy of a selected video and save it to Photos. The original stays in the library until you choose deletion and confirm the system prompt.

## Basic workflow

1. Grant access to the video in your Photos library.
2. Choose a video from the recent large-video list. The current scan checks up to 40 recent videos.
3. Choose a space-saving preset or a target-size goal.
4. Start compression and wait for the saved result.
5. Inspect the new copy in Photos, including picture, audio, orientation, date and location.
6. Keep both copies or request deletion of the original.

Batch selection processes selected videos sequentially using the balanced preset and metadata preservation. The batch result reports successful and failed jobs separately. Failed jobs should not be treated as saved copies.

## Is compression lossless?

No. HEVC re-encoding is lossy. Quality, color, HDR behavior, audio and file size depend on the source and encoder settings. A smaller file does not imply that the content is unchanged. Back up important originals and inspect output before removing them.

## Does a target size mean an exact size?

No. A target is a goal, not a guarantee of a file at or below that size. Duration, audio bitrate, container overhead and codec constraints can change the output. Check the final file against your messaging or email service's actual limit.

## What metadata is preserved?

When enabled, the metadata option copies the source asset's creation date and GPS location to the new Photos asset. It does not promise to preserve every metadata field. Check the result in Photos.

## Platform and connectivity

The native HEVC encoder is implemented for iOS. Android video compression is not currently implemented. Media conversion runs locally, but requesting an iCloud-only source can involve a download to the device. Do not interpret local conversion as a guarantee that all media is available offline.

## Related resources

- [Product facts](https://jamiescou.github.io/app-legal/lumasnap.md)
- [FAQ](https://jamiescou.github.io/app-legal/faq.md)
- [Photo cleanup guide](https://jamiescou.github.io/app-legal/photo-cleanup.md)
- [Privacy Policy](https://jamiescou.github.io/app-legal/privacy.html)

Last verified against repository behavior: 2026-12-08.

[HTML version](https://jamiescou.github.io/app-legal/video-compression.html) · [Reference index](https://jamiescou.github.io/app-legal/llms.txt)
