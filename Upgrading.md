# Upgrading

Run the newer release's installer (`install.sh` on Linux, `install.bat` or the setup wizard on Windows), or let [automatic updates](Automatic-Updates) do it. Upgrades keep `.env` and the data (`state.json`, the log).

## From 2.2.0 or older

When upgrading from 2.2.0 or older, turn on "Server Members Intent" for the bot in the Developer Portal (see [Discord Setup](Discord-Setup)) so update notices reach all server admins; without it they go to the server owners only.

## From before 2.3

**Upgrading an install from before 2.3** (where the `comicsbot` account owned the whole folder) switches to the [Linux layout](Files-and-Configuration#linux-layout). The installer:

- gives the folder and the program files to root;
- moves everything else that the bot kept in the folder (`state.json`, `discord.log*`, `bot.lock`, `update-notice.json`, `.state-*.tmp`, old `comics.json` / `*-Comics.json`, any other file that is not a program file, `.env` or `.venv`) into `data/` with its owner and mode unchanged (a name that is already taken in `data/` gets `.old`, `.old2`, ... appended);
- deletes the bot account's pip cache (`.cache`) and rebuilds `.venv` as root.

Running the installer again does nothing more.

The automatic updater runs the new release's `install.sh`, so automatic updates migrate the same way; if such an update fails, the old updater puts the old program files back but not the old layout, so install the new release by hand (`sudo ./install.sh`) in that case.

## From 1.x

The first start of 2.0 does this automatically:

- It repairs a `.env` that the old bot had corrupted. The original is kept as `.env.broken-backup`.
- It moves `comics.json`, `<server>-Comics.json` and the `COMICS-CHANNEL-*` settings into `state.json`. The old files are left in place and are no longer used.

After that, the `!` commands are gone; use the [slash commands](Commands). If they don't show up, re-invite the bot with the URL in [Discord Setup](Discord-Setup#2-invite-the-bot) (it needs the `applications.commands` scope).
