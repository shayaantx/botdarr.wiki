# Prerequisites 

* A matrix server (google how to set one up)
* A matrix admin user (at very least a user who can create other users)

# Setup

1. Setting up a matrix bot is pretty simple, create a user/password in matrix (google how to do this)
2. Invite the bot user to the rooms you want the bot to interact in
3. Get the room id (launch element web in the browser and navigate to the room and get the id from the url
```
https://app.element.io/#/room/<room-id>
```

# Configuration

1. In the properties configuration fill in the below 4 properties
```
matrix-username=<username>
matrix-password=<password>
matrix-room=<room-id>
matrix-home-server-url=<home-server-url>
```
2. You can start botdarr and see your bot appear in the members list. You should be able to run commands now (botdarr is going to automatically join the channel if you invited the bot user to the channel)