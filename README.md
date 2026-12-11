# BAGOVI Termux Identity Manager

Customise the Bash identity and welcome screen in Termux on Android, including unrooted Android 15 devices.

## Features

- Interactive custom shell username and hostname.
- Prompt in the form `username@hostname:working-directory$`.
- Optional virtual `whoami` alias for the chosen shell username.
- `bagovi-realuser` reports the actual Android app-sandbox user.
- BAGOVI welcome banner and system information.
- Android version, device model, kernel, architecture and Termux storage display.
- Basic Kali NetHunter environment detection.
- Persistent Bash configuration and a one-time `.bashrc` backup.
- Re-run the installer to change the virtual identity.

## Install

In Termux, install curl if needed:

```bash
pkg update
pkg install -y curl
curl -fsSL https://raw.githubusercontent.com/BagoviOfficial/Termux-Customize/main/install.sh -o install.sh
chmod +x install.sh
./install.sh
```

Follow the prompts for the virtual username and hostname. Restart the Termux session, or run:

```bash
source ~/.bashrc
```

## Commands

| Command | Purpose |
| --- | --- |
| `whoami` | Prints the configured virtual shell username (Bash alias) |
| `bagovi-realuser` | Prints the real Android app-sandbox username |
| `bagovi-info` | Displays system information |
| `ll` | Detailed directory listing |
| `la` | Lists hidden files |

## Important Android limitation

This project does **not** change the real Linux UID, Android application ID, kernel hostname, or Android sandbox permissions. Android assigns and controls the Termux app UID (often displayed as a name such as `u0_aNNN`). The `whoami` command is customised only within the interactive Bash shell; `id`, applications, scripts that bypass aliases, and Android continue to see the real UID. This is intentional and works without root.

## Uninstall

Remove the BAGOVI source line from `~/.bashrc`, then remove the configuration:

```bash
nano ~/.bashrc
rm -rf ~/.bagovi
```

If you want to restore the previous Bash configuration and the backup exists:

```bash
cp ~/.bashrc.bagovi-backup ~/.bashrc
```

## Licence

MIT. See [LICENSE](LICENSE).
