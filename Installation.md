[Home](Home) › Installation

Download packages from [GitHub Releases](https://github.com/sykia/sange/releases/latest). The filenames below refer to **2.0.0**, whose published assets include `SHA256SUMS`. For another release, use its filenames and checksums.

## Choose a package

| Platform | Package for 2.0.0 |
| --- | --- |
| Windows 10/11, x64 | `Sange-2.0.0-Windows-x64.exe` |
| Debian 13, amd64 | `Sange-2.0.0-debian13-amd64.deb` |
| Arch Linux, x86-64 | `scrip-2.0.0-1-x86_64.pkg.tar.zst` |
| Android 9+, API 28+ | `Sange-2.0.0-Android-universal.apk` |

macOS is not supported. Other Linux distributions may require a [source build](Building-from-Source); the Debian package is not a universal Linux package.

## Windows

1. Download the EXE and run it.
2. Follow the installer and open Sange.
3. [Sign in](SoundCloud-Authentication) through the browser.

The public 2.0.0 installer has no publisher certificate signature. If Windows denies access, follow [installer troubleshooting](Troubleshooting#windows-installer-is-blocked-or-disappears).

## Debian 13

In the download directory:

```sh
sudo apt install ./Sange-2.0.0-debian13-amd64.deb
```

APT resolves the dependencies declared by the package. Start **Sange** from the application menu or run `scrip`. Sign-in needs a running, unlocked Secret Service such as GNOME Keyring or a compatible KWallet configuration.

## Arch Linux

In the download directory:

```sh
sudo pacman -U ./scrip-2.0.0-1-x86_64.pkg.tar.zst
```

Start **Sange** from the application menu or run `scrip`. A running, unlocked Secret Service is needed for sign-in. The package remains named `scrip` for upgrade compatibility.

## Android

1. Download and open the APK on the device.
2. If prompted, allow that browser or file manager to install this APK.
3. Install, open Sange and [sign in](SoundCloud-Authentication).

The universal build targets `arm64-v8a`, `armeabi-v7a` and `x86_64`. To open SoundCloud web links in Sange on Android 12+, select supported domains under **Settings → Apps → Sange → Open by default → Supported web addresses**. Device labels vary. You can also share a SoundCloud link to Sange or paste it into search.

## Verify a download

Download `SHA256SUMS` from the **same release** and compare the matching file entry.

Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Sange-2.0.0-Windows-x64.exe'
```

Linux, for example:

```sh
sha256sum Sange-2.0.0-debian13-amd64.deb
```

If the hash differs, download the file again before installing.

## Upgrading

Install the new package over the existing installation. Do not uninstall or clear application data first. Sange retains SCrip's settings and storage identities; Android keeps `org.scrip.app` and requires the installed release's signing certificate.

If an old build cannot download an update after the repository rename, download the package manually from Releases. Plugins whose host version range excludes 2.0.0 need an updated manifest from their author. An expired or revoked SoundCloud session still requires sign-in.

See [2.0.0 release notes](https://github.com/sykia/sange/blob/main/release-notes/2.0.0.md).

---
[Next: Features →](Features) · [Troubleshooting](Troubleshooting)
