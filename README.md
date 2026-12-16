<img align="right" src="docs/icon.png" width="72" alt="">

# FanDial

FanDial shows fan speeds and CPU/GPU temperatures in your Mac’s menu bar. On supported Macs, you can adjust individual fans or link them together.

[简体中文](README.zh-CN.md) · [Report an issue](https://github.com/JGLin23/FanDial/issues/new/choose)

## Download and install

[**Download FanDial 1.0.1 for macOS (.dmg)**](https://github.com/JGLin23/FanDial/releases/download/v1.0.1/FanDial-1.0.1.dmg) · [All releases](https://github.com/JGLin23/FanDial/releases)

Requires macOS 14 or later. Supports Apple Silicon and Intel. Available sensors and fan controls vary by Mac model.

1. Open `FanDial-1.0.1.dmg`. Drag **FanDial** on the left to **Applications** on the right.
2. Once the copy finishes, eject the FanDial disk image. Open **FanDial** from your Applications folder.
3. Click the fan icon at the top right of the menu bar to open the panel. FanDial runs without a main window or a Dock icon.

Monitoring works without extra software. To change fan speeds, use an administrator account and click **Install Helper**. The [helper](SECURITY.md) runs as root.

## Updates

**Upgrading from 1.0.0?** Select **Auto**, confirm all fans show **Automatic**, quit FanDial, then replace the app in **Applications** with the new version.

Starting with 1.0.1, FanDial checks GitHub for updates once a day. When a new version is available, a download arrow appears in the menu bar. Click the FanDial icon, then the update notice to open the release page. Use the gear menu to **Check for Updates…** or turn off **Automatically Check for Updates**. You choose when to download and install.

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
