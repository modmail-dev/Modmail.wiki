## Log Viewer

To be able to store data such as logs, you will need to use your own database.

Modmail supports MongoDB, and you are required to provide a MongoDB connection URI to the bot. You can get a **free** 500MB cluster from [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).

Upon creating an account, you will be greeted with this page:

![Free Tier](https://i.imgur.com/shZ7Sey.png)

Select the one of the servers marked with "FREE TIER AVAILABLE" for the free option and click on "Create Cluster".
 
<img src="https://i.imgur.com/jF3nISZ.png" align="right" height="300"></img>

Follow the Getting Started tutorial on the bottom left, by creating a database user, white listing your IP, and connect to the cluster.

<img src='https://i.imgur.com/OMI977u.png' height=200></img>
<img src='https://i.imgur.com/2BcVMGh.png' height=200></img>

**Make sure to whitelist all IPs so that the bot can connect to the database.**

![whitelisting](https://i.imgur.com/mILuQ5U.png')

### You will also need to deploy a separate log viewer application from [HERE](https://github.com/kyb3r/logviewer). Follow the turtorial there to finish log viewer set up. This website will be used to show your thread logs.
---

## Modmail

Make sure to **fork** (and star 😉) this repository before you start.

[![Deploy](https://www.herokucdn.com/deploy/button.png)](https://heroku.com/deploy)

1. Input a name of your choosing for your app, the heroku app name is not important.
2. Input your bot token into the `TOKEN` field.
3. Put the [ID of your Server](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) into the `GUILD_ID` field.
4. Put your own ID in the `OWNERS` field.
5. Input your MongoDB connection URI from the previous section into the `MONGO_URI` field.
6. Input the URL of your log viewer Heroku app (`https://yourlogviewerappname.herokuapp.com`) into the `LOG_URL` field.


7. Click the `deploy app` button and wait for it to finish.
8. Go into your Heroku app dashboard > deploy > and click connect to GitHub.
9. Search for `modmail` and click connect. Note: it should say your GitHub name instead of `kyb3r`.
![](https://i.imgur.com/zHiIeNu.png)
10. Click `enable automatic deploys`
11. Click `manage app` and go into the `resources` tab.
12. Now turn on the worker by clicking the pencil icon.
13. If you want, you can go over and check the application logs to see if everything is running smoothly.
14. Once the bot is online in your server, do `[your prefix]setup` and you are good to go!

Now you should be done. Go over to discord and try it out! If you have any issues, join the [discord server](https://discord.gg/etJNHCQ).

**Make sure to give the bot Manage Channels, Manage Messages and View Audit Logs permissions!**

### Optional step

If you want your bot to have auto-update functionality so you can stay up to date with new features, you will need to add another config variable:

- `GITHUB_ACCESS_TOKEN` - Personal access token you can get from your GitHub developer settings.

<img src='https://cdn.discordapp.com/attachments/529240018934431744/536071833401950208/unknown.png'/>