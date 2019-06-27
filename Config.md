## Configuration Variables (Config Vars)

These are currently all the valid configuration variables you can change with the `config set` command.

| Name                | Description                                                |
|---------------------|------------------------------------------------------------|
| prefix              | The prefix of the bot (defaults to `?`).                   |
| mention             | The message at the start of each thread.                   |
| twitch_url          | The twitch URL when activity_type is set to 1 (streaming). |                    
| disable_autoupdates | Set to "true" or "yes" will disable automated updates.    |
| guild_age           | Specific date that member must be in guild before using modmail. |  
| close_emoji         | Emoji used if user accidentally made a thread. Only if `disable_recipient_thread_close` is not set. (defaults to 🔒)
| mod_typing          | Shows when moderator starts typing in thread channel. (default is off)|
| user_typing         | Shows when user starts typing to bot. (default is off) |
| thread_close_title  | Title of the message the user will receive when thread is closed. |
| thread_close_response | Content message user will receive when the thread is closed. | 
| thread_close_footer | Footer of message that user will receive when thread is closed.|
| thread_close_self_response | Message that the user will receive if the thread was closed by themselves.|
| thread_auto_close |Time that has to pass after no reply from a user before the thread auto closes. If not set, thread will not auto close. |
| thread_auto_close_response | Custom closing message for when a thread is auto closed. Use the `%t` variable in the message to add human time. |
| thread_creation_response | Message that shows when user has opened a thread. |
| reply_without_command | Making all non-command messaged to be forwarded to the user without command. `?reply` |
| thread_creation_title | Title of the message the user will receive when the thread is opened. | 
| account_age         | Specific time accounts must have before using modmail. (Prevents spam.) |
| log_channel_id      | Set the channel where bot logs will be sent.               |
| main_category_id    | Set the category where new threads spawn.                  |
| sent_emoji          | Changes the sent emoji (defaults to ✅).                   |
| blocked_emoji       | Changes the blocked emoji (defaults to 🚫).                |
| mod_tag             | The footer text in the mod reply embed (defaults to your highest role name). |
| mod_color           | The color of the mod reply embed in hexadecimal format or accepted color name (defaults to green - `2ecc71`). |
| recipient_color     | The color of the recipient's message embed in hexadecimal format or accepted color name (defaults to gold - `f1c40f`). |
| main_color          | The general color of Modmail in hexadecimal format or accepted color name (defaults to blurple - `7289da`). |
| anon_username       | The name of the anonymous user for use with the anonreply command (defaults to be the same as mod_tag configuration). |
| anon_tag            | Sets the tag for author section of an embed for anonreply. (Default is `Response`) |
| anon_avatar_url     | The icon URL in the anonymous reply embed (defaults to the guild's icon URL). |
| disable_recipient_thread_close | By default, the recipients can close their ticket. Use this command to disable it. |
| activity playing, listening to, watching, streaming  |You can set a custom activity for the bot using the activity command. Do [p]activity for more info. Note: Listening MUST be followed by to, When activity type is set to streaming, you can set the linked twitch page: ?config set twitch_url https://www.twitch.tv/somechannel/ and finally, you can clear the activity by using the command ?activity clear |
   


Accepted color names can be found here: https://github.com/kyb3r/modmail/wiki/Color-Names.