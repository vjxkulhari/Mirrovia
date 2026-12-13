# Mirrovia

Mirror and control an Android phone on Windows, or use its cameras and microphone for a webcam preview and local recording.

[Download Mirrovia for Windows x64](https://github.com/vjxkulhari/Mirrovia/releases/latest) · [All releases](https://github.com/vjxkulhari/Mirrovia/releases)

## Quick start

1. Download the Windows ZIP from Releases. Extract **the entire folder** before opening Mirrovia.exe. Keep the resources and locales folders alongside the executable.
2. On your Android phone, enable Developer options. For USB, enable USB debugging, connect a data cable and authorize your own PC. For Wi-Fi, use Android 11 or newer, enable Wireless debugging and pair on the same trusted network using the QR code or pairing code.
3. Select **Launch**. Switch between **Mirror screen** and **Use as webcam** at the top of the window.

Only authorize computers you trust. Turn off debugging or revoke pairing when you finish using it.

## Features

- Control the phone with your mouse and keyboard. Pause, rotate, pin the window or take a screenshot.
- Choose PC only, PC + phone (Android 13+) or Phone only for mirror audio. PC audio requires Android 11 or later.
- Switch between the front and rear cameras, adjust image settings, mute the microphone and record locally. Camera capture requires Android 12 or newer. Available resolutions and frame rates depend on the device and its Android camera API.
- Use light and dark themes. Open Settings and choose **Check for updates** to check GitHub Releases.

## Optional Windows virtual camera

On Windows 11 x64, close Mirrovia and video calling apps before running **resources/camera/AainaCameraSetup.exe**. The unsigned installer needs administrator approval. It installs a machine-wide Media Foundation component under Program Files and registers it in Windows. Only install it if you trust this release. The preview and recording features work without this step.

Reopen Mirrovia, select webcam mode and choose **Aaina Camera (Windows Virtual Camera)** in your calling app. The device keeps its original name for compatibility. Output is 720p at 30 or 60 FPS. A slower phone feed repeats frames at higher output rates. A Windows microphone driver is not bundled. See [camera setup and removal instructions](#removing-mirrovia) below.

## Removing Mirrovia

Close the app. If you installed the optional camera, follow the uninstall instructions in resources/camera/README.txt before removing the extracted folder. Recordings and screenshots are saved separately in Videos/Mirrovia and Pictures/Mirrovia.

## Release information

This repository distributes unsigned Windows builds. The ZIP includes the application runtime, Android platform tools, scrcpy server and third-party notices. Verify the ZIP with the SHA-256 file attached to the same release. No automatic installation is performed by the update checker.

Mirrovia contacts GitHub to check releases on request and loads the developer avatar from GitHub when the developer panel opens.

Developed by [vjxkulhari](https://github.com/vjxkulhari).
