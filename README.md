# Pixeldrain Downloader for macOS

Native macOS Pixeldrain downloader with automatic speed-limit bypass and mirror switching.

<img src="assets/screenshot.jpg" alt="Pixeldrain Downloader screenshot" width="520" />

## Features

- Paste, drag-and-drop, or auto-detect Pixeldrain file, album, and folder links from clipboard
- Automatic bypass routing and slow-mirror switching (configurable in Settings `⌘,`)
- Download albums and folders as individual files or a ZIP archive
- Standalone `.app` bundle with `aria2c` included

## Install (macOS 14+ Apple Silicon)

1. Download `Pixeldrain-Downloader-macOS-arm64.zip` from [Releases](../../releases).
2. Unzip and move `Pixeldrain Downloader.app` to `/Applications/`.
3. If Gatekeeper blocks the unsigned app, right-click → **Open** (or run `xattr -dr com.apple.quarantine "/Applications/Pixeldrain Downloader.app"`).

## Build from Source

Requires Xcode, [XcodeGen](https://github.com/yonaskolb/XcodeGen), and `aria2`:

```bash
brew install xcodegen aria2
./scripts/build_app.sh
cp -R "dist/Pixeldrain Downloader.app" /Applications/
```

Run tests:

```bash
xcodegen generate
xcodebuild test -project PixeldrainDownloader.xcodeproj -scheme PixeldrainDownloader -derivedDataPath .deriveddata -destination 'platform=macOS'
```
