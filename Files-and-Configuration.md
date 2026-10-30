# Files and Configuration

## Linux layout

Root runs the program files (when installing, and the automatic updater), so the bot's own account must not be able to change them:

| Path | Owner, mode | What |
|---|---|---|
| `/opt/comicsbot/` | `root:root 755` | Program files: `ComicsBot.py`, `comicsbot/`, `start-bot.sh`, `install.sh`, `requirements.txt`, `README.md`, `VERSION`, `RELEASE_NOTES.md`, `.env.example` (all root's, not writable by group or others) |
| `/opt/comicsbot/.venv/` | `root:root` | The virtual environment, built by the installer as root; the bot only runs it |
| `/opt/comicsbot/.env` | `comicsbot:comicsbot 600` | Settings and the bot token |
| `/opt/comicsbot/data/` | `comicsbot:comicsbot 750` | Everything the bot writes: `state.json`, `discord.log` (+ rotations), `bot.lock`, `update-notice.json`, temporary files of atomic writes |

Installs from before 2.3 switch to this layout when upgraded; see [Upgrading](Upgrading#from-before-23).

## The data folder

The bot uses `<program folder>/data` when that folder exists, and otherwise writes next to its program files (as before 2.3; this is what Windows installs and runs from source do). Set `DATA_DIR` in `.env` to use another folder (relative paths are relative to the program folder); the Linux installer and updater always use `data/`.

## Settings in `.env`

| Setting | What |
|---|---|
| `DISCORD_TOKEN` | The bot token ([Discord Setup](Discord-Setup)) |
| `UPDATE_NOTIFY` | `admins` (default), `owner` or `off`; see [Update Notifications](Update-Notifications) |
| `DATA_DIR` | Optional: another data folder (see above) |

## Run from source

Copy `.env.example` to `.env`, set `DISCORD_TOKEN`, then:

| OS | Run once | Start automatically |
|---|---|---|
| Linux | `./start-bot.sh` | `./start-bot.sh install-service` (systemd), or `@reboot /path/start-bot.sh` in `crontab -e` |
| Windows | `start-bot.bat` | `start-bot.bat install` (Task Scheduler, at logon) |

The scripts need Python 3.10 or newer. They create a `.venv`, install `requirements.txt`, and restart the bot if it crashes.

Only one copy of the bot can run from a folder at a time.

To move a git checkout's settings and data into an installed copy, use the installer's `--migrate-from` / `-MigrateFrom` ([Installation](Installation#installer-tasks-on-linux-and-windows)).
