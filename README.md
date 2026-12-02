# YT for TV

![iPadOS](https://img.shields.io/badge/iPadOS-26%2B-blue?logo=apple)
![Swift](https://img.shields.io/badge/Swift-5.9-orange?logo=swift)
![Version](https://img.shields.io/badge/version-2.1-red)
![License](https://img.shields.io/badge/license-Apache--2.0-blue)

Watch YouTube in its **Leanback TV interface** on your iPad. It's the same big-screen interface normally reserved for smart TVs, with an on-screen remote, swipe navigation, and a Liquid Glass UI built for iPadOS 26.

## Features

- **YouTube Leanback UI**: loads `youtube.com/tv` with a Samsung Smart TV user agent to unlock the full big-screen interface.
- **On-screen remote**: a floating glass button opens a remote with a D-pad, OK, Back, Play/Pause (the icon and label switch with playback), and Home.
- **Swipe navigation**: swipe to move around the interface. Swipe down during a video to go back.
- **Liquid Glass UI**: every control uses interactive glass, with red accents on the main actions.
- **Button suonds**: iPads have no Taptic Engine, so presses play a short click, a little different each time. iPhones use haptics. You can turn this off in Settings.
- **Landscape only**: portrait shows a reminder until you rotate the device.
- **Offline screen**: a friendly message appears when the connection drops, and the app reloads when it returns.
- **Foldable iPhone support** (new in 2.1): Open, Laptop, or Tent mode. In Laptop mode the video sits on top and the remote below.
- **Update checker** (new in 2.1): the app tells you when a new version is ready.
- **Add Hylance Source** (new in 2.1): add the Hylance source to SideStore from the About panel for automatic updates.
- **Feedback and support** (new in 2.1): send feedback, email support, visit the website, or watch the YouTube channel from the About panel.
- **Features list** (new in 2.1): every feature in one place, with new ones marked.
- **Reset App** (new in 2.1): sign out, clear web data, and restore every setting to its default from the Settings panel.
- **Settings panel**: reload, go home, auto-hide the remote during video playback, sound or haptic feedback, About App, Export IPA, and Reset App.
- **About panel**: version, build number, copyright, and links to Features, What's New, GitHub, the website, YouTube, and support.
- **What's New**: a one-time overview of each release's changes on first launch.
- **Export IPA**: packages the app as a sideloadable `.ipa` from the Settings panel.
- **Display always on**: the screen stays awake during playback.

## Screenshots

<p align="center">
  <img src="https://pixel-guys-projects.github.io/YT-for-TV/assets/S1.png" width="48%" alt="Screenshot 1">
  <img src="https://pixel-guys-projects.github.io/YT-for-TV/assets/S2.png" width="48%" alt="Screenshot 2">
</p>
<p align="center">
  <img src="https://pixel-guys-projects.github.io/YT-for-TV/assets/S3.png" width="48%" alt="Screenshot 3">
  <img src="https://pixel-guys-projects.github.io/YT-for-TV/assets/S4.png" width="48%" alt="Screenshot 4">
</p>

## Requirements

- An **iPad** running **iPadOS 26** or later
- **SideStore**, or any other way to sideload IPAs

## Installation

1. Go to the **Releases** tab and download `Release-2.1.ipa` from the [v2.1 release](https://github.com/pixel-guys-projects/YT-for-TV/releases/download/v2.1/Release-2.1.ipa).
2. Open SideStore (or your sideloading app), go to the Apps section, and import the IPA to install it.
3. Open **YT for TV** from your Home Screen and enjoy!

To get automatic updates, add the Hylance source to SideStore: `https://pixel-guys-projects.github.io/Sideloader-Source/source.json`

## How It Works

YT for TV loads `youtube.com/tv` in a `WKWebView` with a Samsung Smart TV user agent, which tricks YouTube into serving its Leanback interface instead of the standard mobile site.

The app is layered above the web view:

- A **56×56pt trigger button** in the bottom-right corner opens the remote.
- The **remote panel** appears only when open, so taps elsewhere reach the video underneath.

Remote presses are sent to the page as DOM `keydown` and `keyup` events through `evaluateJavaScript`. Swipes are converted to arrow keys.

The **Export IPA** button uses a pure-Swift ZIP implementation to package `Bundle.main.bundleURL` into a `Payload/` folder and writes the `Info.plist` for the exported build. It runs entirely on-device, so no Mac, Xcode, or command line is needed.

## Support

- Feedback: https://us.wps.com/forms/g/yFG5SfkL/
- Email: hylance.support@gmail.com
- Website: https://hylance.framer.ai
- YouTube: https://www.youtube.com/@hylance-channel

## License

Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). See the `LICENSE` file for details.

---

Made by [Hylance](https://github.com/pixel-guys-projects) · Built entirely on iPad with Swift Playgrounds
