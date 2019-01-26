# Notable Features

### Snippets and aliases
Snippets are shortcuts for predefined messages that you can send. Add and remove snippets with the `snippets` command. Custom command aliases are also supported with the `alias` command.

### Customizability
There is a range of configuration variables you can dynamically change with the `config` command to change the appearance of the bot. For example embed color, responses, reactions etc. The list of things you can change is ever growing thanks to the community for code contributions.

### Linked Messages
Did you accidentally send something you didn't mean to with the `reply` command? Don't fret, if you delete the original message on your side, this bot automatically deletes the corresponding message that was sent to the recipient of the thread! This is due to the bot having linked messages, this also works when you use the `edit` command to edit a message you have sent.

### Thread Logs
Thread conversations are automatically logged and a log link ([logs.modmail.tk](logs.modmail.tk)) is provided with each thread. Logs are rendered with HTML and are presented in an aesthetically pleasing way, exactly like on discord, this especially integrates seamlessly with the mobile version of discord.

<img src='https://i.imgur.com/6L9aaNw.png' height=350 align='center'></img>


# Commands

In discord, do `help commandname` for help on a command. 

### Modmail related 

| Command Name         | Description                                          |
|----------------|------------------------------------------------------------|
| setup          | Sets up a server for modmail                               |
| reply          | Reply to users using this command.                         |
| anonreply      | Reply to users anonymously.                                |
| edit           | Edit a message that was sent using the reply command.      |
| contact        | Create a thread with a specified member.                   |
| close          | Close the current thread.                                  |
| close silently | Closes the current thread silently without mention.        |
| move           | Moves the thread channel to a specified category           |
| logs           | Shows a list of previous modmail thread logs of a member.  |
| block          | Block a user from using modmail.                           |
| blocked        | Returns a list of blocked users                            |
| unblock        | Unblocks a user from using modmail.                        |
| nsfw           | Flags a modmail thread as nsfw.                            |
| snippets       | Returns a list of snippets that are currently set.         |
| snippets del   | Removes a snippet from the bot config.                     |
| snippets add   | Add a snippet to the bot config.                           |

### Utility commands

| Command Name             | Description                                        |
|------------------|------------------------------------------------------------|
| help             | Shows the help message.                                    |
| update           | Checks for new versions and updates the bot.               |
| github           | Shows the github user your modmail api token is linked to. |
| alias            | Returns a list of aliases that are currently set.          |
| alias del        | Removes an alias from the bot config.                      |
| alias add        | Adds an alias to the bot config.                           |
| about            | Shows information about the bot.                           |
| github           | Show to which github user your access token is linked to.  |
| activity         | Set a custom playing status for the bot.                   |
| ping             | Pong! Returns your websocket latency.                      |
| eval             | Evaluates python code (Bot owner only)                     |
| config           | Manually change configuration for the bot.                 |
| config del       | Sets a specifiied key from the config to nothing.          |
| config get       | Shows the config variables that are currently set.         |
| config set       | Sets a configuration variable and it's value.              |
| changelog        | Returns a list of recent changes made to the bot.          |
| notify [role]    | Pings once when a new reply in the thread has been sent.   |
| sub [role]       | Pings for every new message until you unsubscribe.         |
| unsub [role]     | Removes you from the notification list.                    |
| note             | Leave a note in the thread for context purposes.           |

### Config vars
These are currently all the valid configuration variables you can change with the `config set` command.

| Name                | Description                                                |
|---------------------|------------------------------------------------------------|
| prefix              | The prefix that the bot has                                |
| mention             | What the bot mentions at the start of each thread.         |
| activity_type       | The activity type, accepted values: `0-3`. 0: playing, 1: streaming, 2: listening, 3: watching |
| activity_message    | The activity message                                       |
| twitch_url          | The twitch URL when activity_type is set to 1 (streaming)  |                    
| disable_autoupdates | Disables automated updates.                                |
| log_channel_id      | Sets the channel logs are located in.                      |
| main_category_id    | Defines category that spawns new threads.                  |
| sent_emoji          | Changes the sent emoji.                                    |
| blocked_emoji       | Changes the blocked emoji.                                 |
| mod_tag | The footer text in the mod reply embed. Defaults to your highest role name |
| mod_color | The color of the mod reply embed (hex code) |
| recipient_color | the color of the recipient message embed (hex code)|
| anon_username | The name of the anonymous user for use with the `anonreply` command. Defaults to `mod_tag`. |
| anon_avatar_url | The icon url in the anon reply embed. Defaults to your guild's icon url |
