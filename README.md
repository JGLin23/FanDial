<img align="right" src="docs/icon.png" width="72" alt="">

# FanDial

FanDial shows fan speeds and CPU/GPU temperatures in your Mac’s menu bar. On supported Macs, you can adjust individual fans or link them together.

[简体中文](README.zh-CN.md) · [Report an issue](https://github.com/JGLin23/FanDial/issues/new/choose)

## Download and install

[**Download FanDial 1.0.2 for macOS (.dmg)**](https://github.com/JGLin23/FanDial/releases/download/v1.0.2/FanDial-1.0.2.dmg) · [All releases](https://github.com/JGLin23/FanDial/releases)

Requires macOS 14 or later. Supports Apple Silicon and Intel. Available sensors and fan controls vary by Mac model.

1. Open `FanDial-1.0.2.dmg` and double-click **Install FanDial**.
2. Choose **Install and Open**. If an older version is running, choose **Quit and Update**. FanDial opens automatically when installation finishes. You can then eject the disk image.
3. Click the fan icon at the top right of the menu bar to open the panel. FanDial runs without a main window or a Dock icon.

Monitoring works without extra software. To change fan speeds, use an administrator account and click **Install Helper**. The [helper](SECURITY.md) runs as root.

## Updates

To upgrade from 1.0.0 or 1.0.1, download the DMG and run **Install FanDial**. If FanDial is running, the installer asks it to quit normally, then checks that the fans are back on Auto before replacing the app. If you already have 1.0.2, no reinstall is needed.

Starting with 1.0.2, click **Update to … and restart** in the menu bar panel. FanDial downloads the DMG from GitHub, verifies it, returns fans it controls to Auto, installs the new version and restarts. Manual speeds are not reapplied. You can cancel during the download. If your Applications folder is read-only or the update cannot be verified, use the manual download link.

By default FanDial checks for updates once a day. In the gear menu, you can check immediately, turn off automatic checks or open **FanDial on GitHub** to leave feedback or star the project. An automatic check never starts an installation.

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

Fan monitoring and control work offline. Your settings stay on your Mac. It’s free for [non-commercial use](LICENSE). For commercial licensing, [contact John Lin](mailto:johnlin.developer@gmail.com).

[Privacy](PRIVACY.md) · [Security](SECURITY.md) · [Feedback](CONTRIBUTING.md) · [Notices](NOTICE)
