<img align="right" src="docs/icon.png" width="72" alt="">

# FanDial

[![Latest release](https://img.shields.io/github/v/release/JGLin23/FanDial?style=flat&color=0969da)](https://github.com/JGLin23/FanDial/releases/latest)
[![Release downloads](https://img.shields.io/github/downloads/JGLin23/FanDial/total?style=flat&color=0969da)](https://github.com/JGLin23/FanDial/releases)
[![GitHub stars](https://img.shields.io/github/stars/JGLin23/FanDial?style=flat&color=0969da)](https://github.com/JGLin23/FanDial/stargazers)

FanDial is a macOS menu bar app that shows fan speeds and CPU and GPU temperatures. On supported Macs, you can adjust each fan separately or link them together.

[**Download FanDial 1.0.3 (.dmg)**](https://github.com/JGLin23/FanDial/releases/download/v1.0.3/FanDial-1.0.3.dmg) · [Official Website](https://fandial.pages.dev/) · [All releases](https://github.com/JGLin23/FanDial/releases) · [简体中文](README.zh-CN.md) · [Report an issue](https://github.com/JGLin23/FanDial/issues/new/choose)

macOS 14 or later · Apple Silicon and Intel · [Free for non-commercial use](LICENSE)

<p align="center">
  <img src="docs/panel-en.png" width="320" alt="FanDial in Auto mode with two linked fans, sample RPM readings and CPU and GPU temperatures">
</p>

## Install

FanDial 1.0.3 and its disk image are signed with a Developer ID certificate and notarized by Apple. Available sensors and fan controls vary by Mac model.

**Already on 1.0.2?** Click the fan icon in the menu bar, choose **Check for Updates…** in the gear menu, then **Update to 1.0.3 and restart**. Only FanDial restarts.

1. For a new installation or a manual upgrade from 1.0.0 or 1.0.1, download the DMG above. If FanDial is running, select **Auto**, confirm all fans show **Automatic**, then quit FanDial.
2. Open `FanDial-1.0.3.dmg` and drag FanDial to **Applications**. Choose **Replace** if prompted.
3. Eject the disk image and open FanDial from Applications. Click the fan icon in the menu bar to open the panel. FanDial runs without a main window or a Dock icon.

Monitoring works without extra software. For fan control, click **Install Helper** or **Update Helper** and approve the macOS prompt as an administrator. Version 1.0.3 includes a new [helper](SECURITY.md) that runs as root.

## Updates

Starting with 1.0.2, FanDial can download and verify the update, install it and restart. Before replacing the app, it returns fans it controls to Auto. Manual speeds stay off after restart. If the update fails, use the manual steps above.

FanDial checks daily by default. Version 1.0.3 retries a failed check after an hour or on wake. Automatic checks never start an installation. Use the gear menu to check now, turn off automatic checks or open the project on GitHub.

## Fan controls

- **Auto** lets macOS control cooling. Choose **Low**, **Medium**, **High** or **Max** to set a manual speed.
- Hover over a fan and scroll or press **↑ / ↓** to fine-tune its speed. Hold **Shift** with the arrow keys for larger steps.
- Click the **chain icon** between fans to link or unlink them.

> A fixed speed can be too low as your Mac heats up. Use only one fan control app at a time. When you’re done, select **Auto** and confirm each fan shows **Automatic**. [Read the safety notes](DISCLAIMER.md).

## Uninstall

Confirm **Auto**, quit FanDial and move the app to the Trash. If you installed the helper, remove it separately in Terminal.

```sh
sudo rm /Library/PrivilegedHelperTools/fandial-helper
```

---

Fan monitoring and control work offline. Your settings stay on your Mac. It’s free for [non-commercial use](LICENSE). For commercial licensing, [contact John L](mailto:johnlin.developer@gmail.com).

[Privacy](PRIVACY.md) · [Security](SECURITY.md) · [Feedback](CONTRIBUTING.md) · [Notices](NOTICE)
