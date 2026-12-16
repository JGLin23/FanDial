<img align="right" src="docs/icon.png" width="72" alt="">

# FanDial

在 Mac 菜单栏查看风扇转速和 CPU、GPU 温度。如果机型支持，还可以单独或同步调节风扇转速。

[English](README.md) · [反馈问题](https://github.com/JGLin23/FanDial/issues/new/choose)

## 下载与安装

[**下载 FanDial 1.0.2（DMG）**](https://github.com/JGLin23/FanDial/releases/download/v1.0.2/FanDial-1.0.2.dmg) · [全部版本](https://github.com/JGLin23/FanDial/releases)

需要 macOS 14 或更高版本，支持 Apple 芯片和 Intel。温度传感器和风扇控制功能因机型而异。

1. 打开 `FanDial-1.0.2.dmg`，双击「安装 FanDial」（Install FanDial）。
2. 选择「安装并打开」。如果旧版正在运行，选择「退出并更新」。安装完成后 FanDial 会自动打开，这时可以推出磁盘映像。
3. 点击屏幕右上方菜单栏的风扇图标打开面板。FanDial 启动时不会弹出主窗口，也不会在程序坞中常驻。

查看温度和转速无需额外安装。如需调速，请使用管理员账户点击「安装辅助程序」并授权。[辅助程序](SECURITY.md)以 root 权限运行。

## 更新

从 1.0.0 或 1.0.1 升级时，请下载 DMG 并双击「安装 FanDial」。如果旧版正在运行，安装器会请求它正常退出，确认风扇已恢复自动后再替换应用。已经安装 1.0.2 的用户无需重装。

从 1.0.2 起，发现新版本后，点一下面板里的「更新至 … 并重启」。FanDial 会从 GitHub 下载并验证 DMG，将它正在控制的风扇切回自动，然后安装新版并重启。重启后不会恢复此前的手动转速。下载时可以取消。如果没有写入权限，或更新无法通过验证，可通过「手动下载」查看发布页。

默认每天检查一次更新。齿轮菜单里可以立即检查或关闭自动检查，还可以通过「FanDial 的 GitHub 主页」反馈问题或给项目点 Star。自动检查不会触发安装。

## 调节风扇

- 选择「自动」可让 macOS 管理散热。选择「低速」「中速」「高速」或「全速」即可手动调速。
- 将指针移到风扇上，滚动鼠标滚轮或按 **↑ / ↓** 微调转速。按住 **Shift** 再按方向键可加大调整幅度。
- 点击风扇之间的**链条图标**，可切换同步调速和单独调速。

> Mac 温度升高时，固定转速可能无法满足散热需求。请勿同时使用多个调速工具。结束手动调速后，切回「自动」，并确认每个风扇都显示「自动调节」。[查看安全说明](DISCLAIMER.md)

## 卸载

确认已恢复自动调节后，退出 FanDial，将应用移到废纸篓。如果安装过辅助程序，还需在「终端」中单独移除。

```sh
sudo rm /Library/PrivilegedHelperTools/fandial-helper
```

---

风扇监测和控制可以离线使用，设置保存在本机。[非商业用途免费](LICENSE)。如需商业授权，请[联系 John Lin](mailto:johnlin.developer@gmail.com)。

[隐私政策](PRIVACY.md) · [安全说明](SECURITY.md) · [反馈指南](CONTRIBUTING.md) · [版权声明](NOTICE)
