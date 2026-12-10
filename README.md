🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Remote Android

### Remote help for Android phones.

*A helper on a PC sees your phone screen and operates it with the mouse.* ⚡

![Platform](https://img.shields.io/badge/Platform-Android-0078D6) ![License](https://img.shields.io/badge/License-Free-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Latest version: [Releases](../../releases/latest)  
👉 Shop and licences: [glx-tools.de](https://glx-tools.de/product/glx-remote-android-client/)

---

## 📖 About GLX Remote Android

### Remote help for Android phones

GLX Remote Android brings remote help to Android phones and tablets. A trusted person using GLX Remote Windows on a PC sees the screen of your phone and can operate it, just as if they were holding it. Ideal for parents and grandparents who get stuck with an app or a setting.

### Simple to connect

You read your GLX ID and password from the app, pass them on and confirm the connection on the phone. That's all. During the session you can chat with your helper and end it at any time.

### Operated with the mouse

The helper taps with a mouse click, opens context menus with a right-click, goes back with the mouse back button and scrolls with the wheel. The app works in portrait and landscape and takes over the design of the helper's program.

### Secure and private

Every connection needs ID, password and your confirmation. Over the internet the connection is encrypted through the GLX server, in the same network also direct. Screen sharing uses the Android screen capture permission, and control runs through the Android accessibility service only during a session you allowed.

### Free

GLX Remote Android is free of charge and without ads, in German and English. The helper uses GLX Remote Windows.

---

## 📸 Overview & Screenshots

### 1️⃣ Start screen with GLX ID and password

<p align="center"><img src="screenshots/01.png" alt="Start screen with GLX ID and password" width="850"></p>

### 2️⃣ Session with chat

<p align="center"><img src="screenshots/02.png" alt="Session with chat" width="850"></p>

### 3️⃣ Connection request

<p align="center"><img src="screenshots/03.png" alt="Connection request" width="850"></p>

---

## ✨ Features

- 🚀 **Help on the phone from far away:** The helper sees your phone screen on the PC and solves problems with apps and settings.
- 🧩 **Mouse control:** Tap with a click, right-click for the context menu, mouse back button for back, wheel for scrolling.
- ⚙️ **Simple connection:** GLX ID and password in the app, confirm on the phone, done.
- 🔒 **Chat:** Write with your helper during the session.
- 📂 **Disconnect at any time:** You stay in control and can end the help whenever you want.
- ⚡ **Secure:** Every connection needs ID, password and your confirmation; internet connections are encrypted.
- 🎨 **Privacy:** Control runs through the Android accessibility service only during a session you allowed.
- 🌍 **Runs on older devices too:** Works from Android 6 in portrait and landscape; mouse gestures need Android 7 or newer.
- 🛠️ **GLX design:** Takes over the colours of the helper's design, German and English.
- 📊 **Free:** No cost, no ads. The helper uses GLX Remote Windows.

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

### 🔗 Who controls, who receives

Control always comes from **GLX Remote Windows**. All other programs in the group are receivers: they show a GLX ID and a password, ask before every connection and can then be viewed and operated.

```mermaid
flowchart LR
    W["🖥️ GLX Remote Windows<br/>(helper)"]
    W -- controls --> W2["🖥️ GLX Remote Windows<br/>on another PC"]
    W -- controls --> C["💻 GLX Remote Client<br/>(installed)"]
    W -- controls --> Q["⚡ GLX Remote Quick<br/>(no installation)"]
    W -- controls --> A["📱 GLX Remote Android<br/>(phone, tablet)"]
    W -- controls --> T["📺 GLX Remote TV<br/>(Android TV, Google TV, Fire TV)"]
    G(["🌐 GLX server<br/>GLX Remote relay"]) -. relays over the internet .- W
```

| Program | Device | Role |
|---|---|---|
| **GLX Remote Windows** | Windows 10 and 11 | **Controls** other devices and can also receive help |
| **GLX Remote Client** | Windows | **Receives**, installed once, waits in the notification area |
| **GLX Remote Quick** | Windows, a single EXE | **Receives**, no installation, new password for every session |
| **GLX Remote Android** | Android phones and tablets from Android 6 | **Receives**, picture and chat, control via accessibility service |
| **GLX Remote Android TV** (app "GLX Remote TV") | Android TV, Google TV, Fire TV from Android 6 | **Receives**, with a remote control in the helper's session window |
| GLX server (GLX Remote relay) | Server | Brokers connections over the internet and only passes on the end-to-end encrypted data |

- On the same network devices connect **directly**, over the internet through the **GLX server**.
- GLX Remote Windows and GLX Remote Client can also be linked to a **GLX Cloud**. Cloud administrators then control the PC right in the web browser (for example in GLX Browser, Chrome, Edge or Firefox).
- The installed version and Quick share the same GLX ID on a PC. When the installed version starts, it closes a running Quick. When Quick starts while the installed version is running, it brings that window to the front and closes itself.

### 📱 The app

| Area | Content |
|---|---|
| **Get help** | Your GLX ID and password in large type, buttons "New password" and "Copy ID", switch "Allow remote access", display "Connected to GLX server" or "home network only" |
| **Allow control** | Leads straight to the accessibility settings, turn on "GLX Remote Steuerung" there. Then shows "Control is turned on". |
| **Allow notifications** | from Android 13, so requests arrive in the background too |
| **Start with the device** | GLX Remote is reachable again after switching on |
| **Running session** | "Connected to …", Disconnect button, chat with the last 20 messages and an input field "Message to the helper" |

- Messages from the helper also appear **at the top right above any app**.
- Works in portrait and landscape, nothing gets cut off or stretched when rotating.
- Takes over the **design** the helper set in GLX Remote Windows (12 designs: GLX Neon, Dark, Light, Black, Ocean, Forest, Sunset, Ruby, Sand, Lavender, Silbermuschel, High contrast).
- German or English, depending on the device language.

### 🖱️ What the helper can do from the PC

- **See the screen:** Android screen capture, picture quality Fast, Balanced or High, 5, 10, 15, 20 or 30 frames per second (default 10). When the phone rotates, the picture rotates too.
- **Operate with the mouse:** left click = tap, hold = long press, drag = swipe, right click = context menu, mouse back button = back, mouse wheel = scroll, Shift + mouse wheel = scroll sideways.
- **Bar in the session window:** Back, Home, Apps (recent), Keys, Text, Display, Snip, Chat, Options, Reload, Full screen, Disconnect.
- **14 device keys:** notifications, quick settings, power menu, screenshot on the device, volume up, volume down, mute on/off, play/pause, next track, previous track, stop, recent apps, back, home.
- **Send text:** text from the PC is written into the currently selected input field, for example the search. Typing on the PC keyboard works too, including umlauts.
- The helper sees whether control is turned on on the phone.

| Android version | What works |
|---|---|
| Android 7 and newer | Picture, chat and full control with gestures |
| Android 6 | Picture and chat, scrolling; Android only allows gestures from version 7 |

### 🔐 Connection and security

- **GLX ID** with 9 digits, stays the same on the device. **Password** with 6 characters without look-alikes, "New password" at any time.
- Every connection needs GLX ID, password and your **confirmation** (declined after 60 seconds without an answer). Then Android itself asks once more for screen sharing ("Start now").
- After **5 wrong passwords** further attempts are blocked for **5 minutes**.
- Same protocol as GLX Remote for Windows: **end-to-end encryption** with ECDH P-256 and AES-GCM, password proof via HMAC-SHA256. Directly on the home network, over the internet through the GLX server (TLS, the app brings the certificate itself for Android 6 and 7).
- Control runs through the **accessibility service "GLX Remote Steuerung"**, only during a session you allowed. No developer or debugging mode needed, GLX Remote does not read any content.
- Switch **"Allow remote access"**: off = nobody can connect.
- **Back** on the start page asks: **Close** completely or stay reachable **In background**.
<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- Android 6 or newer (mouse control from Android 7)
- The helper needs GLX Remote Windows

---

## 🧪 Trial & License

Free of charge.

---

## 🔗 More about this product

👉 [glx-tools.de](https://glx-tools.de/product/glx-remote-android-client/)  
For support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX Remote Android belongs to these GLX program groups:

**GLX Remote** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-remote&type=repositories)
- [GLX Remote Windows](https://github.com/Dreamdancer100/GLX-Remote-Windows) – remote support for Windows PCs, Android phones and Android TV
- [GLX Remote Client](https://github.com/Dreamdancer100/GLX-Remote-Client) – free receiver for remote help on Windows
- [GLX Remote Quick](https://github.com/Dreamdancer100/GLX-Remote-Quick) – portable remote help for Windows, no installation
- [GLX macOS Remote Basis](https://github.com/Dreamdancer100/GLX-Remote-macOS) – remote support from your Mac
- [GLX Remote macOS Client](https://github.com/Dreamdancer100/GLX-Remote-macOS-Client) – free Mac app to receive remote help
- [GLX Remote Android TV](https://github.com/Dreamdancer100/GLX-Remote-Android-TV) – free remote help for Android TV and Google TV

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann. All rights reserved.  
This is proprietary commercial software. No open-source license is granted. This repository contains release downloads and documentation only; the source code is not published.

---

<div align="center">Made with ❤️ by **Dreamdancer100**</div>
