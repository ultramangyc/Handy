<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./handy-dark.png">
  <img src="./handy-icon.png" width="112" height="112" alt="Handy">
</picture>

# Handy

[![Version 1.0.2 (11)](https://img.shields.io/badge/version-1.0.2%20%2811%29-007aff?style=plastic)](https://github.com/ultramangyc/Handy/releases/latest)
![iOS and iPadOS 17+](https://img.shields.io/badge/iOS%20%7C%20iPadOS-17%2B-161617?style=plastic&logo=apple&logoColor=white)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-161617?style=plastic&logo=apple&logoColor=white)
![Swift and SwiftUI](https://img.shields.io/badge/Swift-SwiftUI-f66932?style=plastic&logo=swift&logoColor=ff593a)
![Free to use](https://img.shields.io/badge/price-Free-168664?style=plastic)

[**简体中文**](./README_ZH-CN.md)　·　[**English**](./README_EN.md)

**Turn your iPhone or iPad into a wireless keyboard and trackpad for your Mac.**

[Download](https://github.com/ultramangyc/Handy/releases/latest) · [Features](#features) · [Keyboards and languages](#keyboards-and-languages) · [Gestures](#gestures) · [Setup](#setup) · [Support](#support)

</div>

I’d just leaned back in my chair when my AI agent asked, “Should I continue?” I had a phone in my hand and a mouse just out of reach. I made Handy so I could tap once, type a quick reply and stay right where I was.

<p align="center"><img src="./visible-en.jpg" width="820" alt="Handy in landscape with a Touch Bar, shortcut bar and trackpad"></p>

## Features

**A layout for each task.** Use the full trackpad from the couch, switch to the large keyboard for shortcuts, or keep both on screen. Choose the order and relative size of the controls. Double-tap empty space to hide the toolbar and swipe in from an edge to bring it back.

| Phone keyboard | Immersive mode | Order and proportions |
| :---: | :---: | :---: |
| <img src="./portrait-en.jpg" alt="Phone keyboard" width="260"> | <img src="./immersive-en.jpg" alt="Immersive mode" width="260"> | <img src="./layout-en.jpg" alt="Order and proportions" width="260"> |

*These previews use the app’s own views at sample sizes. Available space and controls vary by device.*

**Shortcuts that follow your work.** Put editing tools within thumb reach in Final Cut Pro and switch to Back and New Tab in a browser. Pin a bar by holding the device name. Tap an app icon to open an approved Mac app or bring it to the front. Store a different setup for each Mac.

**One-handed input.** Sticky modifiers let you tap ⌘ and then C to copy. Tap Type to compose text with your phone’s input method. Hold the space bar to move the pointer or text cursor.

**Choose the feel.** Mix silver, classic black, space black, midnight and starlight finishes. Adjust key depth, haptics and backlighting. The sound options include Magic Keyboard, iOS and mechanical styles. Sound and backlighting are off by default. F4 opens Applications on the Mac. F5 and F6 adjust Handy’s key lighting.

**Landscape Touch Bar.** Switch to Final Cut Pro to use editing shortcuts and swipe frame by frame without a workflow extension. There is no absolute project timeline. On a remembered Mac, compatible players can show titles, artwork and progress. Play, pause, skip or drag to preview a time and release to seek. Some web players need video seeking enabled under Experimental and may briefly move the pointer on your Mac. Touch Bar support is still in development and varies by app.

**Make the layout yours.** Drag the handles in layout settings to reorder the keyboard, shortcuts and trackpad. On the full keyboard, tap the globe to switch Mac input sources or hold Fn for F1–F12. The customizable top-right key toggles immersive mode by default.

## Keyboards and languages

Use the phone keyboard on a portrait iPhone or the iPhone Duo cover display. Switch between letters, symbols and function keys, or restore the complete keyboard in Settings. The full-size keyboard with a dedicated number pad is exclusive to iPad.

### 18 keyboard layouts

| Key shape | Layouts |
| --- | --- |
| ANSI · 6 | Simplified Chinese (Pinyin), Traditional Chinese (Taiwan, Zhuyin), Traditional Chinese (Hong Kong, Cangjie), US English, Korean (2-Set), Thai |
| ISO · 11 | British English, International English, French (AZERTY), German (QWERTZ), Russian, Ukrainian, Arabic, Spanish (Spain), Spanish (Latin America), Portuguese (Portugal), Italian |
| JIS · 1 | Japanese (JIS) |

Handy suggests a layout from the Mac input source. It falls back to the phone or tablet language if the Mac is unavailable or unrecognized. Choose a layout manually or hide secondary legends such as kana, Hangul or Zhuyin. If a key produces an unexpected symbol, check the Mac input source.

### 18 interface language and region options

The interface follows the system by default. You can select a language in Settings independently of your keyboard layout.

| Language | Choices |
| --- | --- |
| Chinese | Simplified Chinese, Traditional Chinese (Taiwan), Traditional Chinese (Hong Kong) |
| English | US, UK, International |
| Spanish | Spain, Latin America |
| Other languages | Japanese, Korean, French, German, Russian, Ukrainian, Thai, Arabic, Portuguese (Portugal), Italian |

## Gestures

| On the trackpad | On the Mac |
| --- | --- |
| Move or tap with one finger | Move the pointer or click |
| Hold and move | Drag a file or window |
| Tap with two fingers | Secondary click |
| Scroll with two fingers | Scroll with momentum |
| Pinch or spread | Zoom in supported apps |
| Swipe left or right with three fingers | Switch desktops |
| Swipe up or down with three fingers | Mission Control or App Exposé |

## Setup

1. Get both apps from [GitHub Releases](https://github.com/ultramangyc/Handy/releases/latest). Use the IPA with LiveContainer or your own signing setup on iOS or iPadOS 17 or later. For macOS 14 or later, download the ZIP and move the app to Applications. The Mac build uses a dedicated self-signed certificate and has not been notarized by Apple.
2. Connect both devices to a trusted local network. Grant Accessibility to Handy Mac and start pairing. Allow camera and local network access on your phone or tablet.
3. Scan the QR code in Handy and compare the numbers before approving the connection on your Mac. Choose to remember the device for automatic reconnection or allow one session.

Control events travel over an encrypted local connection. Look at the Mac display as you work. You can pause input or forget a device on the Mac. Experimental clipboard sharing requires both devices to opt in.

### Updates

**Mac** — Choose Check for Updates, then Update Now. Handy downloads the update from GitHub, verifies the publisher’s signature and waits for devices to disconnect before installing. Automatic installation is off by default. When upgrading to 1.0.2, macOS may ask you to confirm Accessibility or Keychain access again.

**iPhone and iPad** — Check Settings → About Handy → Software Update or import the GitHub IPA link into LiveContainer. Confirm installation in the host app.

## Support

All public features are free, with no ads or paywalls. [Feedback](https://github.com/ultramangyc/Handy/issues) is welcome from everyone. Please leave pairing codes, network addresses and personal files out of public reports.

[Support Handy on Afdian](https://ifdian.net/a/shunshou) with an optional one-time contribution. There are no recurring charges for these options.

| Option | Once | What it includes |
| --- | ---: | --- |
| ☕ [Support Handy](https://ifdian.net/item/4f9bfefe047411f2a0f352540083324c) | ¥9.90 | A coffee for the developer. This option does not include beta access. |
| ✨ [Early access](https://ifdian.net/item/5d5a53d8047411f2b6e952540083324c) | ¥19.90 | Ongoing access to future beta rounds, the beta discussion group, feature polls, development updates and design previews. |

Beta builds are shared as development progresses. Group invitations and testing details are sent through Afdian. Test builds may have compatibility issues and require manual installation.

---

This repository hosts binary releases, documentation and feedback. The application source is private. Handy is an independent project. It is not affiliated with, sponsored by or endorsed by Apple Inc. All trademarks belong to their respective owners.
