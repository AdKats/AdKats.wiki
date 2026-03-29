< [Home](Home) | [Next Page: User Roles and Permissions](User-Roles-and-Permissions) >

# Overview

Admin Toolset with a plethora of features, over 100 available in-game commands, and many customization options. AdKats focuses on making in-game admins more efficient and accurate at their jobs, with flexibility for almost any setup. Includes a cross-server ban enforcer with advanced enforcement features, metabans support, global admin management, cross-server player messaging, and the BFAdminCP 2.0+ for web-based control has been released. Designed for groups with high-traffic servers and many admins, but will function just as well for small servers.

> **AdKats v9 -- Procon v2 Only**
>
> This is the current version of AdKats, rewritten for **Procon v2**.
> For the legacy Procon v1 version, see the [`legacy`](../../tree/legacy) branch.

[![AdKats Thread](https://raw.githubusercontent.com/ColColonCleaner/AdKats/master/images/AdKats_Docs_Loadout.jpg)](https://myrcon.net/files/file/32-on-spawn-loadout-enforcer-for-infantryvehicles-adkatslrt/)

## Features

- **Extensive In-Game Commands.** Commands for player killing, kicking, punishing, banning, unbanning, moving, joining, whitelisting, messaging, etc, etc... Over 100 available in-game commands. Commands can be accessed from in-game, Procon's chat window, database, and from other plugins.
- **Customizable User Roles.** Custom user roles can be created for admins and players with each role given access to only the commands you want them to use. Default guest role is given to all players and can be edited to your desired specs. Roles and powers are automatically synced between servers so you only need to change user information once. Soldiers assigned to users will also keep their powers if they change their in-game names.
- **Setting sync between servers.** Changes to plugin settings are stored in the database and can be automatically synced between your Procon layers. Setting up new layers or switching layers is a breeze as the settings for existing servers are automatically imported on startup.
- **Infraction Tracking System.** Punish/forgive players for breaking rules on your servers. Everything is tracked so the more infractions they commit the worse their punishment automatically gets. Created so all players are treated equally based on their history, regardless of who is issuing punishments against them. Heavily customizable.
- **Player Reputation System.** Based on issued commands from and against players they can form a numeric reputation on the server. A local leaderboard for reputation is provided in the BFAdminCP.
- **Quick Player Report and Admin Call Handling with email support.** Notification system and quick handling features for all admin calls and player reports. Reports can be referenced by number for instant action. Automatic PBSS are triggered on reported players.
- **Orchestration and Server List Management.** Server reserved slots, spectator slots, autobalance whitelist through MULTIBalancer, ping kick whitelists, and several others can be automatically handled through the AdKats user list, role groups, and orchestration commands.
- **AdKats Ban Enforcer.** AdKats can enforce bans across all of your servers and can enforce on all identity metrics at the same time. System will automatically import bans from your servers, consolidating them in one place, and can import existing bans from the BF3 Ban Manager plugin's tables.
- **BF3/BF4 AntiCheat with Whitelist.** Battlelog stats can be polled for players in the server, issuing automatic bans for damage mods, aimbots, magic bullet, and several others. The LIVE system can detect damage mods and magic bullet from a single round of play. DPS checks are enabled by default, with others available after a few clicks.
- **Surrender Vote System.** When enabled, if players are stuck in their base with no options, they can vote to end the round with the current winning team as winner.
- **Auto-Surrender/Auto-Nuke System.** This uses ticket loss rates to detect where teams are on the map, specifically with how many flags are captured. If a team is being base-camped, it can either automatically end the round with current winner, or nuke the team who is causing the base-camp.
- **Automatic Updates.** AdKats automatically updates itself when stable releases are made, only requiring a Procon instance reboot to run updated versions. This can be disabled if desired, but is required if running TEST versions.
- **Ping Enforcer.** Automated kick system based on ping, with moving average calculation, modifiers based on time of day and server population, customizable messages, logged kicks, and manual ping options.
- **AFK Manager.** Automated kick system based on player AFK time, with manual kick command. Customizable durations, and option to ignore chat messages counting toward active time.
- **SpamBot with Whitelist.** SpamBot with options for simultaneous say, yell, and tell. Customizable intervals between each type of message, and ability to whitelist players/admins from seeing spambot messages. Rules can also be made map and mode specific.
- **Commander Manager.** Commanders can cause team imbalance when servers are in low population. This manager can forbid commanders before a certain player count is active.
- **Cross-Server Player Messaging.** Private conversations between players can operate not only within the same server, but will work between any online server in the database, and even between any AdKats supported game.
- **Admin Assistants.** When fully used this can turn your regular player base into a human autoadmin. Trusted players fill the gaps normal autoadmins don't see by utilizing the report system and keeping your server under control even when normal admins are offline.
- **Email Notification System.** Email addresses can be added to every user, and once enabled they will receive emails for player reports and admin calls.
- **TeamSpeak and Discord Integration.** AdKats can be connected to teamspeak or discord to apply perks and monitoring to players in VOIP.
- **Fuzzy Player Name Completion.** Fully completes partial or misspelled player names. Can also fetch players who have left the server, are in another server of yours on the same database, or have been in your servers at any point in time.
- **Player Muting.** Players can be muted if necessary, giving warnings and kicks if they talk. Automatic mute in specific cases like language can be orchestrated by other plugins like Insane limits.
- **Player Joining.** Player's squads can be joined via command, and locked squads can be unlocked for admin entry.
- **Player Locking.** Players can be locked from admin commands for a specific timeout, the main purpose is if a certain admin is handling them.
- **Player Assist.** The assist command lets any player join the weak team to help them out and squad up with friends without hurting server balance.
- **Yell/Say Pre-Recording.** Use numbers to reference predefined messages. Avoid typing long reasons or messages. e.g. /kill player 3
- **Server Rule Management.** Server rules can be listed, requests for rules logged, rules targeted at other players, and rules can be distributed between servers automatically. Rules can also be made map and mode specific.
- **External Controller API.** AdKats can be controlled from outside the game through systems like the BFAdminCP and through other plugins like Insane Limits.
- **TeamSwap.** Queued move system for servers that are consistently full, players can be queued to move to full teams once a slot opens.
- **Metabans Support.** When using ban enforcer all bans can be submitted to metabans and removed if the player is unbanned.
- **Editable In-Game Commands.** Command text, logging options, chat access types, and enable options can be edited to suit your needs.
- **Configurable automatic server restarts.** AdKats can automatically reboot your game server when it's empty.
- **Full Logging.** All admin activity is tracked via the database per your custom settings for every command, so holding your admins accountable for their actions is quick and painless.
- **Setting Lock.** The settings page in AdKats can be locked with a password.
- **Performance.** All actions, messaging, database communications, and command parsing take place on their own threads, minimizing performance impacts. However, AdKats is still almost the size of procon itself (logically anyway), and as such it's not suggested to run multiple instances of AdKats on a single procon layer.

[![AdKats Thread](https://raw.githubusercontent.com/ColColonCleaner/AdKats/master/images/AdKats_Docs_Thread.jpg)](https://myrcon.net/topic/459-advanced-in-game-admin-and-ban-enforcer-adkats/)

---

## Dependencies

![AdKats Dependencies](https://raw.githubusercontent.com/ColColonCleaner/AdKats/master/images/AdKats_Docs_Dependencies.jpg)

#### **1. A MySQL Database**

A MySQL database accessible from your Procon layer is required. AdKats checks the database for needed tables on connect.

**Getting a Database:** This plugin requires a MySQL database, and XpKiller's Stat logger plugin to operate. If you do not have an existing database and/or a Procon layer we suggest using EZRCON's hosting services.

**Database Hosting Suggestion:** [Branzone MySQL Databases](https://ezrcon.com/link.php?id=5)

**Procon Layer Hosting Suggestion:** [Branzone Procon Layers](https://ezrcon.com/link.php?id=6)

#### **2. XpKiller's "Procon Chat, GUID, Stats and Mapstats Logger" Plugin**

Stat logger was used for years before AdKats came on the scene so that database structure is used as a base for this plugin. AdKats will only run properly if pointed at the same database that your stat logger plugins are connected to, and also only when stat logger is running on all the servers you plan to install AdKats on. Running AdKats on the same layers as your stat logger instances for each server will ensure these conditions are met.

The latest universal version of XpKiller's Stat Logger can be downloaded from here: [Procon Chat, GUID, Stats and Mapstats Logger](https://myrcon.net/topic/162-chat-guid-stats-and-mapstats-logger-1003/)

The BF3 only version of stat logger CAN be used with AdKats if you don't want to lose your old data, but is not advised.

#### **3. Web Request Access**

AdKats uses web statistics and requests to manage players types, hack detection, user lists, and updates. The list of domains/sub-domains AdKats must be able to access for proper function are documented below in the "Web Requests" section. Whitelist these domains in your layer firewall if they cannot be accessed.

---

## Installation

![AdKats Install](https://raw.githubusercontent.com/ColColonCleaner/AdKats/master/images/AdKats_Docs_Install.jpg)

**WARNINGS. Read these before install.**

**Running AdKats on a Linux environment is not advised or fully supported.** Testing on linux environments has been limited for AdKats. Some issues have been mitigated, namely issues with connecting over HTTPS for plugin documentation, updates, and startup, but this was necessary because the plugin wouldn't start otherwise. However, beyond that there has been very little full fledged testing on linux environments for this plugin, and there are so many facets of the plugin now I cannot guarantee functionality on that platform.

**DO NOT run more than one instance of AdKats on a single procon layer at the same time.** Procon provides the ability to have a single layer monitor multiple servers at the same time, which is normally a good thing. However, over the years AdKats has grown larger than procon itself logic-wise and running multiple instances of AdKats on the same process can result in heavy performance issues and instability. Do not use procon's multiple-server-per-layer functionality unless only ONE of the servers on the layer has AdKats running. Each server should have its own dedicated layer when using this plugin. Splitting off AdKats into its own admin tool separate from procon has been brought up many times but the effort required at this point would not be worth the benefit.

**INSTALL INSTRUCTIONS.**

1. **Install XpKiller's Stat logger plugin.** Download and install the latest universal version of XpKiller's [Procon Chat, GUID, Stats and Mapstats Logger](https://myrcon.net/topic/162-chat-guid-stats-and-mapstats-logger-1003/). Make sure stat logger is running without error for a few minutes after its own installation BEFORE you attempt to do anything with AdKats installation. It needs to add an entry to the tbl_server table before AdKats can properly start up. If you are already running the BF3 only version of stat logger, that is fine, but the universal version is preferred for full functionality.
2. **GO BACK TO STEP 1 AND INSTALL STAT LOGGER.** Far too many people have posted issues because they refuse to follow instructions. DO NOT attempt to install AdKats until stat logger is running without issue.
3. **Set up the database.** Run the contents of the [AdKats Database Setup Script](https://raw.github.com/ColColonCleaner/AdKats/master/adkats.sql) on your database, on the same schema stat logger uses. You can do this via PHPMyAdmin or through a client such as MySQL Workbench, either will work just fine. You can use the same database/schema for all of your servers, you don't need a separate database for each server. **WARNING: If you already have AdKats installed and running this script will completely wipe your existing data for the plugin and all of your settings.** The script must be run by an account with permissions to create **tables, triggers, and stored procedures**.
4. **Download the plugin.** Download the [Latest Stable Release of AdKats](https://myrcon.net/files/file/30-advanced-in-game-admin-and-ban-enforcer-adkats/). If you want to try the latest features/fixes which aren't part of the stable release yet then just use the /pupdate command once your instance of AdKats is running, then reboot your procon layer.
5. **Add the plugin to Procon.** Add the plugin file (AdKats.cs) to Procon as you would any other, in either the plugins/BF3 or plugins/BF4 folder depending on which game your layer is running on. No other files are required on the layer side, only the AdKats.cs file in the proper location according to your game.
6. **Enter database credentials.** All database connection information must be entered in the settings tab before AdKats can run. The plugin must be able to create/modify/use tables and their data. Using the same credentials as your stat logger plugin should be sufficient.
7. **Enable AdKats.** AdKats will confirm all dependencies and show startup information in the console. If startup completes and says the plugin is running then all is well. AdKats will automatically update itself with new stable patches and releases. If you want to update manually just use the /pupdate command. Enjoy your new admin tool!

If you have any problems installing AdKats please let me know on the MyRCON forums or on Github as an issue and I'll respond promptly.

---

## FAQ

![AdKats FAQ](https://raw.githubusercontent.com/ColColonCleaner/AdKats/master/images/AdKats_Docs_FAQ.jpg)

- **'You have an error in your SQL syntax' error when running the setup SQL script.** This error is due to an issue with the latest version of PHPMyAdmin, not a database or script problem. Please use another tool such as MySQL Workbench or a previous version of PHPMyAdmin to run this script and it will execute without issue. The following error: #1064 - You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'REPLACE INTO `adkats_commands` VALUES(75, 'Active', 'player_pm_reply', 'Unable',' at line 3
- **Other troubles running the setup SQL script.** If this happens it is most likely your database provider has restricted your access to create triggers, stored procedures, or both. These elements are required for AdKats to properly function, and thus it cannot be run without them. Please talk with your database provider and gain access to creation of stored procedures and triggers.
- **"Stat logger tables missing" on first run after setting up the plugin.** Confirm you have run the stat logger plugin on the same layer and it is functioning without error. If it is, try rebooting your layer.
- **Suggest more for this list if you run across them.**
