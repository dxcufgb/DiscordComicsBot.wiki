# DiscordComicsBot

A Discord bot that watches RSS/Atom feeds of web comics and posts new strips to a channel.

| | |
| --- | --- |
| **Runs on** | Linux (any distribution with systemd) or Windows (setup wizard or `install.bat`) |
| **Needs** | a Discord application with a bot token |
| **Python** | 3.10 or newer (the installers bring it if it is missing) |
| **Latest release** | [Releases](https://github.com/dxcufgb/DiscordComicsBot/releases/latest) |

## Start here

1. [Discord Setup](Discord-Setup): create the application, copy the token and invite the bot.
2. [Installation](Installation): one command on Linux, a setup wizard on Windows.
3. In Discord: `/comics-admin channel-set [channel]` posts comics in this or the given channel; `/comics subscribe <name>` subscribes this server to a comic; `/comics-admin add <name> <url>` adds a feed to the bot and subscribes to it.
4. [Commands](Commands): everything the bot can do, and who may use what.

## Keeping it running

- [Automatic Updates](Automatic-Updates): opt-in daily updates with checksum check and rollback.
- [Update Notifications](Update-Notifications): the DM server admins get after an update.
- [Files and Configuration](Files-and-Configuration): the Linux layout, `.env`, the data folder, and running from source.
- [Upgrading](Upgrading): from 1.x, from before 2.3, and from 2.2.0 or older.

## Help

See [Troubleshooting](Troubleshooting), then [open an issue](https://github.com/dxcufgb/DiscordComicsBot/issues).
