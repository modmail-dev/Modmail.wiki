# Prerequisites

Star the repo before you get started 😉. You may choose to follow this tutorial or visit the interactive tutorial by Taki's Blog here
https://taaku18.github.io/modmail/installation/. 

## Heroku Account

You need to make a Heroku account. Make one at https://www.heroku.com/. 

## Creating a bot account

You will need to create a bot application for Discord API.

 1. Head over to the [Applicatons Page](https://discordapp.com/developers/applications/me).
 2. Click on "New Application". Give your bot a name, and optionally, a picture and a description.
 3. From the sidebar (or navigation bar), navigate to the "Bot" page.
 4. Under "BUILD-A-BOT", click on "Add Bot". Then confirm by pressing "Yes, do it!".
 5. Click "Click to Reveal Token", and copy down the bot token. This is what you'll be using to login to your bot. 

**Make sure to keep this token private as anyone who has it can control (or "hack") your bot and potentially cause malicious damages. If you feel that your token has been leaked, click on "Regenerate" to void and create a new bot token.**

 6. To invite the bot to your server, from the sidebar (or navigation bar), navigate to the "OAuth2" page.
 7. Scroll down and check the "bot" box (as seen below).

![sample image](https://i.imgur.com/znQdjyj.png)

 8. For the bot to function correctly, after step 7, scroll down to the bottom, and check "View Audit Log", "Manage Channels", and "Manage Messages". 
 9. To finish inviting your bot, locate the URL (which looks something like: `https://discordapp.com/api/oauth2/authorize?client_id=539678006717841449&permissions=8336&scope=bot`), and open that in the browser.
 10. You may need to log in to Discord, select your guild, check all the permissions (there should be three), and click "Authorize".
 11. Congratulations! You should now see your bot offline in your server.
 
---
--- 

## You're now ready for the next step to set up Modmail.

[**CLICK HERE TO CONTINUE**](https://github.com/kyb3r/modmail/wiki/Configure-Modmail-and-Logviewer)