# Changelog

All released versions of Xtop Remote. Downloads are on the [Releases page](https://github.com/akkadX/xtop/releases) and at [xtopremote.com](https://xtopremote.com/en/download).
Installed copies update themselves automatically; every update is signed and verified by the app.

Latest version: 1.2.2.

## 1.2.2 (2026-12-29)

- **On Windows, passwords stay hidden from the helper.** During a session a password you type is black in the helper's picture, even after you press the eye. You still see it as usual, and a password the helper types stays visible to them. It is on by default, in Settings, Privacy. Programs that do not tell the system about their password fields are not covered.
- **«Hide my screen for now».** A new button on the session panel blacks out your whole screen until you show it again.
- **Xtop opens during a session.** Open it from its icon on the computer you are helping, and use its home page and settings like any other program.
- **Seasonal icons.** Xtop dresses up for New Year, Ramadan and Eid, and its usual icon comes back by itself. Phones ask first; it can be turned off in Settings.
- **A hidden Dock or taskbar comes out** when the helper moves to the edge of the screen.
- **The helper's name** shows for a moment and no longer sticks to the mouse.
- **Your own computers appear by themselves.** Computers signed in to the same account show up in your device list.
- **One stroke on the phone.** Pull the tools button out from the edge, slide on to a tool or a screen with the same finger, and lift to choose it. The keyboard is one of the tools now.
- **Stuck Windows updates.** If an older version keeps coming back, download this one and open it: it updates the installed copy.

## 1.2.1 (2026-12-26)

- **Windows updates install the first time.** On some computers an update came back to the old version again and again. If yours is stuck like that, restart the computer once, then press «Install and restart».
- **When an update cannot be installed, the app says so** and offers to try again.
- **After an update the app opens on the home screen.**
- **Voice calls are paused on Windows** while we finish testing them. The computer's own sound, chat and everything else work as before, and calls between other systems stay.

## 1.2.0 (2026-12-26)

- **A whole new design** for the computer, the phone and the web page.
- **One «Servers» page** with all your SSH and RDP connections, with search and a filter.
- **File manager:** in a session from computer to computer, see both computers side by side and move whole folders (up to 50,000 files or 20 GB). The owner is asked first and can stop it at any time.
- **An optional second code** from an authenticator app for password access, and a six-digit **check code** on both screens.
- **Computer information**, **your own shortcuts** in the session menu, and a **report after the session** that stays on your device.
- **Android phones can show their screen** so someone can help you. The Google Play edition is for viewing only; control of the phone is optional in the APK.
- **Teams for companies:** a shared, encrypted device list where you choose who sees what. Teams are a paid service; personal use stays free.

## 1.1.20 (2026-12-24)

- **Several connections at once:** on Windows, Mac and Linux, show two or four sessions side by side in one window. Typing goes only to the selected session, which has a green frame.
- **A session in a window of its own:** move it to a second screen and it stays connected. Closing that window puts it back in the main one; it does not end the session.
- **Files straight between two remote computers:** copy a file on one and paste it on the other, or drag it from one picture to the other. The file passes through your computer, and both computers must run 1.1.20 for dragging and allow control and files. Dragging from Linux needs X11; on Wayland, use copy and paste.
- **Updates go straight to the newest version** instead of one release after another.

## 1.1.19 (2026-12-23)

- **«Remember this device»:** it now works on the same network too, on phones and computers. Type the access password once, tick the box, and the next connection opens without it. A choice you saved before the update is used as well.
- **A single refusal** no longer erases it from your device.
- **Privacy policy:** the copy inside the app is up to date.

## 1.1.18 (2026-12-23)

- **Windows' «Yes / No» prompt:** the person connected sees it and answers it, from a phone, a computer or the browser. It shows every time it comes up, also when it opens on the second screen. Needs Xtop installed for all users.
- **Control does not pause:** the owner moving the mouse no longer stops the person helping. On Mac, control now covers Xtop's own windows too. The owner can still pause or end the session from the panel.
- **The Xtop service:** comes back by itself after every update, and the app starts it if it is stopped.
- **Session summary:** comes up by itself when a session ends, with a clearer layout.

## 1.1.17 (2026-12-23)

- **A second person in the same session:** while a session runs, a second helper can ask to join. The owner gets a request card, both show in the small window, and each has their own «End». Each helper sees who else is in the session.
- The caller's profile photo shows on the request window and the small window.
- Files are on from the first connection, also with the access password.
- The small window drags anywhere without growing, and can be hidden.
- Controlling apps run as administrator no longer stops with «You're driving now».

## 1.1.16 (2026-12-22)

- **Full control in a session:** whoever you let in can use every window, including Xtop's own and apps running as administrator. With the all-users install they can also answer the Windows permission prompt.
- Without the all-users install, the device owner taps **Allow** once to let Xtop control administrator apps.
- Redesigned Account and Settings on the phone, with a profile photo (synced end-to-end encrypted).
- A new About page with the app's journey, and a clearer History grouped by day.
- On Android the bottom bar is now glass that follows your finger, plus new tips for SSH, RDP and nearby devices.

## 1.1.15 (2026-12-22)

- The SSH and RDP sections keep the same name in every language.
- The add-computer form explains that RDP works on your local network and with internet servers.
- Stability and performance improvements.

## 1.1.14 (2026-12-22)

- Remote desktop on the phone opens in the same session page as a regular session: the same keyboard bar, key pad, typing bar, on-screen mouse, floating button and menu.
- Fixed remote desktop on Android, which closed the app as soon as you pressed Connect.
- On iPhone (iOS 26), the Device · SSH · Remote desktop bar is the system's own Liquid Glass control, like the tab bar.
- The add-computer form explains that remote desktop works on your local network and with internet servers.

## 1.1.13 (2026-12-21)

- **Start before sign-in, on by default:** on installs for all users, starting Xtop with Windows before anyone signs in is now on from install, together with the lock screen. You can type the Windows password or PIN remotely; only someone with the access password or a remembered device gets in, and a badge stays on the sign-in screen for the whole session.
- **Remote desktop to hosted servers:** remote desktop now also connects to hosted Windows servers on the internet, guarded by the certificate check: the certificate's fingerprint is kept on first use, and a change brings a red warning whose main button is "Disconnect".
- **A bar of real glass on phones:** the "Device · SSH · Remote desktop" bar is now real glass that lifts, magnifies and follows your finger, then settles with a spring.

## 1.1.12 (2026-12-21)

- **New: remote desktop.** Connect to Windows computers on your network and control them from a computer or a phone, in a section of its own, with a Ctrl+Alt+Del button on the phone key bar.
- **Two sections:** the SSH terminal and remote desktop are now two separate sections, each with its own page.
- **A stable device number:** your device number no longer changes with updates.
- **Your language:** the app opens in your device's language (Arabic, English or Central Kurdish), and the servers screen and add form are tidier.
- **Request window in the middle:** the connection request opens in the exact middle of the screen, so you never miss it.
- **Countdown inside "Decline":** the request is declined when time runs out, and the time left is a thin bar under the button.
- **Local network retries:** retrying on the local network opens a fresh connection, and the phone says "Reaching" until the request arrives.
- **Never lose a request:** if the request window cannot be drawn, a notice appears by the clock.
- **Windows updates:** updates keep working after switching users, and a failed install shows why.

## 1.1.11 (2026-12-20)

- **New "Servers" section:** SSH with a full terminal on computers and phones. Your server details stay in an encrypted vault on your device and are never sent anywhere.
- **A new request window:** a red "Decline", and the request closes at once when you decline, when time runs out or when the helper cancels.
- **"Accept requests" off means off:** no request by device number gets through, not even on the same network or with the password, and the caller sees that requests are paused.
- **The helper's real name:** shows in the request and the history (the phone's name or model, or "Chrome on Android" from the browser) instead of "localhost".
- **Password access from a phone** on the same network now works.
- **Two columns:** the home screen uses two columns on wide and full-screen windows.
- **Windows start screen:** no longer freezes when the sound device is busy or stuck.

