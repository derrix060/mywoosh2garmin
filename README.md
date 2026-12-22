# MyWhoosh2Garmin

A single-executable GUI app that syncs your [MyWhoosh](https://www.mywhoosh.com/) indoor cycling activities to [Garmin Connect](https://connect.garmin.com/) — with full training effect, VO2max, and performance stats support.

No need to run this on the same PC as MyWhoosh — the app downloads activities directly from your MyWhoosh account.


## Why?

MyWhoosh exports FIT files, but they have issues that prevent Garmin from fully processing them:

- **Missing averages** — average power, heart rate, and cadence are not set in the session data
- **Bogus temperature** — every record contains a fake temperature reading
- **Unknown device** — Garmin ignores training effect and VO2max from unknown manufacturers

MyWhoosh2Garmin fixes all of this automatically:

| Problem | Fix |
|---|---|
| Missing avg power / HR / cadence | Calculated from ride records |
| Fake temperature data | Stripped from all records |
| MyWhoosh device identity | Spoofed to Garmin Fenix 6S Pro |

The result: your indoor rides show up on Garmin Connect just like a native Garmin recording, complete with **Training Effect**, **VO2max updates**, **Training Load**, and **Training Status**.

## Download

Grab the latest release for your platform from the [**Releases**](../../releases) page:

| Platform | File |
|---|---|
| Windows | `mywhoosh2garmin-windows-amd64.exe` |
| Linux | `mywhoosh2garmin-linux-amd64` |
| macOS (Apple Silicon and Intel) | `mywhoosh2garmin-macos.zip` |

No installation needed — just download and run.

### macOS

1. Download `mywhoosh2garmin-macos.zip` and double-click it to unzip `MyWhoosh2Garmin.app`.
2. Move `MyWhoosh2Garmin.app` to your **Applications** folder.
3. The app is not notarized by Apple, so the first launch is blocked with a warning. Either:
   - open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to the MyWhoosh2Garmin message, or
   - run `xattr -dr com.apple.quarantine /Applications/MyWhoosh2Garmin.app` in Terminal.
4. Launch it from Applications or Spotlight. Later launches need no extra steps.

## How to Use

### 1. Enter MyWhoosh credentials

Enter your **MyWhoosh email** and **password**. These are used to log in to the MyWhoosh API and fetch your activity list.

After the first login, the session token is cached locally (`~/.mywhoosh2garmin/`) so you won't need to enter your password again unless the token expires.

### 2. Enter Garmin credentials

Enter your **Garmin Connect email** and **password**. These are only sent directly to Garmin's SSO servers — never stored or sent anywhere else.

After the first login, a session token is cached locally (`~/.mywhoosh2garmin/`) and reused for up to a year. You won't need to enter your password again unless the token expires.

### Remember passwords (optional)

Tick **Remember passwords in the system keychain** to store both passwords in macOS Keychain, Windows Credential Manager, or the Linux Secret Service. They are filled in on every launch and used to log in again when a cached session expires. Untick it to delete them from the keychain.

### 3. Fetch Activities

Pick a range in **Days** (default 10; remembered between runs), then click **📋 Fetch Activities** and the app will:

1. Log in to your MyWhoosh account (or resume a cached session)
2. Fetch your activities from the selected number of days
3. Display them in a list showing date, title, distance, duration, power, and heart rate — with an upload button next to each one

### 4. Upload to Garmin

You can either:

- Click **⬆ Upload** next to individual activities to upload them one by one
- Click **⬆ Upload All to Garmin** to upload all unsynced activities at once

For each activity, the app will:

1. Download the FIT file from MyWhoosh
2. Fix averages, strip temperature, spoof device identity
3. Upload to Garmin Connect
4. Mark the activity as synced so it won't be uploaded again

## Building from Source

### Prerequisites

- Go 1.24+
- GCC (for Fyne/CGO)
- Linux: `libgl-dev`, `xorg-dev`, `libxxf86vm-dev`, `libwayland-dev`, `libxkbcommon-dev`, `libegl-dev`
- macOS: Xcode Command Line Tools (`xcode-select --install`)
- Windows cross-compile from Linux: `mingw-w64`, `libgl-dev`, `xorg-dev`, `libxxf86vm-dev`

### Build

```bash
# Local binary for the current platform → bin/mywhoosh2garmin
make bin

# Rebuild bin/mywhoosh2garmin and start it
make run

# macOS universal app bundle → dist/MyWhoosh2Garmin.app and dist/mywhoosh2garmin-macos.zip
make app

# Both platforms (requires mingw-w64)
./build.sh
# Output in dist/
```

### Run tests

```bash
go test ./...
```

## How It Works

```
  ┌─────────────────────┐
  │  MyWhoosh Web API   │
  │  Login + List       │
  │  Download FIT file  │
  └─────────┬───────────┘
            │
            ▼
  ┌─────────────────────┐
  │  Decode FIT (V2)    │
  │  Fix session avgs   │
  │  Strip temperature  │
  │  Spoof → Fenix 6S   │
  │  Encode FIT (V2)    │
  └─────────┬───────────┘
            │
            ▼
  ┌─────────────────────┐
  │  Garmin SSO Login   │
  │  OAuth1 → OAuth2    │
  │  Upload FIT file    │
  └─────────────────────┘
            │
            ▼
     Garmin Connect
  (Training Effect ✓)
  (VO2max ✓)
  (Training Load ✓)
```

## Credits

- [garth](https://github.com/matin/garth) by matin — Garmin SSO authentication reference
- [muktihari/fit](https://github.com/muktihari/fit) — FIT SDK for Go
- [Fyne](https://fyne.io/) — cross-platform GUI toolkit

## License

GPLv3 — see [LICENSE](LICENSE).
