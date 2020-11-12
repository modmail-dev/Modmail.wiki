# Installation (continued)

To be able to store data such as logs, you will need to use your own database. A database is required, as the database also stores configuration data for your bot.

Modmail supports MongoDB and you are required to provide a MongoDB connection string to the bot. You can get a free 500MB cluster from [MongoDB Atlas](https://www.mongodb.com/cloud/atlas), which is enough to store around 3 million message logs.

Upon creating an account, you will be greeted with this page. Make sure you select Starter Cluster.

![Cluster selection](https://user-images.githubusercontent.com/44692189/64170897-1297a600-ce73-11e9-910e-38b78c3ac315.jpg)

After this, you will be taken to the below screen:

![Server selection](https://user-images.githubusercontent.com/44692189/64170901-14fa0000-ce73-11e9ok-8f17-dc0f751a7492.jpg)

Select one of the servers marked with `FREE TIER AVAILABLE` and click on `Create Cluster`. It will only take a couple of minutes to configure everything for you.

Follow the "Getting Started" tutorial on the bottom left.

## 3.1. Create a database user

Go to the `Database Access` section in the `security` tab. Click on `+ Add New User` to create a new user, whereupon a new screen will pop up. Select `Read and write to any database`, so the bot can properly store the data. Choose a username and password, but make sure they both **don't contain any special character** like `!`, `-`, `?`. Copy the password into your notepad.

Finally, click `Add User` to finish the creation.

![Create User](https://i.imgur.com/pdo8GLg.png)

## 3.2. Whitelist all IP's

Go to the `Network Access` section in the `security` tab. Click on `+ Add IP Address` to add an IP address, whereupon a new screen will pop up. Click the `Allow Access From Everywhere` button and `0.0.0.0/0` should appear in the `Whitelist Entry`. Otherwise, make sure to put input that manually. Finally, click `Confirm` to confirm your changes.

![Whitelisting IPs](https://i.imgur.com/hMEZw4Q.png)

## 3.3. Obtain a connection string

The last part is to generate a Mongo URI. Go to the `Clusters` section in the `Atlas` tab. Click on `Connect` on the left side of your Cluster dashboard. This will open up a new screen where you have three options. For our purposes, select the middle option `Connect Your Application`.

![Connection String](https://i.imgur.com/RlvSgmh.png)

You need to copy the connection string, which can be easily done by clicking the `Copy` button. Remove `test?retryWrites=true&w=majority`. Then replace `<password>` with the password for your user, which you set earlier. Paste the URI in your notepad.

The final URI looks similar to this: `mongodb+srv://Username:MyPassword@modmail-kjvn21.mongodb.net/`.

![Connection String - 2](https://i.imgur.com/UIAhrZ1.png)

## 4. How to obtain your `github_token`  ( Required for the update command )

Start off by going to your [GitHub Settings page](https://github.com/settings/profile)
![Github settings page](https://i.imgur.com/VaEDN2e.png)

Use the sidebar to access [Personal access tokens](https://github.com/settings/tokens).
![Personal access tokens](https://i.imgur.com/acVkJJs.png)

Generate a new token
Click on the Generate new token button in the top right of the view.
![Generate a new token](https://i.imgur.com/VZ4UaWa.png)

Give the token a name, such as: `modmail github_token`. Then check all scopes.
![Name your github Token](https://i.imgur.com/VfuBmkv.png)

Click `Generate token` and GitHub will take you back to the list of tokens from before. Copy the code into your clipboard.
![Github token Copy](https://i.imgur.com/oFb2zB6.png)

Put the code in your environment
Now you need to edit the `.env` file and add the following (or change the default value if you're a new installation).
![Github environment](https://i.imgur.com/TPkbsfq.png)
or 
![Github environment2](https://i.imgur.com/SWjep6P.png)

If those steps are done correctly you can do `?update` to update your bot to the latest version!

## 5. Deploying the Log Viewer

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/kyb3r/logviewer)

You will need to deploy a separate log viewer application from [this repository](https://github.com/godspray/logviewer). This Heroku application is separate from the bot; it's a simple website that will be used to display your thread logs. 

Choose a name for your app and paste your Mongo URI (from your notepad). After you click the `Deploy App` button, it will start creating the website.

After that's done configuring, click the `View` button. It will redirect you to the logviewer home screen. Copy the link in the address bar and paste it in Notepad.

![Heroku Logviewer](https://i.imgur.com/tmiPfTL.png)

## 6. Modmail

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/godspray/modmail)

**5.1.** Choose any name for your app. Note: this name doesn't matter at all.

**5.2.** Put your [bot's token](https://github.com/godspray/modmail/wiki/Installation#creating-a-bot-account) in the `TOKEN` field.

**5.3.** In the `DATABASE_TYPE` You may fillout: `mongodb`

**5.4.** Put the [ID of your Server](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) into the `GUILD_ID` field.

**5.5.** Put your own ID in the `OWNERS` field. If there are multiple owners, separate them by a comma: `180314310298304512, 355790471219511297, 325012556940836864`.

**5.6.** Put your Mongo connection URI from the previous section in the `CONNECTION_URI` field.

**5.7.** Put the `github token` you just created in the `GITHUB_TOKEN` field.

**5.8.** Put the URL of your log viewer Heroku app (`https://yourlogviewerappname.herokuapp.com`) in the `LOG_URL` field.

**5.9.** Click the `deploy app` button and wait for it to finish.

**5.10.** Click `Manage App` and go into the `Resources` tab, where you need to turn on the worker by clicking the pencil icon next to it.

**5.11.** If you want, you can go over and check the application logs to see if everything is running smoothly. If any unexpected errors pop up, join our [Discord server](https://discord.gg/eye) and DM Modmail. The support members will help you figure out the issue and show you how to fix it.

**5.11.** Once the bot is online in your server, 
make sure to give it `Manage Channels`, `Manage Messages` and `View Audit Logs` permissions. If your bot is not online, recheck the previous steps above.

**5.12.** Do the `?setup` command and you are good to go!

---

Congratulations! Your bot is ready! Head over to Discord and try it out! If you have any issues or questions, join the [Discord server](https://discord.gg/etJNHCQ).

Make sure to setup permissions using this [handy guide](https://github.com/kyb3r/modmail/wiki/Permissions)!

[Taki's Blog](https://taaku18.github.io/modmail/customization/) contains many cool customizations for the bot, so you might want to check it out!

If you like the bot, consider giving this repository a star 😉. If you want to support the developers financially, subscribe to the [Patreon](https://www.patreon.com/kyber).
