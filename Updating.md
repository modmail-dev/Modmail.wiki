If you want to stay up to date with the latest features and easily update without having to remake the Heroku app every time, you've come to the right place

## Setup
First, you have to link your Heroku app with your GitHub account

1. Fork the repository if you haven't already
2. Go into your Heroku app dashboard > deploy > and click connect to GitHub.
3. Search for `modmail` and click connect.
![](https://i.imgur.com/zHiIeNu.png)
4. Click `enable automatic deploys` and then `deploy branch`

## Updating 

1. Go to `https://github.com/<YOUR GITHUB USERNAME>/modmail/compare/master...kyb3r:master?quick_pull=1&title=Updating`
2. Click `Create pull request`  
![](https://i.imgur.com/iMpMxWF.png)
*It should look exactly like the image*
3. Scroll all the way down till you see the following image  
![](https://i.imgur.com/UbODNga.png)
4. Click `Merge pull request`

Now Heroku should automatically deploy the updated app.