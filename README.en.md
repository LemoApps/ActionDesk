# ActionDesk

**Frame a shot, control your DJI Osmo Action 5 Pro and copy footage to your Mac.**

[简体中文](README.md) · [Releases](../../releases) · [Download folder](#where-downloads-are-saved) · [Guide & privacy](GUIDE.md) · [Report a problem](../../issues)

> **Public beta v4.4.0-beta.1** · Apple silicon · macOS 14.4+ · Action 5 Pro
>
> **macOS may block the first launch.** This beta uses an ad hoc signature. It has no Developer ID distribution signature or Apple notarization. [How to verify the download and open ActionDesk](#if-macos-blocks-the-first-launch)

![ActionDesk connection screen with camera controls and monitoring tools](images/preview-en.png)

Set up your camera out of reach and check framing, adjust exposure or start recording from your desk. The teleprompter, grid and exposure aids appear only on the Mac.

All features are free. No account, subscription or activation is required. Click the globe to switch between English and Simplified Chinese. In Settings, select System to follow your Mac’s preferred language. This repository hosts release information, documentation and issue tracking. The application source is private.

## Get started

You need an Apple silicon Mac running macOS 14.4 or later and a DJI Osmo Action 5 Pro. Other cameras have not been verified.

1. Download **ActionDesk-4.4.0-beta.1-arm64.dmg** and **SHA256.txt** from [the public beta release](https://github.com/LemoApps/ActionDesk/releases/tag/v4.4.0-beta.1). The Source code archives contain documentation and images only.
2. [Verify the download](#if-macos-blocks-the-first-launch), open the disk image and drag ActionDesk to Applications. Launch it from there.
3. Power on the camera and disconnect other controllers. Click **Connect**, check the name, then confirm. Allow Bluetooth and Local Network access. Approve pairing on the camera if prompted.

The Mac switches to the camera hotspot, which can interrupt internet access. For another camera, disconnect first, then open **Settings** and choose **Select camera**.

## If macOS blocks the first launch

Use these steps only if macOS says it **cannot verify the developer** or **Apple cannot check the app for malicious software**. Proceed only if you trust the publisher and have verified the download.

1. **Check the download.** Save `ActionDesk-4.4.0-beta.1-arm64.dmg` and `SHA256.txt` from [the release page](https://github.com/LemoApps/ActionDesk/releases/tag/v4.4.0-beta.1) in Downloads without renaming them. Open Terminal and run `cd ~/Downloads && shasum -a 256 -c SHA256.txt`. The installer name should be followed by `OK`. This confirms a file match. It does not certify the app's safety.
2. **Try opening the app.** Drag ActionDesk to Applications and double-click it there. If the warning above appears, choose **Done** or **Cancel** and keep the app.
3. **Allow ActionDesk only.** Within an hour of that attempt, go to **Apple menu → System Settings → Privacy & Security**. Scroll to **Security**, find ActionDesk and choose **Open Anyway**. Some versions show **Open** first. Confirm and authenticate if prompted. You can usually double-click the app normally from then on.

**No button?** Try opening the app from Applications again and recheck Settings. On a managed Mac, contact your administrator.

**Stop if the checksum fails or macOS reports damage, malware or a threat to your Mac.** Keep system protections enabled. Check the download source and [report the issue](https://github.com/LemoApps/ActionDesk/issues).

[Apple's guide to safely opening apps](https://support.apple.com/en-us/102445)

## On set

- **Preview** — Follow camera orientation automatically, lock it manually, or check the histogram and zebra overlay. The 720p preview is separate from the recording format.
- **Controls** — Check the recording format, ISO, shutter and white balance. Zoom depends on camera mode and settings. Verify recording on the camera for critical shots.
- **Media** — Browse a grid or sortable list, filter by date, preview clips and pause or retry transfers. Verify local copies before deleting originals.

<details>
<summary>Exposure controls and download queue</summary>

Offline UI examples with simulated readings and transfer speeds.

![Exposure and white balance](images/controls-en.png)

![Download queue](images/downloads-en.png)

</details>

## Where downloads are saved

Photos and videos from your camera go to **Movies → ActionDesk** (`~/Movies/ActionDesk`) by default. In Finder, press **⇧⌘G**, paste this path and press Return.

- **Open the current folder** by clicking the folder icon at the bottom left of **Media**.
- **Change the destination** after transfers finish by choosing **Media → Save to** and selecting a folder. ActionDesk remembers that folder for future downloads.

## Feedback

Tell us what worked or failed in [Issues](../../issues). Include the app, macOS and camera firmware versions. Omit private footage, hardware identifiers and raw logs. This free beta has no payment codes.

ActionDesk is an independent third-party tool, unaffiliated with DJI. Third-party notices are included with the app.
