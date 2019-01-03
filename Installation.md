# Warning - You might be seeing wrong instructions
This page has been updated in advance for [Modmail v2.0](https://github.com/kyb3r/modmail/pull/82). Check the instructions for v1.x (the current live version) [here](https://github.com/kyb3r/modmail/wiki/Installation/a0b4e1379187348679702d96e101d8e003213ba5).

# Heroku Installation
### Heroku Account

You need to make a Heroku account. Make one at [Heroku's Website](https://heroku.com/) and then follow the steps below:

### Creating a bot account

1. Create a Bot Application for Discord
2. Head over to the [applicatons page](https://discordapp.com/developers/applications/me).
3. Click “new application”. Give it a name, picture and description.
4. Click “Create Bot User” and click “Yes, Do It!” when the dialog pops up.
5. Copy down the bot token. This is what is used to login to your bot and will be used at Step 3, or 11 if you are setting up on your PC. 

![Here's a GIF to explain the first 5 steps](https://i.imgur.com/Y2ouW7I.gif)

### Getting the Mod Mail API Token
This been made mandatory since v2.0.0 and is required if you wish to update from v1.x to v2.0

1. Go to our website and login via Github, click [here](https://modmail.tk/login). If you are worried about security and what we will do with your token, you may read the bottom of this page.
2. Copy down the API token. This is what is used to interact with our server-side API for features such as logs and auto-updating. This is what is used at Step 4.

### Deploying the bot
[![Deploy](https://www.herokucdn.com/deploy/button.png)](https://heroku.com/deploy)

2. Input a name of your choosing for your app, the heroku app name is not important.
3. Input your bot token into the `TOKEN` field.
4. Input your API token into the `MODMAIL_API_TOKEN` field.
4. Put the [ID of your Server](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) into the `GUILD_ID` field.
5. Put the command prefix you want in the `PREFIX` field. e.g `!` The default prefix is `?`
6. Click the `deploy app` button and wait for it to finish.
7. Go into your Heroku app dashboard > deploy > and click connect to GitHub.
8. Search for `modmail` and click connect.
![](https://i.imgur.com/zHiIeNu.png)
9. Click `enable automatic deploys`
10. Click `manage app` and go into the `resources` tab.
11. Now turn on the worker by clicking the pencil icon.
12. If you want, you can go over and check the application logs to see if everything is running smoothly.
13. Once the bot is online in your server, do `[your prefix]setup` and you are good to go!

You can add the bot to your server with [this tool](https://finitereality.github.io/permissions-calculator/?v=0). Your Client ID is retrived from the [applicatons page](https://discordapp.com/developers/applications/me)

Now you should be done. Go over to discord and try it out! If you have any issues, join the [discord server](https://discord.gg/etJNHCQ). **If you use the bot a star on this repository is appreciated!**

**Make sure to give the bot Manage Channels and Manage Messages permissions!**

# Self-Hosting on your own PC or VPS
*This is discouraged if you don't know what you are doing and we will not help you along the way. Use the Heroku method instead, as commands such as `update` and auto-update functionality will only work with it.*

### Installing Python

This is a bot written in the python programming language. So if you don't already have python correctly installed, you must [install it](http://www.ics.uci.edu/~pattis/common/handouts/pythoneclipsejava/python.html).

### Installing the Bot

Now that you have python installed, you are good to go. Follow the steps below for a successful installation.

1. Look at [Steps 1 to 5 of Setting up on Heroku](https://github.com/kyb3r/modmail/blob/master/README.md#setting-it-up)
2. Download the bot from the [github page](https://github.com/kyb3r/modmail/archive/master.zip).
3. Extract the zip file to the desktop or wherever you want.
4. Open your terminal or cmd.
5. Navigate to the bot folder. i.e `cd desktop/modmail-master`
6. Install all the requirements: `pip install -r requirements.txt`
7. Create a config.json file and fill it out with the stuff found in the `config.json.example` file.
8. Run the bot with `python bot.py` or on mac or linux `python3.6 bot.py`
9. Enter your token and server ID in the wizard.
10. Once the bot is online in your server, do `[your prefix]setup` and you are good to go!
You can add the bot to your server with [this tool](https://finitereality.github.io/permissions-calculator/?v=0). Your Client ID is retrieved from the [applicatons page](https://discordapp.com/developers/applications/me)

## Transparency
__THIS ONLY APPLIES TO Modmail v2.0.0 AND ABOVE. ANYTHING BELOW THAT DOES NOT MAKE USE OF A MODMAIL API TOKEN. v1.5.x makes use of Github OAuth for updating and has terms similar to this. You can DM Modmail to clarify if needed.__

Your Modmail API Token provides us with the following information:

- Your Github Access Token on the `public_repo` scope: Quoted directly from the [Github Developer Site](https://developer.github.com/apps/building-oauth-apps/understanding-scopes-for-oauth-apps/):
```
Grants read/write access to code, commit statuses, collaborators, and deployment statuses for public repositories and organizations. Also required for starring public repositories.
```
- We use this token to allow you to automatically update the repository.
- The Client side code to interact with the API is opensource, [take a look](https://github.com/kyb3r/modmail/blob/master/utils/api.py#L62).
- Our API Server code is opensource, [take a look](https://github.com/kyb3r/webserver).
- We store your token and other associated data in a [MongoDB](https://www.mongodb.com/) database.
- We do not use your API Token anywhere else that is not opensource.
- All Github API requests are stemmed from user commands except the following scenarios:
  - When first creating an API Token, this repository is [forked](https://guides.github.com/activities/forking/).
  - Auto updating would modify your current fork to host the latest version.
- The MongoDB URI is not public.
- You can regenerate your API Token at any time by visiting the [dashboard](https://dashboard.modmail.tk/).
- The following data is associated with your API Token:
  - Modmail thread logs
  - Github token
  - Github username
  - Config Data (Snippets, prefix, playing status, etc.)
  - Metadata

### Security Issues
We take security very seriously. Please use the right avenues as stated below to report any security issues. For important updates, remember to [join our discord server](https://discord.gg/etJNHCQ)

- If you have found a security issue, you can create a [Github issue](https://github.com/kyb3r/modmail/issues/new) and we will take a look at it.
- If the issue is too dangerous and you are afraid that other people might abuse the bug, DM Mod Mail on the [Code Grok](https://discord.gg/etJNHCQ) discord server.
- If you wish for us to delete all data associated with your API token and Github token, DM Mod Mail on the [Code Grok](https://discord.gg/etJNHCQ) discord server.
- If you wish to view all data associated with your API token and Github token, DM Mod Mail on the [Code Grok](https://discord.gg/etJNHCQ) discord server.
- If Mod Mail is down, you can DM `Kyber#6969` or `4JR#4895`.

Other than that, enjoy the bot!