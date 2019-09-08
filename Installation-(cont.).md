# MongoDB Storage

To be able to store data such as logs, you will need to use your own database. A database is **required**, as the database also stores configuration data for your bot.

> ## What you'll need:
> - An internet connection.
> - A notepad (digital or physical; possibilities: Notepad, Textedit, Notes, literally anything).
> - Working up-to-date internet browser.
> - An email account.

Modmail supports MongoDB and you are required to provide a MongoDB connection string to the bot. You can get a **free** 500MB cluster from [MongoDB Atlas](https://www.mongodb.com/cloud/atlas), which is enough to store around 3 million message logs.

Upon creating an account, you will be greeted with this page. Make sure you select Starter Cluster.

![Cluster selection](https://user-images.githubusercontent.com/44692189/64170897-1297a600-ce73-11e9-910e-38b78c3ac315.jpg)

After this, you will be taken to the below screen:

![Server selection](https://user-images.githubusercontent.com/44692189/64170901-14fa0000-ce73-11e9-8f17-dc0f751a7492.jpg)

Select one of the servers marked with `FREE TIER AVAILABLE` and click on `Create Cluster`. It will only take a couple of minutes to configure everything for you.

\*Follow the "Getting Started" tutorial on the bottom left.

### Creating a database user

*Important!*

Go to the `Database Access` section in the `security` tab. Click on `+ Add New User` to create a new user, whereupon a new screen will pop up. Select `Read and write to any database`, so the bot can properly store the data. Choose a username and password, but make sure they both **don't contain any special character** like `!`, `-`, `?`. Copy the password into your notepad.

Finally, click `Add User` to finish the creation.

![Create User](https://i.imgur.com/pdo8GLg.png)

### Whitelisting IPs

*Important!*

Go to the `Network Access` section in the `security` tab. Click on `+ Add IP Address` to add an IP address, whereupon a new screen will pop up. Click the `Allow Access From Everywhere` button and `0.0.0.0/0` should appear in the `Whitelist Entry:` (**required** for Heroku hosting setup). Otherwise, make sure to put input your IP(s) manually. Finally, click `Confirm` to confirm your changes.

![Whitelisting IPs](https://i.imgur.com/hMEZw4Q.png)

### Obtaining a connection string

The last part is to generate a Mongo URI. Go to the `Clusters` section in the `Atlas` tab. Click on `Connect` on the left side of your Cluster dashboard. This will open up a new screen where you have three options. For our purposes, select the middle option `Connect Your Application`.

![Connection String](https://i.imgur.com/RlvSgmh.png)

*Super Important!*

You need to copy the connection string, which can be easily done by clicking the `Copy` button. **Paste this in your Notepad**. Remove `/test?retryWrites=true&w=majority`. Then replace `<password>` with the password for your user, which you created in the first step (should be in your notepad).

The final URI looks similar to this: `mongodb+srv://Username:MyPassword@modmail-kjvn21.mongodb.net/`.

![Connection String - 2](https://i.imgur.com/UIAhrZ1.png)

## Deploying the Log Viewer

You will need to deploy a separate log viewer application from [this repository](https://github.com/kyb3r/logviewer). Scroll down and click the `Deploy to Heroku` button over there. This Heroku application is **separate** from the bot; it's a simple website that will be used to display your thread logs. 

Choose a name for your app and paste your Mongo URI (from your notepad). After you click the `Deploy App` button, it will start creating the website.

After that's done configuring, click the `View` button. It will redirect you to the logviewer home screen. Copy the link in the address bar and paste it in Notepad.

![Heroku Logviewer](https://i.imgur.com/tmiPfTL.png)

# Modmail

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/kyb3r/modmail)

Step 1: Choose any name for your app, the this name **doesn't matter**.

Step 2: Put your [bot's token](https://github.com/kyb3r/modmail/wiki/Installation#creating-a-bot-account) in the `TOKEN` field.

Step 3: Put the [ID of your Server](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) into the `GUILD_ID` field.

Step 4: Put your own ID in the `OWNERS` field. If there are multiple owners, separate them by a comma: `180314310298304512, 355790471219511297, 325012556940836864`.

Step 5: Put your Mongo connection URI from the previous section in the `MONGO_URI` field.

Step 6: Put the URL of your log viewer Heroku app (`https://yourlogviewerappname.herokuapp.com`) in the `LOG_URL` field.

Step 7: Click the `deploy app` button and wait for it to finish.

Step 8: Click `Manage App` and go into the `Resources` tab, turn on the worker by clicking the pencil icon next to it.

Step 9: If you want, you can go over and check the application logs to see if everything is running smoothly. If any unexpected errors pop up, join the [support server](https://discord.gg/etJNHCQ) and DM Modmail. Our support members will help you figure out the issue and show you how to fix it.

Step 10: Once the bot is online in your server, 
make sure to give it `Manage Channels`, `Manage Messages` and `View Audit Logs` permissions. If your bot is not online, recheck the previous steps above.

Step 11: `?setup` command and you are good to go!

---

Congratulations! Your bot is ready! Head over to Discord and try it out! If you have any issues or questions, join the [Discord server](https://discord.gg/etJNHCQ). [Taki's Blog](https://taaku18.github.io/modmail/customization/) contains many cool customizations for the bot, check it out!

If you like the bot, consider giving this repository a star 😉. If you want to support the developers financially, subscribe to the [Patreon page](https://www.patreon.com/kyber).