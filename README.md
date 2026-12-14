<p align="center">
  <img src="docs/assets/icon.png" width="100" alt="Mirrovia icon">
</p>
<h1 align="center">Mirrovia</h1>
<p align="center">Control your Android phone from Windows or use its camera as a webcam.</p>
<p align="center">
  <a href="https://github.com/vjxkulhari/Mirrovia/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/vjxkulhari/Mirrovia?style=flat-square&color=8052cf"></a>
  <img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-2563eb?style=flat-square">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-21875c?style=flat-square"></a>
</p>
<p align="center">
  <strong><a href="https://github.com/vjxkulhari/Mirrovia/releases/latest/download/Mirrovia-Setup.exe">Download for Windows</a></strong> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#virtual-camera">Virtual camera</a> ·
  <a href="https://github.com/vjxkulhari/Mirrovia/issues/new/choose">Report an issue</a>
</p>

| Dark mode | Light mode |
| :---: | :---: |
| ![Mirrovia in dark mode with a connected demo phone](docs/assets/dark.png) | ![Mirrovia in light mode with a connected demo phone](docs/assets/light.png) |

| Screen mirroring | Webcam controls |
| :---: | :---: |
| [![Mirrored phone screen with performance stats and audio settings](docs/assets/screen-mirror.png)](docs/assets/screen-mirror.png) | [![Paused webcam with image adjustments and recording controls](docs/assets/webcam.png)](docs/assets/webcam.png) |

## Quick start

1. Download [Mirrovia-Setup.exe](https://github.com/vjxkulhari/Mirrovia/releases/latest/download/Mirrovia-Setup.exe) for Windows x64. The source archives on GitHub contain documentation only.
2. Close any running copy of Mirrovia and run the installer. Open **Mirrovia** from the Start menu. No manual extraction is needed.
3. Enable Developer options on Android and choose a connection below.
4. When your phone shows **Ready**, select **Launch**. Switch between **Mirror screen** and **Use as webcam** at the top of the window.

| Connection | On Android | In Mirrovia |
| --- | --- | --- |
| USB | Enable USB debugging, connect a data cable and authorize your computer. | Select the connected device. |
| Wi-Fi · Android 11+ | Connect both devices to the same trusted network and open Wireless debugging. | Select **Connect via Wi-Fi** and pair with a QR code or pairing code. |

Only authorize computers you trust. Revoke pairing or turn off debugging when finished.

## What you can do

| Mode | Controls |
| --- | --- |
| **Mirror screen** | Use your keyboard and mouse, rotate the display, take screenshots and view live performance stats. |
| **Webcam** | Switch lenses, flip or rotate the image, adjust noise reduction and sharpness, mute the mic and record locally. |
| **Both** | Pause and resume a session, pin the window above other apps or switch themes. |

Phone audio on PC requires Android 11 or later. **PC + phone** requires Android 13 or later. **Phone only** keeps playback on the phone. Webcam capture requires Android 12 or later.

Recordings go to **Videos/Mirrovia** and screenshots to **Pictures/Mirrovia**.

## Virtual camera

Preview and recording work without installing the optional camera component. To use Mirrovia in a Windows 11 x64 video calling app, close Mirrovia and calling apps, then open `%LOCALAPPDATA%\Programs\Mirrovia\resources\camera` in File Explorer and run **AainaCameraSetup.exe**.

> [!IMPORTANT]
> The Windows installer is unsigned and installs Mirrovia for the current user. Only the optional camera setup requires administrator approval to register a machine-wide Media Foundation component under Program Files. Install it only if you trust the release.

Reopen Mirrovia, start webcam mode and choose **Mirrovia Camera (Windows Virtual Camera)** in your calling app. Choose a microphone separately. A Windows microphone driver is not included.

The virtual camera outputs 720p at 30 or 60 FPS. Android determines which capture modes are available to Mirrovia. A 30 FPS feed repeats frames when the receiving app requests 60 FPS.

## Updates and troubleshooting

**Check for updates** displays the result in Settings. When a newer version is available, select **Update** to open that release in your browser. Close Mirrovia before running the new installer. If you used the older portable ZIP, launch the installed copy from the Start menu.

> [!NOTE]
> Upgrading from v1.0.0? Select **Mirrovia Camera (Windows Virtual Camera)** again in your calling app if it remembers the previous Aaina Camera name.

<details>
<summary>Verify the download in PowerShell</summary>

Run this in the download folder and compare the hash with the SHA-256 file attached to the release.

~~~powershell
Get-FileHash .\Mirrovia-Setup.exe -Algorithm SHA256
~~~
</details>

<details>
<summary>Phone missing or camera busy</summary>

Unlock the phone and check for the USB authorization prompt. For Wi-Fi, confirm both devices are on the same network. If another app is using the camera, close it and select **Resume**. Try 720p at 30 FPS if a higher setting fails.
</details>

<details>
<summary>Remove Mirrovia</summary>

Close Mirrovia and any calling apps. If you installed the optional camera, follow the removal steps in **resources/camera/README.txt** first. Then open **Windows Settings → Apps → Installed apps → Mirrovia → Uninstall**. Saved videos and screenshots are stored separately.
</details>

## Privacy and support

Mirrovia contacts GitHub when you check for updates or open the developer profile. Before [reporting an issue](https://github.com/vjxkulhari/Mirrovia/issues/new/choose), remove phone serial numbers, IP addresses, pairing codes and personal paths from logs and screenshots.

## License and credits

[MIT License](LICENSE) · Copyright © 2026 Vishal Kulhari

Mirrovia uses [scrcpy](https://github.com/Genymobile/scrcpy), Android Platform Tools, Electron, Chromium, PhoneCam and Kazuhiko Arase’s QR Code Generator. Third-party components retain their own licenses. See the notices in the installation folder.

[GitHub](https://github.com/vjxkulhari) · [Portfolio](https://vjxkulhari.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/vjxkulhari/)
