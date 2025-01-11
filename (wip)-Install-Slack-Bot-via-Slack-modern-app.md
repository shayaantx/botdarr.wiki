# Prerequisites 

* Existing slack workspace (google how to set one up)

# Setup

Installing this slack bot has a few quirks. We used to rely on RTM, but since the deprecation of classic apps, modern apps are preferred, and RTM is discouraged (probably even more limited). So now we rely on "Socket Mode" so we can avoid users having to expose a public redirect url to access the slack events API.

We make use of two slack tokens: the bot and user token. The bot token is mostly so we can achieve RTM functionality and the user token is needed to access message data that the RTM functionality doesn't expose (specifically looking up private/public channel messages)

Installing through slack is done through a custom url via slack apps.

1. Start by going here https://api.slack.com/apps You will see the below screenshot
![](https://raw.githubusercontent.com/shayaantx/botdarr/development/images/slack-modern-create-app.png)
2. Create the app "From scratch"
![](https://raw.githubusercontent.com/shayaantx/botdarr/development/images/slack-modern-create-app-from-scratch.png)
3. Name your app whatever you want and pick your workspace, then click create app
4. Then on the main app page find "Socket Mode" and enable it
![](https://raw.githubusercontent.com/shayaantx/botdarr/development/images/slack-modern-enable-socket-mode.png)
5. Create an "App-Level token" and store that token for later. The token must contain the "connections:write" scope
![](https://raw.githubusercontent.com/shayaantx/botdarr/development/images/slack-modern-app-level-token.png)
6. Click the "OAuth & Permissions" under "Features" in the left side menu. 
7. Scroll down to "Scopes" section and add the following Bot Token Scopes
![](https://raw.githubusercontent.com/shayaantx/botdarr/development/images/slack-modern-scopes.png)
8. Then scroll up to "OAuth Tokens" section and install to your workspace, once you install you should have an "Bot User OAuth Token" (starting with xoxb-*). Save this for later
9. Next go to Features -> Event Subscriptions, you need to add "Bot User Event"
![](https://raw.githubusercontent.com/shayaantx/botdarr/development/images/slack-modern-event-subscriptions.png)
9.5. Add following events:
- message.channels
- reaction_added
- reaction_removed
10. Configure slack tokens in botdarr (either in your docker setup or manually in config file)
11. Once you've installed the app to your workspace, go to workspace, and pick the channel(s) you plan on configuring botdarr for and @ your bot in that channel (which will invite the bot to the channel). WITHOUT this step, botdarr will fail to send messages and receive messages.
