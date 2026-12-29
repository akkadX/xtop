<div align="center">

<a href="https://xtopremote.com/en/"><img src="https://raw.githubusercontent.com/akkadX/xtop/main/assets/banner.png" alt="Xtop by akkadX: remote help, always with your consent" width="100%"></a>

<h3>Remote support, RDP and SSH, in one app. Help sessions start only when you say yes.</h3>

<p>Help family, colleagues and customers on their computers: see the screen, take control, talk, send files.<br>Open the desktop of your Windows computers and servers, or a terminal to your Linux servers, from a computer or a phone.</p>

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
<a href="#download"><b>Download</b></a> ·
<a href="https://github.com/akkadX/xtop/releases/latest"><b>Latest release</b></a> ·
<a href="https://app.xtopremote.com/"><b>Open the helper console</b></a> ·
<a href="https://xtopremote.com/en/"><b>Website</b></a> ·
<a href="https://github.com/akkadX/xtop/blob/main/README.ar.md"><b>العربية</b></a>
</p>

</div>

> [!NOTE]
> This repository is the public home of Xtop: releases, documentation, bug reports and discussions.
> **The source code of Xtop is not open source** and is not published here. See [LICENSE](https://github.com/akkadX/xtop/blob/main/LICENSE).

> [!TIP]
> **New in 1.2.2**
> - **On Windows, passwords stay hidden from the helper**: a password you type is black in the picture, even after you press the eye.
> - **Xtop opens during a session**, and a special icon for New Year, Ramadan and Eid.
> - **«Hide my screen for now»** on the session panel.
> - **Your own computers appear by themselves** in the device list of your account.
>
> **New in 1.2.1**
> - **Windows updates install the first time**, and the app says so when one cannot.
> - **Voice calls are paused on Windows** while we finish testing them.
>
> **New in 1.2.0**
> - **A whole new design** for the computer, the phone and the web page.
> - **A file manager** between two computers, and whole folders at once.
> - **One «Servers» page** for SSH and RDP, a check code on both screens, and teams for companies.
>
> Full list in [CHANGELOG.md](https://github.com/akkadX/xtop/blob/main/CHANGELOG.md) · [What's new in 1.2.0](https://xtopremote.com/en/blog/xtop-1-2-0-whats-new/)

---

## Contents

- [Screenshots](#screenshots)
- [Everything in one app](#everything-in-one-app)
- [RDP](#rdp)
- [SSH terminal](#ssh-terminal)
- [Before sign-in and at the lock screen](#before-sign-in-and-at-the-lock-screen)
- [Help sessions with consent](#help-sessions-with-consent)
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
<td width="50%"><img src="https://raw.githubusercontent.com/akkadX/xtop/main/assets/screenshots/consent-ar.png" alt="Consent window in Arabic: who is asking, from where, and which permissions"><br><sub><b>Consent first</b>: who is asking, from where, and exactly what they may do. Declined automatically if you do not answer.</sub></td>
</tr>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/akkadX/xtop/main/assets/screenshots/ssh-add-server-ar.png" alt="Adding an SSH server in Xtop, Arabic interface: name, address, port, user name, password or key"><br><sub><b>Servers</b>: add an SSH server with a password or a key. Everything is stored encrypted on this device only.</sub></td>
<td width="50%"><img src="https://raw.githubusercontent.com/akkadX/xtop/main/assets/screenshots/session-toolbar-ar.png" alt="Live session with toolbar and drawing bar, Arabic interface"><br><sub><b>In a session</b>: auto-hiding toolbar, drawing bar, voice, chat, files and screens.</sub></td>
</tr>
</table>

<table>
<tr>
<td width="33%" align="center"><img src="https://raw.githubusercontent.com/akkadX/xtop/main/assets/screenshots/phone-home-en.png" alt="Xtop on a phone, English: the new home screen" width="240"><br><sub><b>On the phone</b>: devices, servers, history and settings in one bar at the bottom.</sub></td>
<td width="33%" align="center"><img src="https://raw.githubusercontent.com/akkadX/xtop/main/assets/screenshots/phone-home-ar.png" alt="Xtop on a phone, Arabic: the same screen in a right-to-left layout" width="240"><br><sub><b>Arabic first</b>: full right-to-left layout, plus English and Kurdish (Sorani).</sub></td>
<td width="33%" align="center"><img src="https://raw.githubusercontent.com/akkadX/xtop/main/assets/screenshots/home-light-en.png" alt="Xtop home screen, light theme, English"><br><sub><b>Light theme</b>: the same app in a light or dark look.</sub></td>
</tr>
</table>

## Everything in one app

| Feature | What it does | |
|---|---|---|
| **RDP** | Windows computers on your network and hosted Windows servers on the internet, from computer or phone, with a certificate check and Ctrl+Alt+Del. | [More](#rdp) |
| **SSH terminal** | A full terminal to your servers, with a password or a key, in an encrypted vault on your device. | [More](#ssh-terminal) |
| **Before sign-in** | Reach your computer after a restart or at the lock screen, and type the Windows password or PIN remotely. On by default. | [More](#before-sign-in-and-at-the-lock-screen) |
| **Several computers at once** | On Windows, Mac and Linux: two or four sessions side by side, a session in a window of its own, and files copied or dragged from one remote computer straight to another. Since 1.1.20. | |
| **File manager** | In a session from computer to computer, both computers side by side, and whole folders at once, once the owner allows it. Since 1.2.0. | |
| **Teams for companies** | A shared, encrypted device list for your team, where you choose who sees what. A paid service. Since 1.2.0. | |
| **Help sessions with consent** | Screen, control, voice, chat, files and drawing, and nothing starts until the other person says yes. | [More](#help-sessions-with-consent) |
| **A number that stays** | A permanent 10-digit device number that no longer changes with updates, plus one-time invite codes. | |
| **Your language** | Opens in your device's language: Arabic, English or Central Kurdish (Sorani). | |
| **Every platform** | Windows, macOS, Linux, Android, iPhone and iPad, plus a helper console in the browser. | [Download](#download) |

## RDP

Open the desktop of another Windows computer and work on it as if you were in front of it: the office PC, a computer in the shop, a server in the back room, or a hosted server on the internet. It sits next to your SSH servers on one «Servers» page, apart from help sessions.

- **On your network and on the internet.** Local computers since 1.1.12; hosted Windows servers since 1.1.13.
- **Add a server once:** address, port (3389 by default), user name and domain if you use one. The password is stored encrypted, or asked on every connection.
- **From a computer or a phone.** Mouse and keyboard on a computer; touch on a phone, with a key bar that has Ctrl, Alt, Win and a Ctrl+Alt+Del button.
- **Certificate check that warns loudly.** On first connection Xtop shows the server certificate's SHA-256 fingerprint and keeps it. If the certificate ever changes, you get a clear red warning whose main button is «Disconnect»; accepting the new one needs your explicit confirmation.
- **Nothing from your device is passed through:** no drives, no printers, no clipboard, no sound.

The remote computer needs RDP turned on (Windows Pro or Windows Server). Details: [RDP and SSH](https://xtopremote.com/en/features/remote-desktop-ssh/).

## SSH terminal

- Saved servers, one tap to connect. Sign in with a password, or a private key with an optional passphrase.
- A real terminal: copy and paste, resize, font zoom, reconnect. On a computer, open terminals stay open while you move between sections.
- On a phone it opens full screen with a key bar: Ctrl, Esc, Tab, arrows, Home, End and terminal symbols.
- Each server's key is pinned by its fingerprint on first use, with the same red warning if it changes.
- Servers, passwords, keys and fingerprints live in one vault, encrypted with AES-256-GCM on your device. **Never sent to Xtop servers, never synced, never logged.**

## Before sign-in and at the lock screen

Since 1.1.13, on installs for all users, Xtop starts with Windows **from the moment the computer turns on**, before anyone signs in, and works at the lock screen. It is on by default from install.

- See the sign-in screen, type the Windows password or PIN remotely, send Ctrl+Alt+Del, and carry on with the same session at the desktop.
- **Only someone with the owner's access password, or a device the owner chose to remember, gets in at that point.** A plain request is declined at once, because nobody is at the computer to approve it. The block list, address book and lockout after wrong attempts all apply.
- A «remote support session in progress on this device» badge stays on the sign-in and lock screen for the whole session; after sign-in a small window shows the helper's name and an «End» button.
- Xtop never changes the Windows password, never signs in by itself and never turns off the lock screen. The option can be turned off in Settings, General, Installation.

## Help sessions with consent

| | |
|---|---|
| **Consent first** | Every connection arrives as a request that shows the requester's real name and where they connect from. Nothing starts until you approve, and you pick the permissions: view only, control, files. The request opens in the middle of the screen, and the countdown sits inside «Decline»: unanswered requests are declined. |
| **Password access, only if you turn it on** | The owner can set an access password so a trusted helper connects without waiting for approval, with "remember this device" and a lock after wrong attempts. A computer that is off can be woken through another Xtop device on the same network. |
| **Encrypted between the two devices** | Picture, sound, typing, files and clipboard travel inside WebRTC: picture and sound over SRTP, data over DTLS. When a direct path is not possible, a TURN relay forwards the encrypted packets without being able to read them. |
| **Session tools** | Voice call (paused for now on Windows), chat, clipboard, file transfer that resumes after a dropped connection, copy files on one device and paste them on the other, drag and drop, drawing on the screen, all monitors side by side, and a files-only session with no screen sharing. |
| **Windows administrator prompts** | With Xtop installed for all users, the helper can see and click UAC prompts and the secure desktop, from the desktop app, a phone or the web console. |
| **Your phone as the helper** | Help from an Android phone, an iPhone or the phone browser: gestures, trackpad mode, pinch to zoom, a keyboard button with a shortcuts bar, and drawing tools. |
| **Helper console in the browser** | The helper can connect from [app.xtopremote.com](https://app.xtopremote.com/) in Chrome, on a computer or a phone, with nothing to install. |
| **You stay in charge** | Turn «Accept requests» off and no request by number gets through, not even on the same network or with the password. Choose who may ask (everyone, your address book, or nobody), block numbers, and end any session at once with <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>End</kbd>. |
| **Nearby devices** | Devices on the same local network appear on the home screen and can connect without internet, with a signed and encrypted handshake and the same consent window. |
| **No account needed** | No sign-up, no subscription, no ads. An optional account only syncs your settings and address book, end-to-end encrypted. |

## Download

| Platform | Version | Download |
|---|---|---|
| **Windows 10 and 11** (x64) | 1.2.2 | [**Download for Windows**](https://download.xtopremote.com/download/latest/windows) · [GitHub Releases](https://github.com/akkadX/xtop/releases/latest) |
| **macOS 12 or later** (Apple silicon and Intel) | 1.2.2 | [**Download for Mac**](https://download.xtopremote.com/download/latest/mac) (DMG) · [GitHub Releases](https://github.com/akkadX/xtop/releases/latest) |
| **Linux** (Ubuntu and Debian, 64-bit) | 1.2.2 | [**Download for Linux**](https://download.xtopremote.com/download/latest/linux) (`.deb`) · [GitHub Releases](https://github.com/akkadX/xtop/releases/latest) |
| **Android 8 or later** | 1.2.2 | [**Google Play**](https://play.google.com/store/apps/details?id=com.akkadx.remote) · [APK](https://download.xtopremote.com/download/latest/android) |
| **iPhone and iPad** (iOS 15 or later) | Available | [**App Store**](https://apps.apple.com/app/id6844464162) |
| **Helper console** (browser) | Available | [app.xtopremote.com](https://app.xtopremote.com/) (helper side only) |

- **Windows:** one `.exe` that runs straight away; installing for all users (with the service for administrator prompts and start before sign-in) is offered from inside the app.
- **macOS:** computer sound is not available on Mac at first.
- **Linux:** install with `sudo apt install ./xtop-remote_<version>_amd64.deb`. Sharing with control works in an X11 session; on Wayland it is view only at first.
- **Android:** install from Google Play, or take the APK; the first time, Android asks you to allow installs from this source.
- **iPhone and iPad:** the app controls a computer that runs Xtop, and opens RDP and SSH; it cannot be controlled itself. It can share the iPhone screen view-only through the system screen broadcast.

**Check your Windows download.** Each Windows release lists the installer's SHA-256 in `SHA256SUMS.txt`. In PowerShell:

```powershell
Get-FileHash .\XtopRemote-Setup-1.2.2.exe -Algorithm SHA256
```

The SHA-256 of `XtopRemote-Setup-1.2.2.exe` is:

```
58fc8bc0ce6d4de91d667ad2aa2d54b4a8738db5146daf0c5ad19c8d1f46e8f5
```

Since 1.1.10, the Windows installer and the app are signed by the publisher "akkadX LLC" through Microsoft Artifact Signing, with a certificate Microsoft issues after verifying our identity, so Windows shows our name. Version 1.1.9 and earlier were not Authenticode-signed, so SmartScreen may warn for them. Download Xtop only from this repository's Releases or from [xtopremote.com](https://xtopremote.com/en/download), never from a file someone sends you in a chat.

> [!TIP]
> Installed copies update themselves automatically, and the app verifies every update's signature before installing it. See what changed in [CHANGELOG.md](https://github.com/akkadX/xtop/blob/main/CHANGELOG.md).

## Quick start

**Help someone (or get help)**

1. **Download and open Xtop** on the device that needs help. It shows a permanent 10-digit device number.
2. **The helper connects** with that number (or a one-time invite code) from the Xtop app or from [app.xtopremote.com](https://app.xtopremote.com/).
3. **Approve the request** after checking the name, and choose what the helper may do. End the session any time.

**Reach your own servers**

1. Open the **Servers** page and add an RDP connection for a Windows computer or server, or SSH for a terminal.
2. **Add the server** once: address, port and user name, and a password or key.
3. **Connect.** Check the certificate or key fingerprint the first time; from then on Xtop checks it for you.

> [!IMPORTANT]
> Only accept requests from people you know and asked for help. Real banks, police and support teams do not call you to ask for access to your computer. Read [Safe remote help: avoid scams](https://xtopremote.com/en/blog/safe-remote-help-avoid-scams/).

## Security and privacy

- **Consent by default.** Nothing starts without the owner's approval, and every permission can be withdrawn during the session. Password access works only for people the owner gave it to.
- **Before sign-in, guarded.** At the sign-in and lock screen only the access password or a remembered device gets in; a visible badge stays on screen for the whole session.
- **Your server logins stay with you.** RDP and SSH details live in an encrypted vault on your device and are never sent to Xtop servers.
- **Certificate and key checks.** RDP certificates and SSH keys are pinned by fingerprint; a change brings a red warning, never a silent connection.
- **Nothing of your session on our servers:** not your screen, sound, clipboard, files, file names or chat.
- **Counts only.** The service keeps aggregate counts (how many sessions, how long, which features) with no names, device numbers or IP addresses. Session history, address book and thumbnails stay on your own device.
- **Signed updates.** Every update manifest is signed with an Ed25519 key held only by the publisher; the app verifies the signature and the file fingerprint before installing, and refuses older versions. Since 1.1.10, the Windows installer and the app are also Authenticode-signed by "akkadX LLC".
- **Said openly:** a check code shown on both screens to confirm the encryption keys is not built yet.

Read more: [Security and privacy](https://xtopremote.com/en/features/security/) · [Privacy policy](https://xtopremote.com/en/privacy) · [How encryption protects a session](https://xtopremote.com/en/blog/webrtc-encryption-explained/) · [Report a vulnerability](https://github.com/akkadX/xtop/blob/main/SECURITY.md)

## FAQ

<details>
<summary><b>Can someone connect to my computer without my knowledge?</b></summary>

No. Every connection reaches you as a request showing who is asking and from where, and nothing happens until you approve. Unanswered requests are declined. The only exception is password access: it works only for someone you gave the access password to, or a device you chose to remember, and a lock stops repeated wrong attempts.
</details>

<details>
<summary><b>Can I connect to a Windows server with RDP?</b></summary>

Yes. The Servers page connects to Windows computers on your network and, since 1.1.13, to hosted Windows servers on the internet, from a computer or a phone. The remote computer needs RDP turned on (Windows Pro or Server). Xtop checks the server's certificate on every connection and warns you clearly if it changes.
</details>

<details>
<summary><b>Does Xtop work before I sign in to Windows?</b></summary>

Yes. Since 1.1.13, Xtop starts with Windows before sign-in and works at the lock screen, on by default for installs for all users. You can type the Windows password or PIN remotely, but only someone with the access password or a remembered device gets in at that point. You can turn it off in Settings, General, Installation.
</details>

<details>
<summary><b>Where are my SSH and RDP passwords stored?</b></summary>

In an encrypted vault on your own device only. They are never sent to Xtop servers, never synced with an account and never written to logs. A password you choose not to save is used for that connection only.
</details>

<details>
<summary><b>Will my device number change when Xtop updates?</b></summary>

No. Since 1.1.12 your device number stays the same across updates.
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

No dates we cannot keep. Done so far, and what is next:

- [x] Windows 10 and 11, macOS 12 or later, Linux (`.deb`), Android 8 or later, iPhone and iPad
- [x] Helper console in the browser (computer and phone)
- [x] Arabic, English and Central Kurdish (Sorani); the app opens in your device's language
- [x] Nearby devices: connect on the same network without internet
- [x] Password access, with remembered devices and a lock after wrong attempts
- [x] Windows installer and app signed by "akkadX LLC" (since 1.1.10)
- [x] SSH terminal with an encrypted vault (1.1.11)
- [x] RDP to Windows computers (1.1.12) and hosted servers (1.1.13)
- [x] A device number that stays the same across updates (1.1.12)
- [x] Start before sign-in and lock screen access, on by default (1.1.13)
- [x] A new design, a file manager with whole folders, and teams for companies (1.2.0)
- [x] A check code on both screens to confirm the encryption keys (1.2.0)

Follow the [platforms page](https://xtopremote.com/en/platforms/) for updates, or watch this repository's releases.

## Community and support

- **Questions and ideas:** [GitHub Discussions](https://github.com/akkadX/xtop/discussions)
- **Bug reports and feature requests:** [Issues](https://github.com/akkadX/xtop/issues/new/choose)
- **Translations:** see [CONTRIBUTING.md](https://github.com/akkadX/xtop/blob/main/CONTRIBUTING.md)
- **Security issues:** please report privately, see [SECURITY.md](https://github.com/akkadX/xtop/blob/main/SECURITY.md)
- **Email:** [hi@xtopremote.com](mailto:hi@xtopremote.com)

> [!CAUTION]
> Never post your device number, invite codes, server addresses, or screenshots that show private data in a public issue or discussion.

If Xtop helps you, a star on this repository helps others find it.

## العربية

**Xtop**: دعم عن بُعد بموافقتك، وسطح مكتب بعيد، وطرفية SSH، في تطبيق واحد. مجاني للاستخدام الشخصي، بلا حساب ولا اشتراك ولا إعلانات.
اقرأ الصفحة كاملة بالعربية: **[README.ar.md](https://github.com/akkadX/xtop/blob/main/README.ar.md)** · الموقع: [xtopremote.com](https://xtopremote.com/)

---

<div align="center">
<sub>Made in Iraq by <a href="https://xtopremote.com/en/about/">akkadX</a> · <a href="https://xtopremote.com/en/">xtopremote.com</a> · <a href="mailto:hi@xtopremote.com">hi@xtopremote.com</a></sub>
</div>