## 1.1.10 (2026-12-15)

Windows, Linux and Android.

- **Full help by default:** when someone helps you, view, control, clipboard and files are on by default; view-only is your choice.
- **Files both ways:** copy and paste files in either direction without a prompt per file; the idle check now waits 30 minutes, with a 60-second countdown.
- **Windows administrator prompts:** helpers can click UAC prompts and the secure desktop by default. The installer now installs for all users with the service (or for this user only if the permission is refused); the prompts also show on phones and in the web console, and Settings has "Repair the service".
- **"No internet" fixed on some PCs:** built-in trusted certificate roots, a DNS fallback, and a clear reason when the connection fails (DNS, blocked, wrong clock, proxy…).
- **Typing on phones:** tapping a text field no longer pops up the keyboard; a keyboard button and a shortcuts bar (select all, copy, paste, cut, undo, Enter, Tab, Esc, arrows…; Cmd on Mac computers) instead.
- **Small screens:** no crash at start on small screens (1366×768 at 150 %).
- **Uninstall window:** card-sized, movable and minimizable, and no longer waits a minute.
- **Signed by akkadX LLC:** the Windows installer and app are now Authenticode-signed by the publisher "akkadX LLC".

## 1.1.9 (2026-12-15)

Windows, Linux and Android.

- **Passkeys inside the app:** sign in with the Windows Hello or phone passkey window, without opening a browser.
- **Manage passkeys:** add and remove passkeys inside the app.
- **No browser needed:** the privacy policy and links are shown inside the app.

