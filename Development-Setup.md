# Workspace Setup
Clone this repository, and open a terminal to the root directory, then run the gradlew setupDecompWorkspace task:

`gradlew setupDecompWorkspace`

Build the jar:

`gradlew build`

A single `YouTubeChat-modversion-mcversion.jar` file will be output to build/libs.

# build.gradle setting
At the moment, I've downloaded all dependencies into `.dependencies` folder to prevent libraries conflict in the development workspace.

You need to change directory manually before setting up workspace or build the project.

In build.gradle replaces `M:/Modding/YouTubeChat/mcversion/.dependencies` to `your-workspace/.dependencies`

# Eclipse Setup
Run the following gradle task:

`gradlew eclipse`

# Intellij Idea Setup
If you have Intellij Idea installed and plan to use it for development, perform these steps to setup the project directory.

1. Run the following gradle task:

`gradlew idea`

2. Open the project folder with Intellij, and import the Gradle project when prompted.
3. Make sure you have the 1.8 JDK configured (File->Project Structure->SDKs).
4. Select Run -> Edit Configurations:

* There should be two configurations - Minecraft Client and Minecraft Server.
* Edit the Minecraft Client configuration.
* Go to the Use classpath of a module field
* Select the module ending with _main.
* Ensure a valid JRE is selected.

5. Run the Minecraft Client configuration. Minecraft should open. You may Debug as well.

# API
To use YouTube Chat, copy the jar into the libs folder of your Forge directory. Regenerate the project with gradle, or manually add a dependency to the jar in the project settings.

Add "youtube_chat" to the dependencies field in mcmod.info, e.g.:

`"dependencies": ["youtube_chat"]`

Get an instance of the YouTubeChatService interface:

`YouTubeChatService service = YouTubeChat.getService();`