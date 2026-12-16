# Disclaimer

**By using FanDial you confirm that you have read and agree to the following. If you do not agree, do not install or use it.**

## 1. No warranty — use at your own risk

FanDial is offered free of charge for non-commercial use and is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and noninfringement (see [LICENSE](LICENSE)).

## 2. Personal, non-commercial use only

FanDial is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). You may use, study and modify it only for personal and other non-commercial purposes. Any commercial use — including selling, charging for, bundling or otherwise commercially exploiting FanDial or any modified or derived version of it — is prohibited without a separate written license from the author. To ask about one, write to [johnlin.developer@gmail.com](mailto:johnlin.developer@gmail.com).

## 3. Risks of manual fan control

FanDial writes fan settings directly to the Mac's System Management Controller (SMC). In manual mode, macOS no longer adjusts these fans to the temperature on its own.

- Setting the fans too low can cause overheating and thermal throttling, and over time may shorten the life of components.
- Running the fans fast for long periods increases noise and fan wear.
- FanDial keeps every fan within its own minimum–maximum speed and attempts to hand the fans back to the system when it quits. If the app crashes, is force-quit or the system misbehaves, the fans may stay at the last manual speed: reopen FanDial and choose "Auto", or run `/Library/PrivilegedHelperTools/fandial-helper auto`.
- Fan control support differs between Mac models and macOS versions; FanDial is not guaranteed to work, or to work correctly, on your machine.
- Running another fan-control app at the same time (e.g. Macs Fan Control, TG Pro) may cause conflicts.

**In no event shall the authors or contributors be liable for any loss arising from the use of, or inability to use, this software, including but not limited to hardware damage, data loss, system instability, or any resulting repair or warranty issues.**

## 4. Administrator rights and the helper tool

Changing fan speeds requires root. The first time you use manual mode, FanDial asks for an administrator password to install a helper tool at `/Library/PrivilegedHelperTools/fandial-helper` that runs as root (setuid).

- The helper only accepts commands to read the fan status, set fan speeds and restore automatic control. Speeds are clamped to each fan's reported range; it cannot write any other SMC setting.
- Once installed, **any administrator or program running under an administrator account** on this Mac can use it to change fan speeds (limited to the commands above). If several people use this Mac, or you do not want this, do not install it.
- Deleting FanDial.app does not remove the helper. See [README](README.md#uninstall) for how to uninstall.

## 5. Privacy

Fan speeds, temperatures and preferences stay on your Mac. From version 1.0.1, FanDial contacts GitHub to check for new releases once a day by default or when you request a check. GitHub receives standard connection information such as your IP address. You can turn off automatic checks in the gear menu. From 1.0.2, clicking the update button downloads the installer from GitHub and restarts FanDial after verification. Fans controlled by FanDial return to automatic mode before replacement. The helper never uses the network.

## 6. Trademarks

Apple, Mac, macOS, MacBook and Apple Silicon are trademarks of Apple Inc., registered in the U.S. and other countries and regions. FanDial is an independent third-party project and is not affiliated with, endorsed or sponsored by Apple Inc.
