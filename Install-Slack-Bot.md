# Prerequisites 

* Existing slack workspace (google how to set one up)

# Setup

Installing the slack bot has a few quirks. Since we use RTM (real time messaging api) we have to use the "bot" scope which is a legacy item in slack nowadays.

Installing through slack is done through a custom url via slack apps.

1. Start by going here https://api.slack.com/apps?new_classic_app=1 You will see the below screenshot
![](https://raw.githubusercontent.com/shayaantx/botdarr/development/images/slack-create-app.png)
2. You should see redirected to the basic information page.
![](https://raw.githubusercontent.com/shayaantx/botdarr/development/images/slack-basic-info.png)
3. Next click the "Bots" link
![](https://raw.githubusercontent.com/shayaantx/botdarr/development/images/slack-legacy-bot.png)
4. This should show you the legacy bots screen where you can click "Add Legacy Bot User", don't try to manually update scopes, since jslack/rtm functionality needs the "bot" scope, which you can only get this way (you can not get it as far as I know by manually updating scopes).
![](https://raw.githubusercontent.com/shayaantx/botdarr/development/images/slack-add-legacy-bot.png)
5. Once you've added the legacy bot scope, click the "OAuth & Permissions" under "Features" in the left side menu.
![](https://raw.githubusercontent.com/shayaantx/botdarr/development/images/slack-oauth-menu.png)
6. You should see "OAuth Access Token" and "Bot User OAuth Access Token" available for your workspace. Save the "Bot User OAuth Access Token" somewhere to use later when populating the "slack-token" field in the properties file
7. Next we need to install the application, Under "Settings" click "Install app" or you can get there from Settings->Basic Information->Install App
![](https://raw.githubusercontent.com/shayaantx/botdarr/development/images/slack-install-app-to-workspace.png)
![](https://raw.githubusercontent.com/shayaantx/botdarr/development/images/slack-install-app-confirm.png)
8. Once you've installed the app to your workspace, go to workspace, and pick the channel(s) you plan on configuring botdarr for and @ your bot in that channel (which will invite the bot to the channel). WITHOUT this step, botdarr will fail to send messages and receive messages.