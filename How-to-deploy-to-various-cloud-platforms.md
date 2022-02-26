# Heroku
### Instructions for deploying from GitHub
1. From the dashboard, click _Create new app_
2. Give the app a name 
3. Choose a region and click _Create app_
4. Go to the **Settings** tab
5. In the **Config Vars** section, click the _Reveal Config Vars_ button
7. Enter the following key and value: `NPM_CONFIG_PRODUCTION: false` then _Add_.
8. In **Buildpacks**, make sure that `heroku/nodejs` is selected
9. In the **Deploy** tab, in the **Deployment method** section, click _GitHub_
10. In the **Connect to GitHub** section, select and connect to your forked LTI tool repo 
11. Once connected, scroll to the bottom of the page and click _Deploy Branch_ (for master branch or whatever feature/bugfix branch you're working from)
12. Wait for the deployment to complete, then click _View_ to launch your app.

***

### Instructions for deploying from a local git repo
1. From the dashboard, click _Create new app_
2. Give the app a name 
3. Choose a region and click _Create app_
4. Go to the **Settings** tab
5. In the **Config Vars** section, click the _Reveal Config Vars_ button
7. Enter the following key and value: `NPM_CONFIG_PRODUCTION: false` then _Add_.
8. In **Buildpacks**, make sure that `heroku/nodejs` is selected
9. In the **Deploy** tab, in the **Deployment method** section, click _Heroku Git_
10. Open a local terminal window and run the git:remote command shown in the **Existing Git repository** section
11. Push your code using `git push heroku master` 