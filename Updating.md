# Updating Modmail

You can update Modmail on your Heroku account whenever changes are made to the repository. 
If you want to update while hosting locally (not Heroku), simply type `git pull` in your terminal and install the requirements again with `pipenv install`.

# Forking the repo

Before you get started, you must fork the repo first if you are using Heroku and want to update the bot. 

**If you proceed to fork the repo and you don't also star the repo, I'm going to be very dissapointed 😢**

## I want to enable automatic updates

You can register your fork of the repository to the [Pull app](https://github.com/apps/pull), which will check for updates and make those to your copy of the code. Click the `Install` button. A new screen will pop up. Check the `Only select repositories` option and select `yourname/modmail`. Click the `Install` button and enter your password if needed. It will give you a confirmation message and bring you to the settings tab, where you can delete the app if you don't like it. Turn on auto-deploy for the master branch in Heroku, this will deploy the branch every time changes to the repo are made in the future.

## I want to update the bot once

[Click here to create a new pull request to your fork](https://github.com/kyb3r/modmail/pull/new/master). Select `compare across forks`, make the base repository `yourusername/modmail` and ensure the branch is set to master. Put any title you want and create the pull request. On the page that comes after this, merge the pull request.

You then want to go to your modmail application in Heroku, connect your modmail fork via the `Deploy` tab and deploy the `master` branch.

You can turn on auto-deploy for the master branch if you don't want to go through the process of logging into Heroku and deploying the branch every time changes to the repo are made in the future. However, you will have to make a pull request to update your fork everytime.
