# [App Package Inspector — Live demo](https://virajdubey0819.github.io/app-package-inspector-demo/)

Inspect a downloaded app package before installation. **Files stay on your device.** Your browser processes them locally without uploading, running, installing or mounting them.

This tool does not verify publisher signatures, detect data leaks or give a malware or safe-to-install verdict.

## Try it

1. Open the live demo and click **Try demo** to inspect a code-free Android sample.
2. Select **Try IPA demo** to see an iOS sample and its privacy declarations.
3. To inspect your own file, click **Choose another file** or drop it onto the page. The limit is 128 MiB per file.

## Checks and limitations

The report shows file size, the format detected from file contents and a SHA-256 fingerprint when available.

| Format | What it checks | What it can’t tell you |
| --- | --- | --- |
| APK | Package ID and declared permissions | Which permissions were granted or used |
| IPA | Bundle ID and privacy usage descriptions in the main app’s `Info.plist` | Entitlements, extension permissions or actual data use |
| EXE | PE32/PE32+ architecture, subsystem and section count | Whether the executable is an installer or what it does |
| MSI | Windows Installer database identifier | Product details or installation actions |
| DMG | UDIF disk image trailer | Which files or apps the image contains |
| PKG | Flat XAR package markers | What the payload contains or scripts do |

To compare fingerprints, paste the official SHA-256 for the exact download from an independently trusted source. A match means the file’s fingerprint agrees with that reference. It does not establish who published the file or how it behaves.
