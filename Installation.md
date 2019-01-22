
# Heroku Installation
### Heroku Account

You need to make a Heroku account. Make one at [Heroku's Website](https://heroku.com/) and then follow the steps below or **[watch the video tutorial](https://youtu.be/TH_1QfKUl_k)**:

### Creating a bot account

1. Create a Bot Application for Discord
2. Head over to the [applicatons page](https://discordapp.com/developers/applications/me).
3. Click “new application”. Give it a name, picture and description.
4. Click “Create Bot User” and click “Yes, Do It!” when the dialog pops up.
5. Copy down the bot token. This is what is used to login to your bot. Make sure this token is private as anyone who has it can log in to your bot with it and potentially cause malicious damage.

# Storing Data

You have two options for storing data and logs. One is to use our centralized database, and the other is to use your own database. Using your own database will require a few more steps.



### Using the Centralised Database

If you choose to use our API service to store your logs, you will need to acquire an API token. This token will let your bot store data on our server. 

### Getting the Mod Mail API Token

1. Go to our website and login via Github, click [here](https://modmail.tk/login).
2. Copy down the API token. 

### Deploying the bot
[![Deploy](https://www.herokucdn.com/deploy/button.png)](https://heroku.com/deploy)

1. Input a name of your choosing for your app, the heroku app name is not important.
2. Input your bot token into the `TOKEN` field.
3. Input your API token into the `MODMAIL_API_TOKEN` field.
4. Put the [ID of your Server](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) into the `GUILD_ID` field.
5. Put your own ID in the `OWNERS` field.
6. Click the `deploy app` button and wait for it to finish.
7. Go into your Heroku app dashboard > deploy > and click connect to GitHub.
8. Search for `modmail` and click connect. Note: it should say your GitHub name instead of `kyb3r`.
![](https://i.imgur.com/zHiIeNu.png)
9. Click `enable automatic deploys`
10. Click `manage app` and go into the `resources` tab.
11. Now turn on the worker by clicking the pencil icon.
12. If you want, you can go over and check the application logs to see if everything is running smoothly.
13. Once the bot is online in your server, do `[your prefix]setup` and you are good to go!

You can add the bot to your server with [this tool](https://finitereality.github.io/permissions-calculator/?v=0). Your Client ID is retrived from the [applicatons page](https://discordapp.com/developers/applications/me)

Now you should be done. Go over to discord and try it out! If you have any issues, join the [discord server](https://discord.gg/etJNHCQ). **If you use the bot a star on this repository is appreciated!**

**Make sure to give the bot Manage Channels, Manage Messages and View Audit Logs permissions!**
=
# Transparency

Your Modmail API Token provides us with the following information:

- Your Github Access Token on the `public_repo` scope: Quoted directly from the [Github Developer Site](https://developer.github.com/apps/building-oauth-apps/understanding-scopes-for-oauth-apps/):
```
Grants read/write access to code, commit statuses, collaborators, and deployment statuses for public repositories and organizations. Also required for starring public repositories.
```
- We use this token to allow you to automatically update the repository.
- The Client side code to interact with the API is open source, [take a look](https://github.com/kyb3r/modmail/blob/master/utils/api.py#L62).
- Our API Server code is opensource, [take a look](https://github.com/kyb3r/webserver).
- All Github API requests are stemmed from user commands except the following scenarios:
  - Auto-updating would modify your current fork to host the latest version.
- You can regenerate your API Token at any time by visiting the [dashboard](https://dashboard.modmail.tk/).
- The following data is associated with your API Token:
  - Modmail thread logs
  - Github token
  - Github username
  - Config Data (Snippets, prefix, playing status, etc.)
  - Metadata (ping, member count, etc)

If you don't trust us with your data, it's totally fine, you can have all the same functionality by using your own database for storing data. In fact, we recommend using your own database for storing logs if you have a large server and value security and stability. The reason we have the centralized database is to provide a streamlined installation process for the people that don't want or need to go through the extra steps of setting up their own database for logs. 