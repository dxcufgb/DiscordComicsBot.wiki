# Update Notifications

When the bot starts on a newer version than it ran before (after an automatic or a manual upgrade), it sends one DM per person to the admins of the servers it is in: "ComicsBot updated to vX.Y.Z" with the release's changes and the servers it applies to.

## Where the changes come from

- After an [automatic update](Automatic-Updates): from the GitHub release. The release's "Install" section is left out.
- After a manual upgrade only the bundled `RELEASE_NOTES.md` is available, which holds just the install steps, so the DM shows the version and a link to the release.

## When it is sent

Each version is announced once; a fresh install only records its version.

Admins who have DMs from server members turned off are skipped (logged, not retried).

## Who gets it

Set in `.env`:

| Setting | Default | Meaning |
|---|---|---|
| `UPDATE_NOTIFY` | `admins` | `admins`: server owners and members with the Administrator permission; `owner`: owners only; `off`: no DMs |

Finding the Administrator members uses the **Server Members Intent**, which must be enabled in the Developer Portal (see [Discord Setup](Discord-Setup)). If it is not, Discord refuses it; the bot then logs a warning (`Discord refused the Server Members intent ...`), starts again without it and sends the notices to the server owners only, as with `owner`. `owner` and `off` do not request it.
