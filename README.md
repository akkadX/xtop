<div align="center">

<a href="https://xtopremote.com/en/"><img src="https://raw.githubusercontent.com/akkadX/xtop/main/assets/banner.png" alt="Xtop by akkadX: remote help, always with your consent" width="100%"></a>

<h3>Remote support that starts only when you say yes.</h3>

<p>Help family, colleagues and customers on their computers: see the screen, take control, talk, send files.<br>Nothing happens until the person on the other side approves, and they can end it at any moment.</p>

<p><b>Xtop Remote</b> (Arabic: <b>إكس توب</b>, also written اكس توب / اكستوب) · official website: <a href="https://xtopremote.com/en/">xtopremote.com</a></p>

<p>
<a href="https://github.com/akkadX/xtop/releases/latest"><img src="https://img.shields.io/github/v/release/akkadX/xtop?label=release&color=22D16B&style=flat-square" alt="Latest release"></a>
<a href="https://github.com/akkadX/xtop/releases"><img src="https://img.shields.io/github/downloads/akkadX/xtop/total?label=downloads&color=F3AC2F&style=flat-square" alt="Downloads from GitHub"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-12161F?style=flat-square" alt="Platform: Windows 10 and 11">
<a href="https://github.com/akkadX/xtop/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-free%20for%20personal%20use-0C0F17?style=flat-square" alt="License: free for personal use (binaries)"></a>
<a href="https://xtopremote.com/en/"><img src="https://img.shields.io/badge/website-xtopremote.com-22D16B?style=flat-square" alt="Website"></a>
</p>

<p>
<a href="https://github.com/akkadX/xtop/releases/latest"><b>Download for Windows</b></a> ·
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
<summary><b>Android preview (in development)</b></summary>
<br>
<img src="https://raw.githubusercontent.com/akkadX/xtop/main/assets/screenshots/android-preview-ar.png" alt="Android app home screen preview, Arabic" width="280">
<br><sub>An early design of the Android app, in Arabic. Android is not released yet; see the <a href="#roadmap">roadmap</a>.</sub>
</details>

## Why Xtop

| | |
|---|---|
| **Consent first** | Every connection arrives as a request that shows the requester's name and where they connect from. Nothing starts until you approve, and you pick the permissions: view only, control, files. Requests you do not answer are declined after 90 seconds. There is no unattended access. |
| **Encrypted between the two devices** | Picture, sound, typing, files and clipboard travel inside WebRTC: picture and sound over SRTP, data over DTLS. When a direct path is not possible, a TURN relay forwards the encrypted packets without being able to read them. |
| **Signed updates** | Every update manifest is signed with an Ed25519 key held only by the publisher; the app verifies the signature and the file fingerprint before installing, and refuses older versions. |
| **No account** | No sign-up, no subscription, no ads. Your device gets a permanent number; you can also share a one-time invite code instead. |
| **Arabic, Kurdish and English** | Built Arabic-first with full right-to-left layout, plus English and Central Kurdish (Sorani). |
| **Helper console in the browser** | The helper can connect from [app.xtopremote.com](https://app.xtopremote.com/) in Chrome, on a computer or a phone, with nothing to install. |
| **Session tools** | Voice call, chat, clipboard, file transfer that resumes after a dropped connection, drawing on the screen, all monitors side by side, and a files-only session with no screen sharing. |
| **You stay in charge** | Pause requests, choose who may ask (everyone, your address book, or nobody), block numbers, and end any session at once with <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>End</kbd>. |
| **Nearby devices** *(next version)* | Two computers on the same local network will be able to connect without internet, with a signed and encrypted handshake and the same consent window. Not in 1.1.0. |

## Download

| Platform | Status | Download |
|---|---|---|
| **Windows 10 and 11** (x64) | Available, version 1.1.0 | [GitHub Releases](https://github.com/akkadX/xtop/releases/latest) · [download.xtopremote.com](https://download.xtopremote.com/) |
| **Helper console** (browser) | Available | [app.xtopremote.com](https://app.xtopremote.com/) (helper side only) |
| macOS | In development | Coming soon |
| Linux | In development | Coming soon |
| Android | In development | Coming soon |
| iOS | Planned | Coming soon |

- One `.exe` that runs straight away; installing to Program Files is an option inside the app.
- Each release lists the SHA-256 of the installer in `SHA256SUMS.txt`. To check your copy in PowerShell:
  ```powershell
  Get-FileHash .\XtopRemote-Setup-1.1.0.exe -Algorithm SHA256
  ```
- The installer is not yet signed with a Windows code-signing certificate, so SmartScreen may warn the first time. Download Xtop only from this repository's Releases or from [xtopremote.com](https://xtopremote.com/en/download), never from a file someone sends you in a chat.

> [!TIP]
> **Version 1.1.1 is on the way** and will be published here as soon as it is released. Installed copies update themselves automatically.

## Quick start

1. **Download and open Xtop** on the computer that needs help. It shows a permanent 10-digit device number.
2. **The helper connects** with that number (or a one-time invite code) from the Xtop app or from [app.xtopremote.com](https://app.xtopremote.com/).
3. **Approve the request** after checking the name, and choose what the helper may do. End the session any time.

> [!IMPORTANT]
> Only accept requests from people you know and asked for help. Real banks, police and support teams do not call you to ask for access to your computer. Read [Safe remote help: avoid scams](https://xtopremote.com/en/blog/safe-remote-help-avoid-scams/).

## Security and privacy

- Nothing starts without the owner's approval, and every permission can be withdrawn during the session.
- Session content is never stored on our servers: not your screen, sound, clipboard, files, file names or chat.
- The service keeps only aggregate counts (how many sessions, how long, which features) with no names, device numbers or IP addresses.
- Session history, address book and thumbnails stay on your own computer.
- What is not built yet, said openly: a check code shown on both screens to confirm the encryption keys, and a Windows code-signing certificate for the installer.

Read more: [Security and privacy](https://xtopremote.com/en/features/security/) · [Privacy policy](https://xtopremote.com/en/privacy) · [How encryption protects a session](https://xtopremote.com/en/blog/webrtc-encryption-explained/) · [Report a vulnerability](https://github.com/akkadX/xtop/blob/main/SECURITY.md)

## FAQ

<details>
<summary><b>Can someone connect to my computer without my knowledge?</b></summary>

No. Every connection reaches you as a request showing who is asking and from where, and nothing happens until you approve. Unanswered requests are declined after 90 seconds. Xtop has no unattended access.
</details>

<details>
<summary><b>Is Xtop free?</b></summary>

Yes, free for personal use, with no account, no subscription and no ads. There are no paid plans today.
</details>

<details>
<summary><b>Does the helper need to install anything?</b></summary>

No. The helper can use the browser console at [app.xtopremote.com](https://app.xtopremote.com/) from a computer or a phone, or the Xtop app for Windows. The computer being helped needs the Windows app.
</details>

<details>
<summary><b>Why does Windows show a warning the first time?</b></summary>

The installer is not yet signed with a Windows code-signing certificate, so SmartScreen may warn. Updates themselves are signed and verified by the app. Compare the file's SHA-256 with `SHA256SUMS.txt` in the release.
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
- [ ] Version 1.1.1 for Windows (coming)
- [ ] Nearby devices: connect on the same network without internet (next version)
- [ ] A check code on both screens to confirm the encryption keys
- [ ] Code-signing certificate for the Windows installer
- [ ] macOS (a real Windows-to-Mac session has run; work continues)
- [ ] Linux (control on X11 in testing; view only on Wayland at first)
- [ ] Android
- [ ] iOS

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
