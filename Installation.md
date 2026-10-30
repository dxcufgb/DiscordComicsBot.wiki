# Installation

You need the bot token from [Discord Setup](Discord-Setup) first. Installing from a release is recommended; to run from source instead, see [Files and Configuration](Files-and-Configuration#run-from-source).

The [Releases](https://github.com/dxcufgb/DiscordComicsBot/releases) page has the files for each system. They contain only what is needed to run the bot. The installer installs Python 3.10+ if it is missing, asks for the bot token, installs the dependencies and starts the bot as a service that starts with the computer.

## Install on Linux

Any distribution with systemd:

```sh
curl -fsSL https://raw.githubusercontent.com/dxcufgb/install/main/install.sh | sudo bash -s comicsbot
```

Or download `comicsbot-linux.tar.gz` from the latest release, then:

```sh
tar xzf comicsbot-linux.tar.gz
cd comicsbot-X.Y.Z
sudo ./install.sh
```

### Installer options

| Option | Meaning |
|---|---|
| (none) | install or upgrade in place, interactive (asks for what it needs) |
| `--yes`, `-y` | non-interactive: no questions; missing required settings → clear error |
| `--auto-update` / `--no-auto-update` | turn automatic updates on / off as part of this install |
| `--enable-auto-update` / `--disable-auto-update` | turn them on / off on an existing install, nothing else |
| `--check-update` | only check: exit 0 = up to date, 10 = newer release available, other = error |
| `--update-now` | install the latest release now (same path as the daily updater) |
| `--uninstall` [`--purge`] | remove (keep / also delete settings and data) |
| `--help` | usage listing exactly these first, then the ComicsBot options below |

ComicsBot options:

| Option | Meaning |
|---|---|
| `--dir DIR` | install location, default `/opt/comicsbot` |
| `--token TOKEN` (or `DISCORD_TOKEN`) | give the token without a prompt |
| `--migrate-from DIR` | bring settings and data from an older install or git checkout |
| `PYTHON=/path/to/python3.x` | use this Python (see below) |

See also the [Linux and Windows table](#installer-tasks-on-linux-and-windows) below. Automatic updates need no GitHub token (see [Automatic Updates](Automatic-Updates)).

### After installing on Linux

The bot is installed in `/opt/comicsbot` and runs as the system user `comicsbot`. The [Linux layout](Files-and-Configuration#linux-layout) shows who owns what.

Distributions older than Debian 12 / Ubuntu 22.04 ship a Python older than 3.10; upgrade the system, or install a newer Python yourself and run `sudo PYTHON=/path/to/python3.x ./install.sh`.

Manage it with `systemctl status|restart|stop comicsbot`; logs are in `journalctl -u comicsbot` and `/opt/comicsbot/data/discord.log`.

## Install on Windows

Run `comicsbot-setup.exe` (or `ComicsBot-X.Y.Z-setup.exe`, the same file). The wizard asks for the bot token and installs everything.

- Run it as administrator to get the option to start the bot when Windows starts, even if nobody logs in.
- The Start menu gets *Restart ComicsBot*, *ComicsBot log* and *ComicsBot settings (.env)* shortcuts.
- The bot can be removed from *Settings → Apps*, which asks whether to keep the token and data.
- The setup is not code-signed, so SmartScreen may ask you to confirm (*More info → Run anyway*).

Unattended: set `DISCORD_TOKEN` and run `comicsbot-setup.exe /VERYSILENT [/TASKS=startatboot]`. Add `autoupdate` to `/TASKS` for [automatic updates](Automatic-Updates).

### Without the setup wizard

Prefer no installer? Extract `comicsbot-windows.zip` and double-click `install.bat` instead; it installs the same way (`install.bat -AtStartup` as administrator to start at boot) and is managed with `install.bat -Restart`, `-Stop` or `-Uninstall`.

Both install into `%LOCALAPPDATA%\ComicsBot` and can upgrade each other.

## Installer tasks on Linux and Windows

| | Linux | Windows |
|---|---|---|
| Upgrade | Run the newer release's `install.sh` | Run the newer release's `install.bat` |
| Bring settings and data from an older install or git checkout | `--migrate-from /path/to/old` | `-MigrateFrom C:\path\to\old` |
| Install somewhere else | `--dir /srv/comicsbot` | `-InstallDir D:\ComicsBot` |
| Give the token without a prompt | `--token TOKEN` | `-Token TOKEN` |
| Uninstall (keeps `.env` and data) | `--uninstall` | `-Uninstall` |
| Uninstall everything | `--uninstall --purge` | `-Uninstall -Purge` |

Upgrades keep `.env` and the data (`state.json`, the log). See [Upgrading](Upgrading) for what changes when you upgrade from an older version.

## After installing

In Discord: `/comics-admin channel-set [channel]` posts comics in this or the given channel; `/comics subscribe <name>` subscribes this server to a comic; `/comics-admin add <name> <url>` adds a feed to the bot and subscribes to it. See [Commands](Commands).
