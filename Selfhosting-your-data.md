# Using your own database

If you want complete control over your data and do not want to use the centralized API service, you can self-host your logs. We recommend this if you want stability and security for your bot.

You will need to acquire a MongoDB connection URI, you can get a free 500 MB cluster from [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).

<img src='https://i.imgur.com/OMI977u.png' width=350></img>
<img src='https://i.imgur.com/2BcVMGh.png' width=350 align='top'></img>

**Make sure to whitelist all IPs so that the bot can connect to the database.**

<img src='https://i.imgur.com/mILuQ5U.png'></img>


You will also need to deploy a separate log viewer application from [here](https://github.com/kyb3r/logviewer). This is a simple website which will be used to show your thread logs.

### Starting config

Make sure to fork (and star 😉) this repository before you start.

[![Deploy](https://www.herokucdn.com/deploy/button.png)](https://heroku.com/deploy)

1. Input a name of your choosing for your app, the heroku app name is not important.
2. Input your bot token into the `TOKEN` field.
3. Put the [ID of your Server](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) into the `GUILD_ID` field.
4. Put your own ID in the `OWNERS` field.
5. Input your MongoDB connection URI into the `MONGO_URI` field.
6. Input the URL of your log viewer Heroku app (`https://yourlogviewerappname.herokuapp.com`) into the `LOG_URL` field.

*Note: You do not require a `MODMAIL_API_TOKEN` when you are self-hosting your data.*


### Deploying

1. Click the `deploy app` button and wait for it to finish.
2. Go into your Heroku app dashboard > deploy > and click connect to GitHub.
3. Search for `modmail` and click connect. Note: it should say your GitHub name instead of `kyb3r`.
![](https://i.imgur.com/zHiIeNu.png)
4. Click `enable automatic deploys`
5. Click `manage app` and go into the `resources` tab.
6. Now turn on the worker by clicking the pencil icon.
7. If you want, you can go over and check the application logs to see if everything is running smoothly.
8. Once the bot is online in your server, do `[your prefix]setup` and you are good to go!

You can add the bot to your server with [this tool](https://finitereality.github.io/permissions-calculator/?v=0). Your Client ID is retrieved from the [applicatons page](https://discordapp.com/developers/applications/me)

Now you should be done. Go over to discord and try it out! If you have any issues, join the [discord server](https://discord.gg/etJNHCQ).

**Make sure to give the bot Manage Channels, Manage Messages and View Audit Logs permissions!**

### Optional step

If you want your bot to have auto-update functionality so you can stay up to date with new features, you will need to add another config variable:

- `GITHUB_ACCESS_TOKEN` - Personal access token you can get from your GitHub developer settings.