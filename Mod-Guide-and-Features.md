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

# Mod Configuration
![](https://i.imgur.com/vsXQ7r1.png)

1. With YouTube Chat installed, open Minecraft with the forge profile.
2. At the Minecraft main menu, select Mods.
3. Select YouTube Chat, and click Config.

* Client Secret: (Required) The client secret json downloaded from the Google API Console
* Video ID: (Optional) A Video ID associated with the live broadcast to connect to. If blank, will attempt to connect to the signed in user's live broadcast (a Google sign-in dialog will appear when starting YouTube Chat).
* Channel Owner Icon (Unicode): (Optional) This will show unicode icon in front of the Owner Username.
* Moderator Icon (Unicode): (Optional) This will show unicode icon in front of the Moderator Username on your channel.
* Rude Word List: (Optional) Put rude words, system will automatically checking from chat, see Rude Word Action at below.
* Show Super Chat Only: (Optional) Receive super chats only.
* Display YouTube Chat on Right Side: (Optional) This will move chat that received from YouTube to the right side of the screen.
* Automatic Receive Chat: (Optional) When you started run /ytc start command, this will automatically receive chat from Livestream. Instead of run /ytc echo_start command.
* Remove Minecraft Color Code from Chat: (Optional) This will remove Minecraft Color Code (Section sign: §) from Livestream Chat to prevent color spamming.

# Command Usage
YouTube Chat supports the following commands in Minecraft:

`/ytc [start|stop|logout|echo_start|echo_stop|post]`

* start (profile): Starts the YouTube Chat service, connecting to the live chat of the signed in user. (Profile is optional, you can connected to different user account.)
* stop: Stops the YouTube Chat service.
* logout (profile): Stops the YouTube Chat service and clears saved credentials. (Profile is optional, you can logged out current user account.)
* echo_start: Starts echoing chat messages into Minecraft chat, for troubleshooting.
* echo_stop: Stops echoing chat messages into Minecraft chat.
* post: Post message into Live Stream Chat.