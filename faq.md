# LumaSnap FAQ

## What is LumaSnap?

LumaSnap is an iPhone photo-library review and video compression utility. It helps you inspect similar recent photos and create smaller video copies locally. You decide what to keep or delete.

## Does LumaSnap upload my photos or videos?

Photo analysis and video conversion run on device. LumaSnap does not upload photo or video files to a LumaSnap-operated server. Apple may download iCloud-only sources to the device, and purchases may involve Apple and, when configured, RevenueCat. See the [Privacy Policy](https://jamiescou.github.io/app-legal/privacy.html).

## Does LumaSnap scan my entire library?

No. The current scan checks up to 120 recent images and 40 recent videos. Limited photo access restricts the scan to authorized items. A clean scan is not proof that the rest of the library has no duplicates or large videos.

## How does LumaSnap select similar photos?

The app compares thumbnail-level perceptual hashes and capture times. Similarity and sharpness are heuristics. They can produce false positives or miss duplicates; review every suggested deletion yourself.

## Does the best-photo suggestion understand my memories?

No. It uses a thumbnail sharpness score. It cannot determine which image has the most personal value, the best expression or the moment you want to keep.

## Is HEVC compression lossless?

No. Re-encoding to HEVC is lossy. Picture, audio, color, HDR behavior and file size can change. Inspect the saved copy before removing the original.

## Will a target-size video be exactly 10 MB or 25 MB?

Not necessarily. A target size is a goal. Source characteristics, duration, audio, container overhead and codec constraints can affect output. Verify the final file before relying on a sharing limit.

## Does the app preserve the video's original date and GPS?

When enabled, the current metadata option copies the original asset's creation date and location to the new Photos asset. It does not guarantee preservation of every metadata field. Verify the result in Photos.

## When does storage actually become free?

Creating a compressed copy does not itself remove the original. Photos may retain deleted originals in Recently Deleted, and system storage reporting can update later. Projected savings are not a guarantee of immediately available device space.

## Can I recover deleted media?

Deletion uses the system photo-library API and requires confirmation. Apple's Photos app manages Recently Deleted retention and recovery. Keep backups and see [Apple's recovery guidance](https://support.apple.com/en-us/104967).

## Can LumaSnap compress videos on Android?

The native video encoder is currently implemented for iOS. An equivalent Android encoder is not implemented, so Android video compression should not be assumed available.

## How can I restore or cancel a subscription?

Use Restore Purchases on the app's paywall with the Apple account that made the purchase. Manage or cancel subscriptions in iPhone Settings → Apple Account → Subscriptions. Available plans and trials depend on the live App Store offering.

## Where can I get help?

Email [jamiescou@gmail.com](mailto:jamiescou@gmail.com). Include the app version, iOS version and a description of the issue. Do not send private photos or videos unless you deliberately choose to share them with support.

## Where are the product facts and policies?

Read the [product facts](https://jamiescou.github.io/app-legal/lumasnap.md), [photo cleanup guide](https://jamiescou.github.io/app-legal/photo-cleanup.md), [video compression guide](https://jamiescou.github.io/app-legal/video-compression.md), [Privacy Policy](https://jamiescou.github.io/app-legal/privacy.html) and [Terms of Use](https://jamiescou.github.io/app-legal/terms.html).

Last verified against repository behavior: 2026-12-08.

[HTML version](https://jamiescou.github.io/app-legal/faq.html) · [Reference index](https://jamiescou.github.io/app-legal/llms.txt)
