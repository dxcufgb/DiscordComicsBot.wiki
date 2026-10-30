# Commands

| Command | Who | What |
|---|---|---|
| `/comics available` | everyone | All comics the bot knows about |
| `/comics subscriptions` | everyone | Comics this server is subscribed to |
| `/comics subscribe <name>` | everyone | Subscribe this server (autocompletes) |
| `/comics unsubscribe <name>` | everyone | Unsubscribe |
| `/comics help` | everyone | Help |
| `/comics-admin channel-set [channel]` | Manage Server | Post comics in this or the given channel |
| `/comics-admin channel-show` / `channel-clear` | Manage Server | Show or remove the comics channel |
| `/comics-admin add <name> <url>` | Manage Server | Add a feed to the bot and subscribe to it |
| `/comics-admin delete <name>` | bot owner | Remove a comic for all servers |
| `/comics-admin check-now` | bot owner | Check the feeds immediately |
| `/comics-admin restart` | bot owner | Restart the bot |

## Who may use what

Server admins can change who may use each command under **Server Settings → Integrations → ComicsBot**.

## Commands after an upgrade

The bot syncs these commands with Discord every time it starts, so every upgrade (by an installer or the updater) brings the new version's commands. A failed sync (Discord unreachable) is retried for a few minutes, and the log says whether the commands changed.

If the old commands still show after an upgrade, restart the Discord client (Ctrl+R on desktop, or close and reopen the app): it keeps its cached list until then.
