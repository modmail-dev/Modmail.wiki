If you want to stay up to date with the latest features and easily update without having to remake the Heroku app every time, you've come to the right place

## Setup
First, you have to link your Heroku app with your GitHub account

1. Fork the repository if you haven't already
2. Generate a personal access token with a repo scope by going into your [developer settings](https://github.com/settings/tokens). 
![](https://i.imgur.com/gKYjfT9.png)
3. Go into your Heroku app dashboard > deploy > and click connect to GitHub.
4. Search for `modmail` and click connect.
![](https://i.imgur.com/zHiIeNu.png)
5. Click `enable automatic deploys` and then `deploy branch`
6. Create a config variable called `GITHUB_ACCESS_TOKEN` and set the value to the access token.

Now Heroku should automatically deploy the updated app.
If you ever want to update the bot, just call the `update` command and the bot should update itself.