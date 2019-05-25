
# Commands

In Discord, type `?help` do get a full list of commands and `?help command-name` to get more detailed help for each command.

## Configuration Variables (Config Vars)

These are currently all the valid configuration variables you can change with the `config set` command.

| Name                | Description                                                |
|---------------------|------------------------------------------------------------|
| prefix              | The prefix of the bot (defaults to `?`).                   |
| mention             | The message at the start of each thread.                   |
| twitch_url          | The twitch URL when activity_type is set to 1 (streaming). |                    
| disable_autoupdates | Set to "true" or "yes" will disables automated updates.    |
| log_channel_id      | Set the channel where bot logs will be sent.               |
| main_category_id    | Set the category where new threads spawn.                  |
| sent_emoji          | Changes the sent emoji (defaults to ✅).                   |
| blocked_emoji       | Changes the blocked emoji (defaults to 🚫).                |
| mod_tag             | The footer text in the mod reply embed (defaults to your highest role name). |
| mod_color           | The color of the mod reply embed in hexadecimal format or accepted color name (defaults to green - `2ecc71`). |
| recipient_color     | The color of the recipient's message embed in hexadecimal format or accepted color name (defaults to gold - `f1c40f`). |
| main_color          | The general color of Modmail in hexadecimal format or accepted color name (defaults to blurple - `7289da`). |
| anon_username       | The name of the anonymous user for use with the anonreply command (defaults to be the same as mod_tag configuration). |
| anon_avatar_url     | The icon URL in the anonymous reply embed (defaults to the guild's icon URL). |
| disable_recipient_thread_close | By default, the recipients can close their ticket. Use this command to disable it. |

Accepted color names can be found here: https://github.com/kyb3r/modmail/wiki/Color-Names.