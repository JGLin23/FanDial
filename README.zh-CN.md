<img align="right" src="docs/icon.png" width="72" alt="">

# FanDial

[![最新版本](https://img.shields.io/github/v/release/JGLin23/FanDial?style=flat&color=0969da)](https://github.com/JGLin23/FanDial/releases/latest)
[![安装包下载次数](https://img.shields.io/github/downloads/JGLin23/FanDial/total?style=flat&color=0969da)](https://github.com/JGLin23/FanDial/releases)
[![GitHub 星标](https://img.shields.io/github/stars/JGLin23/FanDial?style=flat&color=0969da)](https://github.com/JGLin23/FanDial/stargazers)

FanDial 是一款 macOS 菜单栏应用，可以查看风扇转速和 CPU、GPU 温度。在支持调速的 Mac 上，你可以单独调节每台风扇，也可以让它们同步调速。

[**下载 FanDial 1.0.3（DMG）**](https://github.com/JGLin23/FanDial/releases/download/v1.0.3/FanDial-1.0.3.dmg) · [官方网站（英文）](https://fandial.pages.dev/) · [全部版本](https://github.com/JGLin23/FanDial/releases) · [English](README.md) · [反馈问题](https://github.com/JGLin23/FanDial/issues/new/choose)

macOS 14 或更高版本 · 支持 Apple 芯片和 Intel · [非商业用途免费](LICENSE)

<p align="center">
  <img src="docs/panel-zh-Hans.png" width="320" alt="FanDial 自动模式下的双风扇面板，显示示例转速和 CPU、GPU 温度">
</p>

## 安装

FanDial 1.0.3 应用和 DMG 安装包均已使用 Developer ID 证书签名，并通过 Apple 公证。可用的传感器和调速功能因机型而异。

**已安装 1.0.2？** 点击菜单栏风扇图标，选择齿轮菜单里的「检查更新…」，再点「更新至 1.0.3 并重启」。无需重启 Mac。

1. 首次安装或从 1.0.0、1.0.1 手动升级时，请下载上方 DMG。若旧版正在运行，先切回「自动」，确认所有风扇均为自动调节，再退出 FanDial。
2. 打开 `FanDial-1.0.3.dmg`，将 FanDial 拖到「应用程序」。升级时请选择「替换」。
3. 推出磁盘映像，从「应用程序」打开 FanDial。点击屏幕右上方的风扇图标打开面板。FanDial 不会弹出主窗口，也不会在程序坞中常驻。

查看温度和转速无需额外安装。如需调速，请点击「安装辅助程序」或「更新辅助程序」，并在 macOS 弹窗中授权。1.0.3 使用新版[辅助程序](SECURITY.md)，以 root 权限运行。

## 更新

从 1.0.2 起，FanDial 支持在应用内下载、验证、安装更新并重启应用。替换前会把它控制的风扇交回系统，重启后不会重新应用手动转速。如果更新无法完成，请按上面的步骤手动安装。

默认每天检查一次更新。1.0.3 检查失败后会在一小时后或唤醒时重试。自动检查不会触发安装。可在齿轮菜单中立即检查、关闭自动检查或打开 GitHub 主页。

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

风扇监测和控制可以离线使用，设置保存在本机。[非商业用途免费](LICENSE)。如需商业授权，请[联系 John L](mailto:johnlin.developer@gmail.com)。

[隐私政策](PRIVACY.md) · [安全说明](SECURITY.md) · [反馈指南](CONTRIBUTING.md) · [版权声明](NOTICE)
