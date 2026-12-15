# Security Policy

## Reporting a vulnerability

Please report security problems **privately**, not in a public issue:

- on GitHub: the repository's **Security** tab → **Report a vulnerability**, or
- by email: [johnlin.developer@gmail.com](mailto:johnlin.developer@gmail.com)

Please include the FanDial version (⚙︎ → **About FanDial**), your macOS version and Mac model, and the steps to reproduce. FanDial is a one-person project, so replies are best effort; please allow time for a fix before you disclose the problem publicly.

## Supported versions

Only the latest release receives security fixes.

## How FanDial uses privileges

**The app** (`FanDial.app`) runs as the logged-in user, without special rights. It only *reads* the SMC, which macOS allows for every user.

**The helper** (`/Library/PrivilegedHelperTools/fandial-helper`) is the only privileged part. When you enter your administrator password, FanDial installs it owned by root with the setuid bit set, with group admin and mode 4750. The installer checks the staged helper signature and the SHA-256 digest embedded in the app before replacing the installed copy. By design it:

- accepts only these commands: `version`, `status`, `set`, `set-percent`, `auto` and the app’s `session` protocol;
- writes only the fan-control keys of the SMC: each fan's mode (`F{n}Md`) and target speed (`F{n}Tg`), and the switch that hands fan control between macOS and manual control (`Ftst` on Apple Silicon, `FS! ` on Intel);
- keeps every speed within the fan's own minimum and maximum;
- does not read or write files, start other programs or use the network.

### Known and accepted behavior (not vulnerabilities)

- **Other programs running under administrator accounts can invoke the helper.** File permissions restrict who may execute it. It does not authenticate the caller as FanDial. Standard accounts can use the app for monitoring only.
- Closing the app’s control pipe triggers an attempt to restore Auto. This cannot protect against failure of the helper or the SMC itself. The standalone CLI commands do not have this protection.
- **Administrators can replace or remove the helper.** Anyone with administrator rights already controls the Mac.

### What counts as a vulnerability

Anything that lets a user or program make the helper do more than described above — for example write other SMC keys, set a speed outside a fan's range, run code or access files as root, or otherwise gain privileges — is a vulnerability. Please report it.

## Removing the helper

Confirm Auto and quit FanDial before removal.

```bash
sudo rm /Library/PrivilegedHelperTools/fandial-helper
```
