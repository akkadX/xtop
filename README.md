<div align="center">

<a href="https://xtopremote.com/en/"><img src="https://raw.githubusercontent.com/akkadX/xtop/main/assets/banner.png" alt="Xtop by akkadX: remote help, always with your consent" width="100%"></a>

<h3>Remote support that starts only when you say yes.</h3>

<p>Help family, colleagues and customers on their computers: see the screen, take control, talk, send files.<br>Nothing happens until the person on the other side approves, and they can end it at any moment.</p>

<p><b>Xtop Remote</b> (Arabic: <b>إكس توب</b>, also written اكس توب / اكستوب) · official website: <a href="https://xtopremote.com/en/">xtopremote.com</a></p>

<p>
<a href="https://github.com/akkadX/xtop/releases/latest"><img src="https://img.shields.io/github/v/release/akkadX/xtop?label=release&color=22D16B&style=flat-square" alt="Latest release"></a>
<a href="https://github.com/akkadX/xtop/releases"><img src="https://img.shields.io/github/downloads/akkadX/xtop/total?label=downloads&color=F3AC2F&style=flat-square" alt="Downloads from GitHub"></a>
<img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android%20%7C%20iOS-12161F?style=flat-square" alt="Platforms: Windows, macOS, Linux, Android and iOS">
<a href="https://apps.apple.com/app/id6844464162"><img src="https://img.shields.io/badge/App%20Store-iPhone%20%26%20iPad-0C0F17?style=flat-square&logo=apple&logoColor=white" alt="Download on the App Store"></a>
<a href="https://play.google.com/store/apps/details?id=com.akkadx.remote"><img src="https://img.shields.io/badge/Google%20Play-Android-0C0F17?style=flat-square&logo=googleplay&logoColor=white" alt="Get it on Google Play"></a>
<a href="https://github.com/akkadX/xtop/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-free%20for%20personal%20use-0C0F17?style=flat-square" alt="License: free for personal use (binaries)"></a>
<a href="https://xtopremote.com/en/"><img src="https://img.shields.io/badge/website-xtopremote.com-22D16B?style=flat-square" alt="Website"></a>
</p>

<p>
<a href="https://xtopremote.com/en/download"><b>Download</b></a> ·
<a href="https://github.com/akkadX/xtop/releases/latest"><b>Latest release</b></a> ·
<a href="https://app.xtopremote.com/"><b>Open the helper console</b></a> ·
<a href="https://xtopremote.com/en/"><b>Website</b></a> ·
<a href="https://github.com/akkadX/xtop/blob/main/README.ar.md"><b>العربية</b></a>
</p>

</div>

