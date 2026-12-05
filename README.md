# Desklace – downloads

**One mouse and keyboard for two computers.** Move the cursor off the edge of one screen and keep working on
the other computer – with your clipboard, files, sound and even whole windows coming along.

Desklace was called **Desk Flow** up to version 0.9.3; an installed Desk Flow updates itself to Desklace and
keeps its settings and paired computers.

This repository only hosts the **releases** of Desklace: the installer and the signed update files the app
downloads by itself. It contains no source code.

## Download

Get **`Desklace.exe`** from the [latest release](https://github.com/cezzat2/Desklace-releases/releases/latest)
and run it on **both** computers. The *Desklace Setup* wizard walks you through the install – no
administrator rights needed.

- Windows 10 or 11, 64-bit.
- Both computers on the same network. If Windows Firewall asks, allow Desklace on **private networks**.
- Windows may show a SmartScreen warning because the app isn't code-signed yet: click *More info → Run anyway*.

### Mac (beta)

A Mac can be paired with a Windows PC: get **`Desklace-macOS-AppleSilicon.zip`** (M1 and newer) or
**`Desklace-macOS-Intel.zip`** from the same release. macOS 12 or newer. It is new and not yet tested on many Macs.

The Mac app has a basic (ad-hoc) signature but isn't notarized by Apple, so the first launch takes a few steps:

1. Unzip it and move **Desklace** to the Applications folder.
2. Right-click Desklace and choose *Open → Open*.
3. Allow Desklace under *System Settings → Privacy & Security → Accessibility* and *Input Monitoring*.

If macOS still refuses to open it, run these once in Terminal and try again:
`xattr -dr com.apple.quarantine /Applications/Desklace.app` and
`codesign --force --deep -s - /Applications/Desklace.app`

From 0.9.6 on, a copy in the Applications folder updates itself from this page (a copy elsewhere shows
a link to the new download). macOS may ask for the permissions again after an update.

Desklace keeps itself up to date from this page. Every update is checked against a signed manifest
(`desklace-release.json`) before it is used.

## License

Desklace is **free to use**, at home and at work, but it is **not open source**: the program may not be
modified, reverse engineered or redistributed. See [LICENSE](LICENSE).
