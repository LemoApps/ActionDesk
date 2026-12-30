# ActionDesk

**Frame a shot, control your DJI Osmo Action 5 Pro and copy footage to your Mac.**

[简体中文](README.md) · [Releases](../../releases) · [Guide & privacy](GUIDE.md) · [Report a problem](../../issues)

> **Public beta v4.4.0-beta.1** · Apple silicon · macOS 14.4+ · Action 5 Pro
> Ad hoc signed, without Developer ID or Apple notarization. macOS may block launch. Check the source and checksum before installing. Keep system protections enabled. Test with disposable footage and retain camera originals.

![ActionDesk connection screen with camera controls and monitoring tools](images/preview-en.png)

Set up your camera out of reach and check framing, adjust exposure or start recording from your desk. The teleprompter, grid and exposure aids appear only on the Mac.

All features are free. No account, subscription or activation is required. Click the globe to switch between English and Simplified Chinese. In Settings, select System to follow your Mac’s preferred language. This repository hosts release information, documentation and issue tracking. The application source is private.

## Get started

You need an Apple silicon Mac running macOS 14.4 or later and a DJI Osmo Action 5 Pro. Other cameras have not been verified.

1. Choose **ActionDesk-4.4.0-beta.1-arm64.dmg** under the release assets. The automatic GitHub source archives contain repository materials only. If there is no disk image yet, the installer has not been published.
2. Open the disk image, drag ActionDesk to Applications and launch it there. The player and camera service are included.
3. Power on the camera and disconnect other controllers. Click **Connect**, check the name, then confirm. Allow Bluetooth and Local Network access. Approve pairing on the camera if prompted.

The Mac switches to the camera hotspot, which can interrupt internet access. For another camera, disconnect first, then open **Settings** and choose **Select camera**.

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

## Feedback

Tell us what worked or failed in [Issues](../../issues). Include the app, macOS and camera firmware versions. Omit private footage, hardware identifiers and raw logs. This free beta has no payment codes.

ActionDesk is an independent third-party tool, unaffiliated with DJI. Third-party notices are included with the app.
