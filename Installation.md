# Heroku Installation
### Heroku Account

You need to make a Heroku account. Make one at [Heroku's Website](https://heroku.com/) and then follow the steps below:

### Creating a bot account

1. Create a Bot Application for Discord
2. Head over to the [applicatons page](https://discordapp.com/developers/applications/me).
3. Click “new application”. Give it a name, picture and description.
4. Click “Create Bot User” and click “Yes, Do It!” when the dialog pops up.
5. Copy down the bot token. This is what is used to login to your bot and will be used at Step 8, or 11 if you are setting up on your PC. [Here's a GIF to explain the first 5 steps](https://i.imgur.com/Y2ouW7I.gif)

### Deploying the bot
[![Deploy](https://www.herokucdn.com/deploy/button.png)](https://heroku.com/deploy)

1. Click the button above
2. Input a name of your choosing for your app, the heroku app name is not important.
3. Input your bot token into the `TOKEN` field.
4. Put the [ID of your Server](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) into the `GUILD_ID` field.
5. Put the command prefix you want in the `PREFIX` field. e.g `?` The default prefix is `m.`
6. Click the `deploy app` button and wait for it to finish.
7. Click `manage app` and go into the `resources` tab.
8. Now turn on the worker by clicking the pencil icon.
9. If you want, you can go over and check the application logs to see if everything is running smoothly.
10. Once the bot is online in your server, do `[your prefix]setup` and you are good to go!

You can add the bot to your server with [this tool](https://finitereality.github.io/permissions-calculator/?v=0). Your Client ID is retrived from the [applicatons page](https://discordapp.com/developers/applications/me)

Now you should be done. Go over to discord and try it out! If you have any issues, join the [discord server](https://discord.gg/etJNHCQ). **If you use the bot a star on this repository is appreciated!**

**Make sure to give the bot Manage Channels and Manage Messages permissions!**

# Self-Hosting on your own PC or VPS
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
You can add the bot to your server with [this tool](https://finitereality.github.io/permissions-calculator/?v=0). Your Client ID is retrived from the [applicatons page](https://discordapp.com/developers/applications/me)