## 1.1.8 (2026-12-15)

Windows, Linux and Android.

- **Comes back by itself:** if the app closes suddenly during a session, it reopens within seconds and continues the same session.
- **Reconnecting:** after a sudden disconnect, you no longer see "the device is in another session".

## 1.1.7 (2026-12-14)

Windows, Linux and Android.

- **Microphone only during a call:** sharing your screen or being controlled without a voice call never opens the microphone, so the phone's microphone indicator no longer appears.

## 1.1.6 (2026-12-14)

Windows, Linux and Android.

- **Phone:** pinch to zoom starts every time, in both trackpad and touch modes, and after zooming in a tap lands exactly where you see it.
- **Phone:** a "Reconnect" button on the session-ended screen takes you back to the same device in one tap, and the screen says so when a session ended because you left the app.
- **Linux:** ordinary windows lying over Xtop's own windows can be clicked and controlled normally.

## 1.1.5 (2026-12-14)

Windows, Linux and Android.

- **Incoming request card:** a request now appears as a small card in the corner of the screen with Accept and Decline, instead of opening the whole app.
- **Quick password:** set the access password from the home screen, protected by the Windows administrator prompt.
- **Owner bar:** notices show as a row under the bar instead of covering it, and the window keeps its size and position after a session from a phone.
- **Linux:** remote typing arrives exactly as typed, Arabic included; works on machines without sound; tray icon fixes.

## 1.1.4 (2026-12-13)

Windows, Linux and Android.

### Nearby devices
- **On the same network:** a new section on the home screen with a card for each nearby device (system icon, name or model, number) and one click to connect.
- **Local connection without internet:** the number reaches a device on the same network, with a "local connection" badge and an option to allow local connections.
- **More reliable discovery:** nearby devices show by default on every system, virtual adapters (WSL, Docker, VPN) are ignored, and the installer adds a firewall rule for the app.

### Sessions
- **Drag and drop** files onto the session window to send them.
- **Owner bar:** hidden from the helper's picture, and a "collapse" button shrinks it to a small badge with the timer and a one-click "End".
- **Requests always reach the owner:** screen sharing, call and recording requests arrive even when the panel is minimised, and are withdrawn after 60 seconds without an answer.
- **Phone as the helper:** pointer speed and acceleration, scroll speed, the keyboard opens when you tap a text field on the computer, and a full-screen landscape layout.
- **Online badge:** a clear "online" or "offline" badge on device cards.

### Windows
- **Clearer dark mode** with distinct layers, readable secondary text and filled secondary buttons.
- **Start before sign-in** really installs and runs its Windows service, and Settings shows its true state.
- **Old copies of Xtop** are removed automatically with a small notice; no other program is touched.

## 1.1.3 (2026-12-13)

Windows, macOS, Linux and Android. The latest version for macOS.

### Access
- **At the Windows sign-in screen:** the option "start Xtop with Windows, even before sign-in" allows password access after a restart, before anyone signs in, with a <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Del</kbd> button.
- **Wake a computer remotely:** a computer that is off can be started through another online Xtop device on the same network, from the address book.

