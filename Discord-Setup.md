# Discord Setup

## 1. Create the application

1. Create an application at <https://discord.com/developers/applications>. Under **Bot**, reset and copy the token.
2. Under Bot → Privileged Gateway Intents, also turn on **"Server Members Intent"** and save.

The bot uses the Server Members Intent to find the server admins it sends [update notices](Update-Notifications) to. Without it the bot still runs: Discord refuses the intent, the bot logs one warning and starts again without it, and update notices then go to server owners only. It is not requested when `UPDATE_NOTIFY` is `owner` or `off` (set `owner` to silence the warning).

## 2. Invite the bot

Invite the bot with this URL, replacing `CLIENT_ID` with your application ID:

```
https://discord.com/oauth2/authorize?client_id=CLIENT_ID&scope=bot+applications.commands&permissions=19456
```

The permissions are View Channel, Send Messages, Embed Links. The `applications.commands` scope is what makes the slash commands show up.

## 3. Install it

Install it from a release (see [Installation](Installation)), or run it from source (see [Files and Configuration](Files-and-Configuration#run-from-source)). The installers ask for the bot token; from source you put it in `.env` as `DISCORD_TOKEN`.
