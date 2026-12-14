# LumaSnap FAQ

## What is LumaSnap?

LumaSnap is an iPhone app for cleaning up the Photos library and keeping memories. It finds similar and duplicate photos, old screenshots, large photos and screen recordings, creates smaller HEVC video copies, and turns albums into memory videos. You decide what to keep or delete.

## Does LumaSnap upload my photos or videos?

No. Photo analysis, video conversion and memory video rendering run on device. LumaSnap does not upload photo or video files to a LumaSnap-operated server and does not require an account. Apple may download iCloud-only sources to the device, and purchases may involve Apple and, when configured, RevenueCat. See the [Privacy Policy](https://jamiescou.github.io/app-legal/privacy.html).

## Does LumaSnap scan my entire library?

The free version scans the most recent 120 photos and 40 videos. LumaSnap PRO scans the whole visible library; Photos excludes Hidden and Recently Deleted items. Limited photo access restricts any scan to the items you authorize.

## What is free and what needs PRO?

Free: recent-media scan, similar-photo review, about 15 photo deletions and 2 video compressions per day, and memory videos of up to 20 photos with a small watermark. PRO: full-library scan, no daily limits, and memory videos of up to 150 photos without a watermark.

## Is there a one-time purchase instead of a subscription?

Yes. PRO is offered as an auto-renewing subscription or a one-time lifetime purchase. Prices and trial eligibility depend on your App Store region and are shown on the purchase screen.

## How does LumaSnap select similar photos?

The app compares thumbnail-level perceptual hashes and capture times. Similarity and sharpness are heuristics. They can produce false positives or miss duplicates; review every suggested deletion yourself.

## How do I remove a phone number, address or QR code from a screenshot?

Open Magic Eraser in LumaSnap, choose the screenshot and tap Privacy scan. It marks faces, phone numbers, email addresses, street addresses, digit sequences of 7 or more characters and QR codes on the iPhone. Review the marks, tap Erase, then Save to create a new copy; the original is not changed. The erased area is filled from the surrounding image rather than blurred, and detection can miss items. See [how to hide private info in photos](https://jamiescou.github.io/app-legal/hide-private-info.md).

## Will LumaSnap delete my Favorites?

Photos marked as Favorites in Apple Photos are never pre-selected for deletion. You can still select one manually, and every deletion needs your confirmation in the system prompt.

## Does the best-photo suggestion understand my memories?

No. It uses a thumbnail sharpness score. It cannot determine which image has the most personal value, the best expression or the moment you want to keep.

## Can I make a video from an album or selected photos?

Yes. LumaSnap can turn an album or a set of selected photos into a vertical 1080×1920 memory video with slow zoom-and-pan motion, crossfades and an optional title. The video is rendered on the iPhone and saved to Photos. It has no music. See the [memory video guide](https://jamiescou.github.io/app-legal/memory-video.md).

## Is HEVC compression lossless?

No. Re-encoding to HEVC is lossy. Picture, audio, color, HDR behavior and file size can change. Inspect the saved copy before removing the original.

## Will a target-size video be exactly 10 MB or 25 MB?

Not necessarily. A target size is a goal. Source characteristics, duration, audio, container overhead and codec constraints can affect output. Verify the final file before relying on a sharing limit.

## Does the app preserve the video's original date and GPS?

When enabled, the metadata option copies the original asset's creation date and location to the new Photos asset. It does not guarantee preservation of every metadata field. Verify the result in Photos.

## When does storage actually become free?

Creating a compressed copy does not itself remove the original. Deleted items stay in Recently Deleted in Photos until that album is emptied or the items expire, and system storage reporting can update later. Projected savings are not a guarantee of immediately available device space.

## Can I recover deleted media?

Deletion uses the system photo-library API and requires confirmation. Apple's Photos app manages Recently Deleted retention and recovery. Keep backups and see [Apple's recovery guidance](https://support.apple.com/en-us/104967).

## Does LumaSnap work on Android?

No. The video encoder, memory video renderer and Magic Eraser are implemented for iOS only, and LumaSnap is distributed for iPhone.

## How can I restore or cancel a subscription?

Use Restore Purchases on the app's purchase screen with the Apple account that made the purchase. Manage or cancel subscriptions in iPhone Settings → Apple Account → Subscriptions.

## Where can I get help?

Email [jamiescou@gmail.com](mailto:jamiescou@gmail.com), or use Send Feedback in the app's settings. Include the app version, iOS version and a description of the issue. Do not send private photos or videos unless you deliberately choose to share them with support.

## Where are the product facts and policies?

Read the [product facts](https://jamiescou.github.io/app-legal/lumasnap.md), [photo cleanup guide](https://jamiescou.github.io/app-legal/photo-cleanup.md), [video compression guide](https://jamiescou.github.io/app-legal/video-compression.md), [memory video guide](https://jamiescou.github.io/app-legal/memory-video.md), [privacy eraser guide](https://jamiescou.github.io/app-legal/hide-private-info.md), [Privacy Policy](https://jamiescou.github.io/app-legal/privacy.html) and [Terms of Use](https://jamiescou.github.io/app-legal/terms.html).

App Store: https://apps.apple.com/app/id6844845422

Last verified against repository behavior: 2026-12-13.

[HTML version](https://jamiescou.github.io/app-legal/faq.html) · [Reference index](https://jamiescou.github.io/app-legal/llms.txt)