> [!NOTE]
> This repository is the public home of Xtop: releases, documentation, bug reports and discussions.
> **The source code of Xtop is not open source** and is not published here. See [LICENSE](https://github.com/akkadX/xtop/blob/main/LICENSE).

---

## Contents

- [Screenshots](#screenshots)
- [Why Xtop](#why-xtop)
- [Download](#download)
- [Quick start](#quick-start)
- [Security and privacy](#security-and-privacy)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [Community and support](#community-and-support)
- [العربية](#العربية)

## Screenshots

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/akkadX/xtop/main/assets/screenshots/home-dark-en.png" alt="Xtop home screen, dark theme, English"><br><sub><b>Home</b>: your device number, connect to another device, recent devices and sessions.</sub></td>
<td width="50%"><img src="https://raw.githubusercontent.com/akkadX/xtop/main/assets/screenshots/home-light-en.png" alt="Xtop home screen, light theme, English"><br><sub><b>Light theme</b>: the same app in a light or dark look.</sub></td>
</tr>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/akkadX/xtop/main/assets/screenshots/consent-ar.png" alt="Consent window in Arabic: who is asking, from where, and which permissions"><br><sub><b>Consent first</b>: who is asking, from where, and exactly what they may do. Declined automatically if you do not answer.</sub></td>
<td width="50%"><img src="https://raw.githubusercontent.com/akkadX/xtop/main/assets/screenshots/session-toolbar-ar.png" alt="Live session with toolbar and drawing bar, Arabic interface"><br><sub><b>In a session</b>: auto-hiding toolbar, drawing bar, voice, chat, files and screens.</sub></td>
</tr>
</table>

<details>
<summary><b>Android</b></summary>
<br>
<img src="https://raw.githubusercontent.com/akkadX/xtop/main/assets/screenshots/android-preview-ar.png" alt="Android app home screen, Arabic" width="280">
<br><sub>An early design of the Android app's home screen, in Arabic. The Android app is now available on Google Play; see <a href="#download">Download</a>.</sub>
</details>

## Why Xtop

| | |
|---|---|
| **Consent first** | Every connection arrives as a request that shows the requester's name and where they connect from. Nothing starts until you approve, and you pick the permissions: view only, control, files. Requests you do not answer are declined after 90 seconds. |
| **Password access, only if you turn it on** | Off by default. The owner can set an access password so a trusted helper connects without waiting for approval, with "remember this device" and a lock after wrong attempts. Optionally it also works at the Windows sign-in screen, and a computer that is off can be woken through another Xtop device on the same network. |
| **Encrypted between the two devices** | Picture, sound, typing, files and clipboard travel inside WebRTC: picture and sound over SRTP, data over DTLS. When a direct path is not possible, a TURN relay forwards the encrypted packets without being able to read them. |
| **Signed updates** | Every update manifest is signed with an Ed25519 key held only by the publisher; the app verifies the signature and the file fingerprint before installing, and refuses older versions. Since 1.1.10, the Windows installer and the app are also Authenticode-signed by the publisher "akkadX LLC". |
| **No account needed** | No sign-up, no subscription, no ads. Your device gets a permanent number; you can also share a one-time invite code instead. An optional account only syncs your settings and address book, end-to-end encrypted. |
| **Arabic, Kurdish and English** | Built Arabic-first with full right-to-left layout, plus English and Central Kurdish (Sorani). |
| **Helper console in the browser** | The helper can connect from [app.xtopremote.com](https://app.xtopremote.com/) in Chrome, on a computer or a phone, with nothing to install. |
| **Session tools** | Voice call, chat, clipboard, file transfer that resumes after a dropped connection, copy files on one device and paste them on the other, drag and drop files onto the session, drawing on the screen, all monitors side by side, and a files-only session with no screen sharing. |
| **Your phone as the helper** | Help from an Android phone or the phone browser: gestures, trackpad mode, pinch to zoom, special keys and drawing tools. |
| **You stay in charge** | Pause requests, choose who may ask (everyone, your address book, or nobody), block numbers, and end any session at once with <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>End</kbd>. The other side cannot click Xtop's own windows on your device. |
| **Nearby devices** | Devices on the same local network appear on the home screen and can connect without internet, with a signed and encrypted handshake and the same consent window. |

## Download

| Platform | Status | Download |
|---|---|---|
| **Windows 10 and 11** (x64) | Available, version 1.1.10 | [GitHub Releases](https://github.com/akkadX/xtop/releases/latest) · [xtopremote.com](https://xtopremote.com/en/download) |
| **macOS 12 or later** (Apple silicon and Intel) | Available, version 1.1.10 | DMG from [xtopremote.com](https://xtopremote.com/en/download) · [GitHub Releases](https://github.com/akkadX/xtop/releases/tag/v1.1.10) |
| **Linux** (Ubuntu and Debian, 64-bit) | Available, version 1.1.10 | `.deb` from [xtopremote.com](https://xtopremote.com/en/download) · [GitHub Releases](https://github.com/akkadX/xtop/releases/latest) |
| **Android 8 or later** | Available, version 1.1.10 | [Google Play](https://play.google.com/store/apps/details?id=com.akkadx.remote) · APK from [xtopremote.com](https://xtopremote.com/en/download) · [GitHub Releases](https://github.com/akkadX/xtop/releases/latest) |
| **Helper console** (browser) | Available | [app.xtopremote.com](https://app.xtopremote.com/) (helper side only) |
| **iPhone and iPad** (iOS 15 or later) | Available | [App Store](https://apps.apple.com/app/id6844464162) |

- **Windows:** one `.exe` that runs straight away; installing to Program Files is an option inside the app.
- **macOS:** computer sound is not available on Mac at first.
- **Linux:** sharing with control works in an X11 session; on Wayland it is view only at first.
- **Android:** install from Google Play, or take the APK; the first time, Android asks you to allow installs from this source.
- **iPhone and iPad:** the app controls a computer that runs Xtop; it cannot be controlled itself. It can share the iPhone screen view-only through the system screen broadcast.
- Each Windows release lists the SHA-256 of the installer in `SHA256SUMS.txt`. To check your copy in PowerShell:
  ```powershell
  Get-FileHash .\XtopRemote-Setup-1.1.10.exe -Algorithm SHA256
  ```
- Since 1.1.10, the Windows installer and the app are signed by the publisher "akkadX LLC" through Microsoft Artifact Signing, with a certificate Microsoft issues after verifying our identity, so Windows shows our name. Version 1.1.9 and earlier were not Authenticode-signed, so SmartScreen may warn for them. Download Xtop only from this repository's Releases or from [xtopremote.com](https://xtopremote.com/en/download), never from a file someone sends you in a chat.

> [!TIP]
> Installed copies update themselves automatically, and the app verifies every update's signature before installing it. See what changed in [CHANGELOG.md](https://github.com/akkadX/xtop/blob/main/CHANGELOG.md).

## Quick start

1. **Download and open Xtop** on the device that needs help. It shows a permanent 10-digit device number.
2. **The helper connects** with that number (or a one-time invite code) from the Xtop app or from [app.xtopremote.com](https://app.xtopremote.com/).
3. **Approve the request** after checking the name, and choose what the helper may do. End the session any time.

> [!IMPORTANT]
> Only accept requests from people you know and asked for help. Real banks, police and support teams do not call you to ask for access to your computer. Read [Safe remote help: avoid scams](https://xtopremote.com/en/blog/safe-remote-help-avoid-scams/).

## Security and privacy

- By default nothing starts without the owner's approval, and every permission can be withdrawn during the session. Password access is off unless the owner turns it on.
- Session content is never stored on our servers: not your screen, sound, clipboard, files, file names or chat.
- The service keeps only aggregate counts (how many sessions, how long, which features) with no names, device numbers or IP addresses.
- Session history, address book and thumbnails stay on your own computer.
- Updates are signed (Ed25519) and verified by the app. Since 1.1.10, the Windows installer and the app are also Authenticode-signed by "akkadX LLC"; 1.1.9 and earlier were not.
- What is not built yet, said openly: a check code shown on both screens to confirm the encryption keys.

Read more: [Security and privacy](https://xtopremote.com/en/features/security/) · [Privacy policy](https://xtopremote.com/en/privacy) · [How encryption protects a session](https://xtopremote.com/en/blog/webrtc-encryption-explained/) · [Report a vulnerability](https://github.com/akkadX/xtop/blob/main/SECURITY.md)

## FAQ

<details>
<summary><b>Can someone connect to my computer without my knowledge?</b></summary>

No. Every connection reaches you as a request showing who is asking and from where, and nothing happens until you approve. Unanswered requests are declined after 90 seconds. The only exception is password access, which is off by default: it works only if you turn it on yourself and give the password to someone you trust.
</details>

<details>
<summary><b>Is Xtop free?</b></summary>

Yes, free for personal use, with no account, no subscription and no ads. There are no paid plans today.
</details>

<details>
<summary><b>Does the helper need to install anything?</b></summary>

No. The helper can use the browser console at [app.xtopremote.com](https://app.xtopremote.com/) from a computer or a phone, or the Xtop app. The device being helped needs the Xtop app.
</details>

<details>
<summary><b>Why does Windows show a warning the first time?</b></summary>

Since 1.1.10, the installer and the app are signed by the publisher "akkadX LLC" with a certificate issued by Microsoft, so Windows shows our name; 1.1.9 and earlier were not Authenticode-signed, so SmartScreen may warn for them. For a brand-new version SmartScreen may still show a notice in the first days until Windows recognises the file. Updates themselves are signed and verified by the app. You can also compare the file's SHA-256 with `SHA256SUMS.txt` in the release.
</details>

<details>
<summary><b>Is the source code available?</b></summary>

No. Xtop is free to use but closed source. This repository hosts releases, documentation and the public issue tracker. See [LICENSE](https://github.com/akkadX/xtop/blob/main/LICENSE).
</details>

More answers: [xtopremote.com/en/faq](https://xtopremote.com/en/faq/)

## Roadmap

No dates we cannot keep. What we are working on:

- [x] Windows 10 and 11 app
- [x] Helper console in the browser (computer and phone)
- [x] Arabic, English and Central Kurdish (Sorani)
- [x] Versions 1.1.1 to 1.1.10 (see [CHANGELOG.md](https://github.com/akkadX/xtop/blob/main/CHANGELOG.md))
- [x] Nearby devices: connect on the same network without internet
- [x] Password access, optional and off by default
- [x] macOS 12 or later (Apple silicon and Intel)
- [x] Linux (control on X11; view only on Wayland at first)
- [x] Android 8 or later (Google Play and APK)
- [x] iPhone and iPad (App Store)
- [x] Windows installer and app signed by "akkadX LLC" (since 1.1.10)
- [ ] A check code on both screens to confirm the encryption keys

Follow the [platforms page](https://xtopremote.com/en/platforms/) for updates, or watch this repository's releases.

## Community and support

- **Questions and ideas:** [GitHub Discussions](https://github.com/akkadX/xtop/discussions)
- **Bug reports and feature requests:** [Issues](https://github.com/akkadX/xtop/issues/new/choose)
- **Translations:** see [CONTRIBUTING.md](https://github.com/akkadX/xtop/blob/main/CONTRIBUTING.md)
- **Security issues:** please report privately, see [SECURITY.md](https://github.com/akkadX/xtop/blob/main/SECURITY.md)
- **Email:** [hi@xtopremote.com](mailto:hi@xtopremote.com)

> [!CAUTION]
> Never post your device number, invite codes, or screenshots that show private data in a public issue or discussion.

If Xtop helps you, a star on this repository helps others find it.

## العربية

**Xtop**: دعم عن بُعد يبدأ فقط عندما توافق. مجاني للاستخدام الشخصي، بلا حساب ولا اشتراك ولا إعلانات.
اقرأ الصفحة كاملة بالعربية: **[README.ar.md](https://github.com/akkadX/xtop/blob/main/README.ar.md)** · الموقع: [xtopremote.com](https://xtopremote.com/)

---

<div align="center">
<sub>Made in Iraq by <a href="https://xtopremote.com/en/about/">akkadX</a> · <a href="https://xtopremote.com/en/">xtopremote.com</a> · <a href="mailto:hi@xtopremote.com">hi@xtopremote.com</a></sub>
</div>
