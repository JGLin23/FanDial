# Privacy Policy

Updated 16 December 2026

FanDial is a macOS menu bar app by John Lin. This policy covers the app and its optional helper, `fandial-helper`.

## Fan readings

FanDial reads fan speeds and temperatures from your Mac’s System Management Controller (SMC). These readings stay on your Mac while FanDial runs. The app does not save or upload them. Fan monitoring and control work offline. The helper never uses the network.

## Update checks

Starting with version 1.0.1, FanDial checks for updates once a day by default while the app is running. You can turn off **Automatically Check for Updates** in the gear menu. **Check for Updates…** still lets you request a single check.

FanDial requests the [latest public release](https://api.github.com/repos/JGLin23/FanDial/releases/latest) from GitHub over HTTPS. GitHub receives your IP address and standard request information, including a user agent identifying FanDial. The request includes no fan readings, preferences, account credentials or unique device identifier. FanDial compares versions on your Mac.

An available update appears in the menu bar and in the FanDial panel. If you follow the link, your browser opens GitHub. You decide whether to download and install the update. GitHub handles requests and downloads under its [privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

FanDial has no analytics, advertising, accounts, tracking or automatic crash reporting. Version 1.0.0 made no update requests.

## Local storage

- macOS preferences store your display and speed settings, fan linking, automatic update preference, last check time and the last stable version found during automatic checking.
- If you enable **Launch at Login**, macOS keeps that setting in its login items list.
- If installed, the helper lives at `/Library/PrivilegedHelperTools/fandial-helper`. It stores no data.

See the [uninstall guide](README.md#uninstall) to remove the app and helper. macOS may retain the app’s preferences after removal.

## Contact

[Email John Lin](mailto:johnlin.developer@gmail.com) with questions about this policy.
