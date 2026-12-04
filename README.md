# pingdrop downloads

The `pingdrop` command for macOS, Linux and Windows, the desktop app for
macOS (Apple silicon) and Windows, and the app for Android.

## macOS: the desktop app

Download [`pingdrop-desktop-darwin-arm64.dmg`](https://github.com/pingdrop/releases/releases/latest/download/pingdrop-desktop-darwin-arm64.dmg),
open it and drag Pingdrop to Applications. It is for Apple silicon. The app
is not notarized yet, so macOS refuses to open it the first time; clear its
download flag once, in Terminal:

```sh
xattr -dr com.apple.quarantine /Applications/Pingdrop.app
```

The first time you connect, macOS asks once for an administrator password,
to install the helper that captures the traffic.

## Windows: the desktop app

Download [`pingdrop-desktop-windows-amd64-setup.exe`](https://github.com/pingdrop/releases/releases/latest/download/pingdrop-desktop-windows-amd64-setup.exe)
and run it. The installer is not signed yet, so Windows SmartScreen warns
first: choose "More info", then "Run anyway". The first time you connect,
Windows asks once for permission to install the helper that captures the
traffic. Windows builds from before v0.4.0 no longer work with the servers.

## Android: the app

Download [`pingdrop-android-arm64.apk`](https://github.com/pingdrop/releases/releases/latest/download/pingdrop-android-arm64.apk)
on the phone and open it. Chrome warns about every app file ("File might be
harmful"): choose Download anyway. Android asks once to allow installs from
the browser it was downloaded with, and Play Protect may ask to scan an app
it has not seen before: let it scan, then choose Install. It is for Android
8 and later, on arm64 phones, which is every phone sold in years. Sign in
and press Connect: Android asks once to allow notifications and once to
allow the connection, and shows a key at the top of the screen while it is
up. To update, install the newer file over the app.

## Install or update the command

macOS and Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/pingdrop/releases/main/install.sh | sh
```

The script picks the build for your system, checks it against the release's
checksum and puts `pingdrop` in `/usr/local/bin`.

Windows, in PowerShell:

```powershell
irm https://raw.githubusercontent.com/pingdrop/releases/main/install.ps1 | iex
```

The script does the same, puts `pingdrop.exe` in
`%LOCALAPPDATA%\Programs\pingdrop` and adds that to your PATH.

| Setting | Effect |
|---|---|
| `PINGDROP_VERSION=v0.1.0` | Install that release instead of the latest |
| `PINGDROP_INSTALL_DIR=~/.local/bin` | Install there instead of `/usr/local/bin` (on Windows, `%LOCALAPPDATA%\Programs\pingdrop`) |

On Windows, set them before the command: `$env:PINGDROP_VERSION = "v0.4.0"`.

## Use

```sh
pingdrop login you@example.com    # asks for the password
sudo pingdrop up                  # connect
pingdrop status
pingdrop down

pingdrop                          # the terminal app
```

On macOS, `sudo pingdrop install` once sets up a helper; after that
`pingdrop up` needs no password. On Windows, run `pingdrop install` once in
a terminal opened as administrator, instead of `sudo pingdrop up`; after
that `pingdrop up` needs nothing.

## Download by hand

Every release is on the [releases page](https://github.com/pingdrop/releases/releases).
The newest build of each kind is always at:

| System | File |
|---|---|
| macOS, Apple silicon | [`pingdrop-darwin-arm64`](https://github.com/pingdrop/releases/releases/latest/download/pingdrop-darwin-arm64) |
| macOS, Intel | [`pingdrop-darwin-amd64`](https://github.com/pingdrop/releases/releases/latest/download/pingdrop-darwin-amd64) |
| Linux, x86-64 | [`pingdrop-linux-amd64`](https://github.com/pingdrop/releases/releases/latest/download/pingdrop-linux-amd64) |
| Linux, ARM64 | [`pingdrop-linux-arm64`](https://github.com/pingdrop/releases/releases/latest/download/pingdrop-linux-arm64) |
| Windows, x86-64 | [`pingdrop-windows-amd64.exe`](https://github.com/pingdrop/releases/releases/latest/download/pingdrop-windows-amd64.exe) |
| Windows, ARM64 | [`pingdrop-windows-arm64.exe`](https://github.com/pingdrop/releases/releases/latest/download/pingdrop-windows-arm64.exe) |
| macOS, the desktop app (Apple silicon) | [`pingdrop-desktop-darwin-arm64.dmg`](https://github.com/pingdrop/releases/releases/latest/download/pingdrop-desktop-darwin-arm64.dmg) |
| Windows, the desktop app | [`pingdrop-desktop-windows-amd64-setup.exe`](https://github.com/pingdrop/releases/releases/latest/download/pingdrop-desktop-windows-amd64-setup.exe) |
| Android, the app (arm64) | [`pingdrop-android-arm64.apk`](https://github.com/pingdrop/releases/releases/latest/download/pingdrop-android-arm64.apk) |
| Checksums (SHA-256) | [`checksums.txt`](https://github.com/pingdrop/releases/releases/latest/download/checksums.txt) |

A file downloaded in a browser on macOS is blocked from running until you
clear its download flag:

```sh
chmod +x pingdrop-darwin-arm64
xattr -d com.apple.quarantine pingdrop-darwin-arm64
```

The install script does not need this.
