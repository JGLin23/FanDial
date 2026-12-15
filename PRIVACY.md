# Privacy Policy

Last updated: 2026-12-15

This policy covers FanDial, a macOS menu bar app by John Lin, including its helper tool `fandial-helper`.

## Summary

FanDial does not collect, sell or share any personal data, and it does not connect to the internet.

## What FanDial reads

FanDial reads fan speeds and temperature sensors from your Mac's System Management Controller (SMC), to show them and to control the fans. These readings are used only on your Mac while the app runs. They are not saved and never leave your Mac.

## What FanDial stores

- **Settings**, in your macOS preferences (`~/Library/Preferences/com.johnlin.FanDial.plist`): what the menu bar shows, the last fan speed you chose, and whether the fans are linked.
- **Launch at login**: if you turn on **Launch at Login**, macOS keeps that in its own login items list (System Settings → General → Login Items).
- **The helper tool**, if you install it: `/Library/PrivilegedHelperTools/fandial-helper`. It stores no data.

Uninstalling FanDial (see the [README](README.md#uninstall)) and deleting the preferences file removes everything FanDial stored.

## What FanDial does not do

- No network connections: no analytics, crash reporting, advertising, tracking, accounts or update checks.
- No access to your files, contacts, photos, location, camera, microphone or other personal information.
- Links you choose to open, such as the license link in **About FanDial**, open in your web browser; FanDial itself sends nothing.

## Where you download FanDial

The site or package manager you download FanDial from (for example GitHub or Homebrew) may collect data under its own privacy policy. That is outside FanDial.

## Changes

If a future version adds anything that uses the network — for example update checks or crash reports — this policy will be updated before that version is released, and the change will be described here.

## Contact

Questions about this policy: [johnlin.developer@gmail.com](mailto:johnlin.developer@gmail.com)