### Sessions
- **Phone as the helper:** double tap and drag, two-finger scrolling, an on-screen mouse, sticky <kbd>Ctrl</kbd>, <kbd>Alt</kbd> and <kbd>Win</kbd>, Caps Lock, a shortcut row and drawing tools.
- **Copy and paste files:** copy on one device with <kbd>Ctrl</kbd>+<kbd>C</kbd> and paste on the other with <kbd>Ctrl</kbd>+<kbd>V</kbd>, with Windows' own progress bar.
- **Received files folder:** choose it yourself; your choice is remembered.
- **Pointer:** the helper always sees the mouse pointer during control.
- **Microphone:** never opened outside a voice call, and computer sound is captured from the speakers only.

### Windows and service
- **Installer** messages in Xtop's design and your language; a broken copy is repaired instead of failing.
- **New domain:** xtopremote.com; older copies move to it automatically.
- **Network check** in plain words: result, delay, estimated speed and path type.
- **"Lock Windows after the session"** is now off by default and explains exactly what it does.
- **macOS:** fixed Screen Recording and Accessibility permissions that showed as on but did not work.
- **Security fixes:** the sign-in screen option is bound to its owner, your files are sent only when you press "Send", and a remembered device can sign in only to the number you typed.

## 1.1.2 (2026-12-08)

Windows, macOS, Linux and Android: the first release for macOS, Linux and Android.

- **Password access (optional, off by default):** the owner sets a password, and a helper who knows it connects without waiting for approval, with "remember this device" and a lock after wrong attempts.
- **"Request control":** the helper asks for control or files during the session instead of reconnecting.
- **Extra protection:** the other side cannot click Xtop's own windows on your device (approval, sound, settings).
- **Notices from the Xtop team** arrive inside the app, with a list and an alert.
- **Optional account** to sync settings and the address book, end-to-end encrypted.
- **Special keys** follow the other device's system (Windows, macOS, Linux).
- **Steadier sessions:** one copy of the app at a time, quiet reconnects after a short drop, and a request is resent once automatically.
- **Animated start screen** with a short tone; the sound can be turned off in Settings.

## 1.1.1 (2026-12-08)

Windows.

- **Nearby devices:** an encrypted local connection on the same network, even without internet.
- **New full name:** Xtop Remote in Windows and the installer; the logo stays Xtop.
- **Picture:** no more frozen picture (the app requests a new frame and restarts capture if it stops), the screen stays awake during a session, and quality modes: Smooth first, Clarity first, Data saver and Auto.
- **Consent window** shows every permission, and the Allow button says exactly what it grants.
- **Session panel:** a live timer and a small floating button that sticks to the screen edge; one clear pointer during control.
- **All settings now work,** including the per-file confirmation, locking Windows after the session, the proxy and the file speed limit.
- **Stronger protection:** no session without your approval on your device, the device key is encrypted, and misleading names are cleaned.
- **Uninstall** with a proper window and a repair option.

## 1.1.0 (2026-12-07)

### New look
- **New design:** a completely new look for the app, the browser console and the dashboard, with short tips the first time you use them.
- **Settings:** organised into 10 clear sections. Arabic is the default language.

### Sessions
- **In-app session:** an auto-hiding toolbar, a vertical drawing bar, pointers labelled with their owner's name, and a check when the session is idle.
- **Text tool:** type words right on the other device's screen.
- **All screens:** see every screen of the other device side by side, the way they are arranged.
- **Files-only session:** exchange files with no screen sharing and no control.
- **File transfer:** resumes where it stopped after a dropped connection.
- **<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>End</kbd>:** ends your session at once; the keys never reach the other device.

### Requests and safety
- **Pause requests:** for 15 minutes, an hour, or until you turn them back on. People asking see your device as "paused for now".
- **Notify when online:** a heads-up when a device from your address book becomes available, and a badge when a request comes from someone in your address book.
- **Blocked numbers and request policy:** choose who can ask to connect to your device, and report an unwanted request or session.
- **Security:** permission presets in one click, and the helper sees a hint when a Windows administrator (UAC) prompt appears on the other device.

### Windows
- **Start with Windows:** Xtop can start in the background when the computer starts (optional).
- **Install and uninstall:** installs to Program Files for all users of the computer. Uninstalling asks an optional reason and lets you keep the address book and history.

### Service
- **Dashboard:** any live session can be ended from the service dashboard, and the dashboard login is protected with Cloudflare Turnstile.
