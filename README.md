# Aurum: run Windows games on a Mac with Apple Silicon, no Windows needed

[![Apple Silicon: M1 and newer](https://img.shields.io/badge/Apple%20Silicon-M1%20and%20newer-black?logo=apple&logoColor=white)](https://mavox-labs.com/aurum/)
[![macOS 14.6+](https://img.shields.io/badge/macOS-14.6%2B-blue?logo=apple&logoColor=white)](https://mavox-labs.com/aurum/)
[![Signed with Developer ID and notarized by Apple](https://img.shields.io/badge/Apple-signed%20and%20notarized-brightgreen?logo=apple&logoColor=white)](https://mavox-labs.com/aurum/)

[![CS2 on Mac](https://img.shields.io/badge/CS2-on%20Mac-c9a227)](https://mavox-labs.com/aurum/)
[![Counter-Strike 2 on MacBook](https://img.shields.io/badge/Counter--Strike%202-on%20MacBook-c9a227)](https://mavox-labs.com/aurum/)
[![Steam games on Mac](https://img.shields.io/badge/Steam%20games-on%20Mac-c9a227)](https://mavox-labs.com/aurum/)
[![Windows games on Mac without Windows](https://img.shields.io/badge/Windows%20games%20on%20Mac-no%20Windows%20needed-c9a227)](https://mavox-labs.com/aurum/)

Aurum runs the Windows version of a Steam game on a MacBook, iMac or Mac mini with Apple Silicon (M1 and newer). It needs no virtual machine, no Windows license and no manual setup. You sign in to Steam with your own account, and the game stays in your library.

Tested so far: Counter-Strike 2. Other Steam games may not start yet; they are added as they are tested.

[**Download**](https://mavox-labs.com/aurum/account) · [Website](https://mavox-labs.com/aurum/) · [Telegram](https://t.me/aurum_steam)

## How it works

1. **Sign in and download.** Sign in to your Mavox Labs account on the [website](https://mavox-labs.com/aurum/account) and download Aurum.
2. **Install Steam.** On the Steam tab of the app, click Install. You do this once.
3. **Play.** The Steam window opens. Sign in with your own account, download the game in Steam and click Play.

One Mavox Labs account and one subscription cover Aurum and [Ferrum](https://github.com/MavoxLabs/ferrum), the other Mavox Labs launcher. The free 72-hour demo works in either app.

## System requirements

|            |                                                        |
| ---------- | ------------------------------------------------------ |
| Mac        | Apple Silicon: M1, M2, M3, M4 and newer                |
| macOS      | 14.6 or newer                                          |
| Disk space | about 60 GB for Counter-Strike 2, more for other games |
| Account    | your own Steam account                                 |

Intel Macs are not supported.

## Is it safe?

- The app is signed with an Apple Developer ID certificate and notarized by Apple, so macOS opens it without a warning.
- You can check the signature on your Mac. Open Terminal and run:

```bash
spctl -a -vv /Applications/Aurum.app
```

- This repository holds the installer of the current release under [Releases](https://github.com/MavoxLabs/aurum/releases) and nothing else: the app is closed source.

## Questions and answers

**Which games work?** Counter-Strike 2 is the one game tested. Other Steam games may not start yet.

**Can I get a ban?** There is no reliable answer. Valve has not published a statement about running games on a Mac through a compatibility layer, and sources online disagree. We give no guarantee: if an account with valuable items matters to you, play on another account.

**Do I need to buy the game?** Counter-Strike 2 is free to play. Aurum does not sell games: you pay for the app that runs them.

**Does it work on an Intel Mac?** No. Aurum is built for Apple Silicon.

**Why is Aurum not in the App Store?** App Store rules do not allow an app to download and run other programs. Aurum is distributed from the developer's website, like Steam, Discord or Chrome.

## Support

Questions and bug reports: support@mavox-labs.com.

_Aurum is an independent product of Mavox Labs. It is not affiliated with, endorsed by or sponsored by Valve. Counter-Strike and Steam belong to Valve._
