<img align="right" src="docs/icon.png" width="72" alt="">

# FanDial

FanDial shows fan speeds and CPU/GPU temperatures in your Mac’s menu bar. On supported Macs, you can adjust individual fans or link them together.

[简体中文](README.zh-CN.md) · [Report an issue](https://github.com/JGLin23/FanDial/issues/new/choose)

## Download and install

The first public release is in testing. Once it’s available, download `FanDial-<version>.zip` from [GitHub Releases](https://github.com/JGLin23/FanDial/releases). The **Source code** archives don’t contain the app.

Requires macOS 14 or later. The app is built for Apple Silicon and Intel. Available sensors and fan controls vary by Mac model.

1. Unzip the download, move **FanDial** to **Applications**, then open it.
2. Click the fan icon in the menu bar. You can check temperatures and fan speeds without installing anything else.
3. To change fan speeds, sign in with an administrator account and click **Install Helper**. The [helper](SECURITY.md) runs as root.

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

FanDial works offline and keeps your settings on your Mac. It’s free for [non-commercial use](LICENSE). For commercial licensing, [contact John Lin](mailto:johnlin.developer@gmail.com).

[Privacy](PRIVACY.md) · [Security](SECURITY.md) · [Feedback](CONTRIBUTING.md) · [Notices](NOTICE)
