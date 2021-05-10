# Updating Modmail

You can update Modmail on your Heroku account whenever changes are made to the repository. 
If you want to update while hosting locally (not Heroku), simply type `git pull` in your terminal and install the requirements again with `pipenv install`.

# Forking the repo

Before you get started, you must [fork](https://github.com/kyb3r/modmail/fork) the repo first if you are using Heroku and want to update the bot. 

**If you proceed to fork the repo and you don't also star the repo, I'm going to be very disappointed 😢**

## I want to enable automatic updates

1. Create a GitHub account
2. [Fork](https://github.com/kyb3r/modmail/fork) the repository
3. Add GITHUB_TOKEN into your configuration variables from https://github.com/settings/tokens with the repo scope ([Guide](https://github.com/kyb3r/modmail/wiki/Installation-(cont.)#4-how-to-obtain-your-github_token---required-for-the-update-command-)).
4. Link your GitHub account to heroku
![](https://i.imgur.com/qjWraS0.png)
5. Turn on automatic deploys
![](https://i.imgur.com/jgUVl7f.png)
6. Restart the bot

## I want to update the bot once

[Click here to create a new pull request to your fork](https://github.com/kyb3r/modmail/pull/new/master). Select `compare across forks`, make the base repository `yourusername/modmail` and ensure the branch is set to master. Put any title you want and create the pull request. On the page that comes after this, merge the pull request.

You then want to go to your modmail application in Heroku, connect your modmail fork via the `Deploy` tab and deploy the `master` branch.

You can turn on auto-deploy for the master branch if you don't want to go through the process of logging into Heroku and deploying the branch every time changes to the repo are made in the future. However, you will have to make a pull request to update your fork every time.
