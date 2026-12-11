# BAGOVI Termux Identity Manager

Customise the appearance of your Termux Bash prompt with a personal username, hostname, colour scheme and welcome screen. Designed for Termux on Android, including unrooted devices.

<p align="center">
  <strong>username@hostname:~$</strong><br>
  <sub>A personalised shell prompt — without root access</sub>
</p>

## Features

- Interactive setup: choose a prompt username and hostname.
- Coloured prompt in the form `username@hostname:working-directory$`.
- Optional `whoami` alias to display the chosen prompt username.
- Separate commands for the virtual prompt identity and the real Android app-sandbox user.
- BAGOVI welcome banner and system information.
- Android version and device model detection when `getprop` is available.
- Kernel, CPU architecture and home-storage information.
- Basic Kali/NetHunter environment detection.
- Persistent configuration loaded by interactive Bash sessions.
- Re-runnable installer for changing the identity.
- Creates a one-time backup of the existing `~/.bashrc` before modifying it.

## Compatibility and requirements

- Termux on Android.
- Bash.
- No root access required.
- No specific Android version is required.
- The installer modifies Bash configuration only; it does not configure Zsh or other shells.

This project is intended for Termux. It is not an Android system-account or hostname manager.

## Installation

Update Termux packages and install curl:

```bash
pkg update
pkg install -y curl
```

Download the installer:

```bash
curl -fL \
  https://raw.githubusercontent.com/BagoviOfficial/Termux-Customize/main/install.sh \
  -o install.sh
```

Optionally inspect the downloaded script before running it:

```bash
less install.sh
```

Run it:

```bash
chmod +x install.sh
./install.sh
```

The installer asks for:

1. A prompt username (default: the current Termux account name, where available).
2. A prompt hostname (default: `termux`).
3. Whether the interactive Bash `whoami` alias should show the virtual username.
4. Confirmation before applying changes.

After installation, open a new Termux session or reload Bash:

```bash
source ~/.bashrc
```

## Example

Choose `alex` as the username and `android` as the hostname:

```text
alex@android:~$
```

The prompt automatically shows the current working directory as you move between folders.

## Commands

| Command | Description |
| --- | --- |
| `bagovi-info` | Display device and environment information |
| `bagovi-whoami` | Print the configured prompt username |
| `bagovi-realuser` | Print the actual operating-system username |
| `ll` | List files, including hidden entries, in long format |
| `la` | List entries, including hidden files |

### About the optional `whoami` alias

The installer asks whether to make the interactive Bash alias `whoami` print the custom prompt username. This option is disabled by default to avoid confusing a visual label with the real operating-system identity.

If enabled, the alias affects only interactive Bash command lookup. Use `bagovi-realuser` to display the actual Termux account name. The `id` command continues to report the real UID and groups.

## Important: what this project does not change

Android assigns Termux an application UID and enforces it through its app sandbox. On an unrooted device, this project cannot and does not change:

- The real Linux UID or GID.
- Android's application identity or sandbox permissions.
- The device's actual network/kernel hostname.
- Ownership of files or system-level account records.

The configured username and hostname are **display labels for the Bash prompt only**. This is a cosmetic shell customisation, not a security boundary or a replacement for an operating-system account.

## Reconfigure

Run the installer again:

```bash
./install.sh
```

It reads the previously saved values and offers them as defaults. You can enter new values at the prompts.

## Uninstall

1. Open the Bash configuration:

   ```bash
   nano ~/.bashrc
   ```

2. Remove the BAGOVI startup block:

   ```bash
   # >>> BAGOVI Termux Identity Manager >>>
   [ -f "$HOME/.bagovi/identity.sh" ] && . "$HOME/.bagovi/identity.sh"
   # <<< BAGOVI Termux Identity Manager <<<
   ```

3. Remove the generated configuration:

   ```bash
   rm -rf ~/.bagovi
   ```

4. Start a new Termux session.

If you want to restore the original Bash configuration saved before installation, review the backup first and then restore it:

```bash
cp ~/.bashrc.bagovi-backup ~/.bashrc
```

Restoring that backup also discards any later changes you made to `.bashrc`, so review it before replacing your current file.

## Troubleshooting

**The prompt has not changed**

Open a new Termux session or run `source ~/.bashrc`. Confirm that Bash is the active shell.

**The system information has missing fields**

Some Android properties are unavailable in certain environments. The script reports unavailable values rather than requiring root access.

**I want the real Android username**

Run `bagovi-realuser` or `id`. The custom prompt identity does not change either result.

## Project

- Repository: https://github.com/BagoviOfficial/Termux-Customize
- Maintainer: BAGOVI TECHNOLOGIES
- Tagline: Technically Speaking, Tactical Technology

## Licence

This project is released under the MIT Licence. See [LICENSE](LICENSE).
