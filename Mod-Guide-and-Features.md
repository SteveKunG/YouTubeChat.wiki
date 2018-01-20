# Features
* Broadcasts live chat messages to multiple clients from a single network connection
* Provides author details (channelId, displayName, isChatModerator, isChatOwner, isChatSponser, profileImageUrl, isVerified) and SuperChat details
* In-game configuration
* Rude words block from chat

# Installation
Copy the YouTube Chat jar to one these folders depending on your OS:
* Windows: %APPDATA%/Minecraft/mods
* OSX: ~/Library/Application\ Support/minecraft/mods/
* Linux: ~/.minecraft/mods

# Obtaining Credentials
1. Create a project in the [Google API Console](https://console.developers.google.com)
2. Click Create credentials. Select OAuth client ID from the dropdown, followed by Other for the Application type.
3. Open the [API Library](https://console.developers.google.com/projectselector/apis/library?supportedpurview=project) and ensure that your application is registered to use the YouTube Data API.
4. Download the client ID JSON by clicking the following icon for your project: Download json
![](https://github.com/SteveKunG/YouTubeChat/blob/master/download_json.png)
5. Run Minecraft and Copy all text in downloaded JSON into Client Secret in YouTubeChat Config GUI.

# Configuration
![](https://i.imgur.com/vsXQ7r1.png)

1. With YouTube Chat installed, open Minecraft with the forge profile.
2. At the Minecraft main menu, select Mods.
3. Select YouTube Chat, and click Config.

* Client Secret: (Required) The client secret json downloaded from the Google API Console
* Video ID: (Optional) A Video ID associated with the live broadcast to connect to. If blank, will attempt to connect to the signed in user's live broadcast (a Google sign-in dialog will appear when starting YouTube Chat).
* Super Chat Only: (Optional) Receive super chats only.