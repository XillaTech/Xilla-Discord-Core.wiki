To properly setup your bot, you will need to make sure the bot token, bot name, embed color, and bot activity are all set in the settings.json configuration file.<br>

If you are running the bot on it's own, it will prompt you with a command line based installer script. <br>

If you are running the bot as a bungee or spigot plugin, you will need to navigate to /plugins/DiscordCore/settings.json and edit it with your favorite text editor.<br>

**Make sure to turn the bot off when editing any settings files!**<br>

Once your bot is online, you will need to give yourself access to core-admin features. This can be done via the user manager command, or the group manager command. You can run these commands through console to give yourself access to the commands.<br>

Command: -um (guild id) add (permission) (user id or user tag)<br>
Standalone: um 605983021501382656 add core.* Tobias S.#7033<br>
Spigot/Bungee: /discordcore um 605983021501382656 add core.* 146463109727387648<br><br>

# Commands <br>
 Help - Get your available commands<br>
 End - (core.end) Shutdown the bot<br>
 Restart - (core.end) Soft-restart the bot<br>
 Module - (core.module) View where to get more modules<br>
 UserManager - (staff.admin) Manage your users permissions<br>
 GroupManager - (staff.admin) Manage your groups permissions<br>
 Template - (core.builder) Manage/Create template commands<br>
 Settings - (core.settings) Manage the bot's settings. This allows them to see your bot token.<br>
 Embed - (embed.use) Create an embedded message<br>
 EmbedManager - (core.embedmanager) Manage the bots embeds<br>
 CoreInfo - (core.coreinfo) View the bot's core information<br><br>

# Permissions <br>
 core.admin - Used for core-admin access to certain commands<br>
 core.* - Give access to all core-admin functions. This allows them to see your bot token using the settings system.<br>