# Troubleshooting

## The slash commands don't show up after upgrading from 1.x

The old `!` commands are gone. If the slash commands don't show up, re-invite the bot with the URL in [Discord Setup](Discord-Setup#2-invite-the-bot) (it needs the `applications.commands` scope). See [Upgrading](Upgrading#from-1x).

## The old commands still show after an upgrade

The bot syncs its commands at every start, retries a failed sync for a few minutes, and the log says whether the commands changed. Restart the Discord client (Ctrl+R on desktop, or close and reopen the app): it keeps its cached list until then.

## The Linux distribution's Python is older than 3.10

Distributions older than Debian 12 / Ubuntu 22.04 ship a Python older than 3.10; upgrade the system, or install a newer Python yourself and run `sudo PYTHON=/path/to/python3.x ./install.sh`.

## SmartScreen warns about the setup (Windows)

The setup is not code-signed, so SmartScreen may ask you to confirm (*More info → Run anyway*).

## Update notices only go to server owners

The log shows `Discord refused the Server Members intent ...`. Turn on "Server Members Intent" in the Developer Portal (see [Discord Setup](Discord-Setup)), or set `UPDATE_NOTIFY` to `owner` to silence the warning. See [Update Notifications](Update-Notifications).

## The updater logs "GitHub's API rate limit is used up"

The limit is 60 unauthenticated requests per hour per IP address, shared with other programs behind the same address. The next run tries again. See [Automatic Updates](Automatic-Updates#github-token).

## The updater logs `ROLLBACK FAILED: ...`

Follow the steps in the message to recover by hand. The backup of the previous version is kept (the message names it). See [Automatic Updates](Automatic-Updates#if-the-update-fails).

## An automatic update from before 2.3 failed

The old updater puts the old program files back but not the old layout, so install the new release by hand (`sudo ./install.sh`). See [Upgrading](Upgrading#from-before-23).
