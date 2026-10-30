# Automatic Updates

Off by default. When turned on, the bot checks once a day for a newer release on GitHub and installs it the same way a manual upgrade does (the release's own installer), so `.env`, `state.json`, the logs and their permissions are kept.

## Turning it on and off

| | Linux | Windows |
|---|---|---|
| Turn on (off) while installing | `sudo ./install.sh --auto-update` (`--no-auto-update`; an interactive first install also asks) | Check *Install new ComicsBot releases automatically* in the setup, or `install.bat -EnableAutoUpdate` |
| Turn on later | `sudo /opt/comicsbot/install.sh --enable-auto-update` | `install.bat -EnableAutoUpdate` in the install folder |
| Turn off (also deletes a stored token) | `sudo /opt/comicsbot/install.sh --disable-auto-update` | `install.bat -DisableAutoUpdate` |
| Check only (exit 0 = up to date, 10 = newer release available) | `sudo /opt/comicsbot/install.sh --check-update` | `install.bat -CheckUpdate` |
| Update now | `sudo /opt/comicsbot/install.sh --update-now` | `install.bat -UpdateNow` |
| Schedule | systemd timer `comicsbot-update.timer`, daily with up to 6 h random delay, runs missed checks after boot | Scheduled task `ComicsBot-Update`, daily between 04:00 and 08:00, or as soon as possible after that |
| Runs as | root (it runs `install.sh`), in a hardened systemd service | the same Windows account as the bot (at logon, or without logon when the bot starts at boot) |
| Optional token stored in | `/etc/comicsbot/github-token` (root, mode 600) | `%LOCALAPPDATA%\ComicsBot\updater\github-token` (readable only by your account, like `.env`) |
| Log | `journalctl -u comicsbot-update` | `%LOCALAPPDATA%\ComicsBot\updater\update.log` |

Upgrading (manually, or by the updater) keeps the choice; uninstalling removes the timer or task, the updater and a stored token.

Unattended Windows setup: add `autoupdate` to `/TASKS`. A setup run as administrator with *start at boot* sets up the update task to run without a logon too; that needs administrator rights, also for `install.bat -EnableAutoUpdate` later.

Automatic updates work from the first release that includes the updater; install that one by hand.

## How it works

The updater (`comicsbot/updater.py`, Python standard library only) asks `https://api.github.com/repos/dxcufgb/DiscordComicsBot/releases/latest` for the latest published release (drafts and pre-releases are ignored) and does nothing unless its version is newer than the installed one. Otherwise it:

1. downloads this system's archive (`comicsbot-X.Y.Z-linux.tar.gz` or `-windows.zip`, name compared ignoring case; for now it is `ComicsBot-X.Y.Z-...`, see [Release file names](#release-file-names) below);
2. checks it against the release's `SHA256SUMS.txt`;
3. extracts it into a new temporary folder and runs its installer.

A latest release without these files (published by hand and its files not attached yet, or one that only has the old names) is reported in the log and left alone; the next run looks again.

Only one update runs at a time; downloads are HTTPS only, with timeouts and size limits.

### If the update fails

If the installer fails (for example the new version does not log in to Discord within 30-45 seconds), the previous program files are put back and, if the bot was running before, the old version is restarted and checked again 15 seconds later.

If that rollback fails too (the files cannot be put back, or the old version does not start), the updater:

- logs `ROLLBACK FAILED: ...` with the steps to recover by hand;
- keeps the backup of the previous version (`/var/backups/comicsbot-update/ComicsBot-<old version>-*` on Linux, `%LOCALAPPDATA%\ComicsBot\updater\backups\...` on Windows; the message names it);
- exits with code 3.

### On Linux

The updater runs from a root-owned copy in `/usr/local/lib/comicsbot-updater`, runs the new release's `install.sh` from its own extracted copy and writes `update-notice.json` into `data/`. The updater also backs up and restores `.venv` on Linux.

Because it runs as root, turning automatic updates on (and every updater run) refuses:

- an install folder (resolved through links), program file, `.venv` file or parent folder that an account other than root could change;
- a Python interpreter (the given path, the file it leads to, or their folders) that one could change.

Install into a folder only root can write, such as the default `/opt/comicsbot`, with a system-wide Python. See the [Linux layout](Files-and-Configuration#linux-layout).

## GitHub token

**No GitHub token needed.** The repository is public, so the updater checks and downloads releases without one. GitHub allows 60 unauthenticated API requests per hour per IP address; a check uses one, an update three. If that limit is used up (for example by other programs behind the same address), the run logs "GitHub's API rate limit is used up" and the next one tries again.

A token is optional. It is only needed when the releases come from a private repository (a private fork, with its own `REPO` in `comicsbot/updater.py`: a fine-grained token with **Contents: Read-only** on it), and it raises the limit to 5,000 requests per hour.

- The installers never ask for one; they use one given in the `COMICSBOT_GITHUB_TOKEN` environment variable (on Linux also `INSTALL_GITHUB_TOKEN`, which the one-line installer sets when it was given a token: used as is with `--yes`, after asking otherwise), and the setup wizard has an optional field for it.
- It is never passed on the command line, stored apart from the bot's `.env`, sent only to `api.github.com` (the actual download is a redirect to GitHub's storage, which is fetched without it) and never logged.
- Installs from when the repository was private keep their stored token and keep working; if GitHub refuses it (expired), the updater logs a warning and checks without it.
- To stop using a stored token, delete the token file (see the table above: *Optional token stored in*).

## Release file names

Releases up to 2.3.2 named their files `ComicsBot-X.Y.Z-linux.tar.gz`, `-windows.zip`, `-setup.exe` and `SHA256SUMS`, and their updaters need exactly those names and the top folder `ComicsBot-X.Y.Z/`. GitHub treats file names that differ only in case as the same, so a release cannot carry both `comicsbot-X.Y.Z-*` and `ComicsBot-X.Y.Z-*`: for now the versioned files keep the old case (see `LEGACY_ASSETS` in `scripts/build_release.py`).

An installation on 2.3.2 updates to the next release, whose installer puts in the new updater; that one finds the versioned files ignoring case and accepts the top folder `comicsbot-X.Y.Z/` or `ComicsBot-X.Y.Z/`, so a later release can switch to lowercase names without breaking it.
