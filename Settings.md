< [Home](Home) | [Previous: Commands](Commands) >

# Settings

This page covers all AdKats plugin settings organized by section.

![AdKats Settings](https://raw.githubusercontent.com/ColColonCleaner/AdKats/master/images/AdKats_Docs_Settings.jpg)

---

## 0. Instance Settings

- **'Auto-Enable/Keep-Alive'** - When this is enabled, AdKats will auto-recover from shutdowns and auto-restart if disabled.
- **'Lock Settings - Create Password'** - Lock settings with a new created password. Must be greater than 5 characters.
- **'Lock Settings'** - Lock settings with the existing settings password.
- **'Unlock Settings'** - Unlock settings with the existing settings password.

---

## 1. Server Settings

- **'Setting Import'** - Enter an existing server ID here and all settings from that instance will be imported here. Settings on this instance will be overwritten.
- **'Server ID (Display)'** - ID of this server. Automatically set by the database.
- **'Server IP (Display)'** - IP address and port of this server. Automatically set by Procon.
- **'Server Round (Display)'** - The current round number as determined by the extended round statistics log.
- **'Server Game (Display)'** - Game version of this server as recognized by AdKats. Automatically set by Procon.
- **'Low Population Value'** - Number of players at which the server is deemed 'Low Population'. Server is considered 'Medium Population' when the number of players is between the low and high population values.
- **'High Population Value'** - Number of players at which the server is deemed 'High Population'. Server is considered 'Medium Population' when the number of players is between the low and high population values.
- **'Automatic Server Restart When Empty'** - Enable/Disable automatically rebooting the server when it is empty. Automatically accounts for seeder players.
- **'Automatic Restart Minimum Uptime Hours'** - When automatically rebooting the server, this is the minimum number of hours that the server must be online before the automatic reboot is triggered.
- **'Automatic Procon Reboot When Server Reboots'** - Only enable this setting if you have procon set up on a service which automatically reboots if it crashes. This setting will cause procon to kill its own process shortly after the server is rebooted.

---

## 2. MySQL Settings

- **'MySQL Hostname'** - Hostname of the MySQL server AdKats should connect to.
- **'MySQL Port'** - Port of the MySQL server AdKats should connect to. Most of the time it's 3306.
- **'MySQL Database'** - Database name AdKats should use for storage. Creation script given in database section.
- **'MySQL Username'** - Username of the MySQL server AdKats should connect to.
- **'MySQL Password'** - Password of the MySQL server AdKats should connect to.

---

## 3. User Settings

- **'Add User'** - Add a user to the user list by entering their unique username here.
- ***User Email*** - Current stored email address of the listed user.
- ***User Expiration*** - Date that the user will revert to Default Guest role.
- ***User Notes*** - Any notes that are logged for the user.
- ***User Role*** - Current role of the listed user.
- ***Delete User?*** - Type delete in this line to delete the listed user.
- ***Add Soldier?*** - Type a logged soldier name in this line to connect it to the listed user. Unique soldiers cannot be connected to more than one user at a time.
- ***Delete Soldier?*** - Type delete in this line to remove the listed soldier connection from the user.

---

## 3-2. Special Player Display

- ***Special Player Group Name* (Display)** - Displays all players specifically assigned the given group for either all servers or this server specifically.

---

## 3-3. Verbose Special Player Display

- ***Verbose Special Player Group Name* (Display)** - Displays all players assigned to a group, even if they aren't specifically assigned to it. For example admins would be included in this list if you are automatically assigning reserved slot to admins. Many things can cause players to be assigned groups, and this section displays the final result.

---

## 4. Role Settings

- **'Add Role'** - Type a new role name in this line to add a new role. Role names must be unique.

Listed below "Add Role" are all the command assignments for each role. Change Allow/Deny for each command for the different user roles to control their access. Type delete in the "delete?" line to delete the user role. When a user role is deleted, all users on that role are changed to the Default Guest role. You cannot delete the Default Guest role. Commands that are classified as admin commands (commands that when enabled will make a role be considered admin), show up in the list with [ADMIN] next to them. Commands that are causing a role to be considered admin will have a '<---' next to the command, so it's easy to find those commands in the list.

---

## 4-2. Role Group Settings

Listed in this section is an entry for each possible special player group, on every role in your role list. Setting 'Assign' to any entry will place all users/soldiers under that role on the selected special player group. Some groups may be forced to 'Assign' by other options you've set around AdKats, for example if you've fed reserved slots for admins that group is force assigned for all admin roles.

---

## 5. Command Settings

- **'Minimum Required Reason Length'** - The minimum length a reason must be for commands that require a reason to execute. This only applies to admin commands.
- **'Minimum Report Handle Seconds'** - The minimum number of seconds before a report can be acted on by admins using report ID.
- **'Minimum Minutes Into Round To Use Assist'** - The number of minutes that a round needs to be active before players are allowed to use the !assist command.
- **'Maximum Temp-Ban Duration Minutes'** - The maximum number of minutes that a temp-ban can be issued for.
- **'Countdown Duration before a Nuke is fired'** - When an admin or the auto-nuke system issues a nuke on the server, this is the number of seconds warning that the server is given before the nuke is actually fired.
- **'Allow Commands from Admin Say'** - When this is enabled, all admins with procon access have unrestricted access to all enabled commands through procon's chat tab. When issuing commands through procon's chat tab, the commands must be prefixed with a / for them to work.
- **'Bypass all command confirmation -DO NOT USE-'** - Disables all command confirmation. Do not use this setting unless you want to kick/ban the wrong people.
- **'External plugin player commands'** - List of commands from other plugins (with prefixes) that general players can access. Currently used for the help command.
- **'External plugin admin commands'** - List of commands from other plugins (with prefixes) that admins can access. Currently used for the help command.
- **'Command Target Whitelist Commands'** - List of commands that will be blocked when attempted to issue on players which have the command target whitelist group.

---

## 6. Command List

- ***Active*** - Globally disable or enable the given command.
- ***Logging*** - Set whether usage of this command is logged. All commands log by default.
- ***Text*** - Globally change the in-game text for this command. Command text must be unique.
- ***Access Method*** - The method that must be used to access this command from in-game. Options are 'Any', 'AnyHidden', 'AnyVisible', 'GlobalVisible', 'TeamVisible', and 'SquadVisible'.

---

## 7. Punishment Settings

- **'Punishment Hierarchy'** - List of punishments in the order you want them to be issued on players. Index in the list is the action taken at that number of infraction points. The default hierarchy is only an example list containing the available options, you should customize it for your server.
- **'Combine Server Punishments'** - Whether to make punishes from all servers on the connected database affect players on this server. Default is false.
- **'Automatic Forgives'** - Whether to enable automatic forgives on players who have infractions on the current server. These automatic forgives are given after they have clean play for a defined amount of time. By default auto-forgives start a month after last punishment, and every 2 weeks thereafter.
- **'Automatic Forgive Days Since Punished'** - The number of days since last punished required for an automatic forgive to be issued. Default is 30 days.
- **'Automatic Forgive Days Since Forgiven'** - The number of days since last forgiven required for an automatic forgive to be issued. Default is 14 days.
- **'Only Kill Players when Server in low population'** - When server population is below 'Low Population Value' only kill players so server does not empty. Player infraction points will be incremented normally.
- **'Use IRO Punishment'** - Whether the IRO punishment described in the infraction tracking docs will be used.
- **'IRO Timeout Minutes'** - Number of minutes after a punish that IRO status expires for the next punish.
- **'IRO Punishment Overrides Low Pop'** - When punishing players if a player gets an IRO punish it will ignore whether server is in low population or not.
- **'IRO Punishment Infractions Required to Override'** - Minimum number of infraction points a player must have for IRO punishments to override low population actions.

---

## 8. Email Settings

- **'Send Emails.'** - Whether sending emails will be enabled.
- **'Use SSL?'** - Whether SSL will be used for connection to the SMTP server.
- **'SMTP-Server address.'** - Address of the SMTP server.
- **'SMTP-Server port.'** - Port to use for the SMTP server.
- **'Sender address.'** - The email address used to send all emails.
- **'SMTP-Server username.'** - The username used to authenticate into the SMTP server.
- **'SMTP-Server password.'** - The password used to authenticate into the SMTP server.
- **'Custom HTML Addition.'** - Custom HTML to add to the end of each email. String replacements include: %player_id%, %player_name%, %player_guid%, %player_pbguid%, %player_ip%
- **'Extra Recipient Email Addresses.'** - List of all extra email addresses beside user email addresses that you would like to blast.
- **'Only Send Report Emails When Admins Offline.'** - Only send report notification emails when there are no admins in the server.

---

## 8-2. PushBullet Settings

- **'Send PushBullet Reports'** - Whether to enable the PushBullet integration for AdKats reports against players.
- **'PushBullet Access Token'** - The access token required for sending notes through the PushBullet service.
- **'PushBullet Note Target'** - Either Private or Channel. Private messages are to a specific person, channel messages need a separate channel tag.
- **'PushBullet Channel Tag'** - If Channel is chosen for the note target this setting takes the required tag to identify which channel to use.
- **'Only Send PushBullet Reports When Admins Offline'** - When this is enabled AdKats will only use the PushBullet system when there are no admins in the server.

---

## 9. TeamSwap Settings

- **'Ticket Window High'** - When either team is above this ticket count, nobody (except admins) will be able to use TeamSwap.
- **'Ticket Window Low'** - When either team is below this ticket count, nobody (except admins) will be able to use TeamSwap.

---

## A10. Admin Assistant Settings

- **'Enable Admin Assistants'** - Whether admin assistant statuses can be assigned to players.
- **'Minimum Confirmed Reports Per Month'** - How many confirmed reports the player must have in the past month to be considered an admin assistant.
- **'Enable Admin Assistant Perk'** - Whether admin assistants will get the TeamSwap perk for their help.
- **'Use AA Report Auto Handler'** - Whether the internal auto-handling system for admin assistant reports is enabled.
- **'Auto-Report-Handler Strings'** - List of trigger words/phrases that the auto-handler will act on. One per line.

---

## A11. Player Mute Settings

- **'On-Player-Muted Message'** - The message given to players when they are muted by an admin.
- **'On-Player-Killed Message'** - The message given to players when they are killed for talking in chat after muting.
- **'On-Player-Kicked Message'** - The message given to players when they are kicked for talking more than X times in chat after muting.
- **'# Chances to give player before kicking'** - The number of chances players get to talk after being muted before they are kicked. After testing, 4 appears to be the perfect number, but change as desired.
- **'Ignore commands for mute enforcement'** - Whether to ignore commands when enforcing mute status on a player.

---

## A12. Messaging Settings

- **'Display Admin Name in Action Announcement'** - When players are kicked or banned from the server, the whole server is told. This changes whether the message includes the acting admin name.
- **'Display New Player Announcement'** - Whether to inform admins when a player joins the server for the first time. This message is displayed when the player actually spawns.
- **'Display Player Name Change Announcement'** - Whether to inform admins when a player joins the server with a changed name, or a changed clan tag.
- **'Display Targeted Player Left Notification'** - Whether to inform admins when a player they acted on leaves the server.
- **'Display Ticket Rates in Procon Chat'** - Whether to display team ticket loss/gain rates in the Procon chat tab. Useful for setting values in auto-surrender. This also includes flag estimates for conquest, and estimations of the winning team based on current ticket loss rates.
- **'Inform players of reports against them'** - Whether to inform players when someone reports them.
- **'Player Inform Exclusion Strings'** - List of words or phrases that will cancel informing reported players. For example, use if you don't want players to know if someone reports them with "hack", or "cheat" in the message.
- **'Inform reputable players of admin joins'** - Whether to tell reputable players that an admin joins the server.
- **'Inform admins of admin joins'** - Whether to tell admins that an admin joins the server.
- **'Yell display time seconds'** - The time in seconds that yell messages will be displayed.
- **'Pre-Message List'** - List of messages mapped to IDs that can be used in action commands. e.g. !kill mustardman 23. The !whatis command can be used to check what each ID means.
- **'Require Use of Pre-Messages'** - Whether using pre-messages in commands is required instead of custom messages.
- **'Use first spawn message'** - Whether to use the first spawn message for players.
- **'First spawn message text'** - Message to send players when they first spawn in the server. Uses tell.
- **'Use First Spawn Reputation and Infraction Message'** - Whether to inform players of their current server reputation and infraction count after the first spawn message is shown.
- **'Use Perk Expiration Notification'** - Whether to tell players that they have perks which are expiring soon. This message is sent when they first spawn into the server.
- **'Perk Expiration Notify Days Remaining'** - The number of days before their perks expire that the notification messages start showing.

---

## A12-2. SpamBot Settings

To bypass any whitelist (aside from the admin whitelist), simply add [whitelistbypass] to the start of any spambot message to make it always display that message. You can also add any map or mode combination to the start of a spambot message to make it specific to that map/mode combination. The mode or map needs to be the exact name as displayed in the procon maplist tab. Examples are below:

- Operation Metro 2014/Conquest Large/This is my first message which shows on conquest metro only.
- Operation Locker/Rush/[whitelistbypass]This is my second message which shows on locker rush only, and will bypass whitelist.
- CTF/This is my third message that shows on capture the flag, regardless of map.
- Zavod 311/[whitelistbypass]This is my fourth message which shows on zavod, regardless of game mode, and will bypass whitelist.
- This is my fifth message which shows on every map and mode.

**Setting List:**

- **'SpamBot Enable'** - Whether to enable the SpamBot.
- **'SpamBot Say List'** - List of messages to send to the server as SAY.
- **'SpamBot Say Delay Seconds'** - The number of seconds between each SAY message is sent.
- **'SpamBot Yell List'** - List of messages to send to the server as YELL.
- **'SpamBot Yell Delay Seconds'** - The number of seconds between each YELL message is sent.
- **'SpamBot Tell List'** - List of messages to send to the server as TELL.
- **'SpamBot Tell Delay Seconds'** - The number of seconds between each TELL message is sent.
- **'Exclude Admins and Whitelist from Spam'** - Whether to exclude admins and whitelisted players from seeing any messages sent from the SpamBot.

---

## A12-3. Battlecry Settings - Thanks WDF

- **'Player Battlecry Volume'** - How 'loud' the player's battlecry will be. Options are Disabled, Say, Yell, and Tell.
- **'Player Battlecry Max Length'** - The maximum number of characters in a battlecry message. Cannot be less than 20 or more than 300.
- **'Player Battlecry Denied Words'** - List of case-insensitive words that are not allowed in battlecry messages. The !setbattlecry command available to admins overrides this list.

---

## A12-4. All-Caps Chat Monitor

- **'Use All Caps Limiter'** - Toggles the all caps limiter on or off.
- **'All Caps Limiter Only Limit Specified Players'** - When enabled this will make the all caps monitor not look at the entire server, instead only looking at a few choice players assigned the all caps blacklist special player group.
- **'All Caps Limiter Character Percentage'** - The percentage of characters in a given message that must be all caps before the message is considered all caps. This ignores numbers and special characters, so #%28THIS99/$ would be considered 100% all caps.
- **'All Caps Limiter Minimum Characters'** - Minimum length a message needs to be before the all-caps system will examine it.
- **'All Caps Limiter Warn Threshold'** - The number of all caps messages before the player is warned in chat about the limitation. This value must be less than the kill threshold.
- **'All Caps Limiter Kill Threshold'** - The number of all caps messages before the player is killed.
- **'All Caps Limiter Kick Threshold'** - The number of all caps messages before the player is kicked. This value must be greater than the kill threshold.

---

## A13. Banning Settings

- **'Use Additional Ban Message'** - Whether to have an additional message append on each ban.
- **'Additional Ban Message'** - Additional ban message to append on each ban. e.g. "Dispute at www.yourclansite.com"
- **'Procon Ban Admin Name'** - Admin name that will be used for bans filed via procon.

---

## A13-2. Ban Enforcer Settings

- **'Use Ban Enforcer'** - Whether to use the AdKats Ban Enforcer.
- **'Ban Enforcer BF4 Lenient Kick'** - On BF4 a lot of players use DICE's new in-game server browser. The bad part of this is that nobody can see kick or ban reasons, they aren't displayed on the game UI. This setting allows the ban enforcer to spam a player with say and yell messages before they are ejected from the server so they know why they were banned. This comes with the side effect that people joining back after being banned may have a few seconds to use the chat window before they are ejected again. After 2 re-join attempts the lenient kick is automatically removed though, so people who take advantage of this should be handled regardless. Despite the handling, this setting is opt-in instead of opt-out.
- **'Enforce New Bans by NAME'** - Whether to use a player's name to ban them. (Insecure, players can change their names)
- **'Enforce New Bans by GUID'** - Whether to use a player's EA GUID to ban them. (Secure, players cannot change their GUIDs)
- **'Enforce New Bans by IP'** - Whether to use a player's IP Address to ban them. (Somewhat secure, experienced players can change their IP, and IP bans can hit multiple players.)
- **'Use Metabans?'** - Whether to use metabans functionality when banning/unbanning in ban enforcer.
- **'Metabans Username'** - Username for authentication to your metabans account.
- **'Metabans API Key'** - API Key for your metabans account.
- **'Metabans Filter Strings'** - List of case-insensitive words/strings that must be in a ban message for it to be posted to metabans.

---

## A13-3. Mini Ban Management

- **'NAME Ban Count'** - How many NAME bans are currently being enforced by AdKats Ban Enforcer.
- **'GUID Ban Count'** - How many EA GUID bans are currently being enforced by AdKats Ban Enforcer.
- **'IP Ban Count'** - How many IP bans are currently being enforced by AdKats Ban Enforcer.
- **'Ban Search'** - Enter a full or partial player name here and AdKats will display all ACTIVE matching bans.

---

## A14. External Command Settings

- **'AdKatsLRT Extension Token'** - Usable with AdKatsLRT - On Spawn Loadout Enforcer plugin. Once that plugin is purchased, the token can be placed here for automatic install/updates.

---

## A15. VOIP Settings

- **'Server VOIP Address'** - String that will be sent to players using the VOIP command.

---

## A16. Orchestration Settings

- **'Feed MULTIBalancer Whitelist'** - When enabled, the multibalancer whitelist special player group is used to feed MULTIBalancer's player whitelist.
- **'Automatic MULTIBalancer Whitelist for Admins'** - When enabled, all admins in your User List will be given whitelist from balance in MULTIBalancer.
- **'Feed MULTIBalancer Even Dispersion List'** - When enabled, the dispersion blacklist special player group is used to feed MULTIBalancer's even dispersion list.
- **'Feed TeamKillTracker Whitelist'** - When enabled, the TeamKillTracker whitelist special player group is used to feed TeamKillTracker's player whitelist.
- **'Automatic TeamKillTracker Whitelist for Admins'** - When enabled, all admins in your User List will be given an automatic TeamKillTracker whitelist.
- **'Feed Server Reserved Slots'** - When enabled, players in the reserved slot special player group will be given a reserved slot. Any modifications of the reserved slot list outside of Adkats will be erased.
- **'Automatic Reserved Slot for Admins'** - When enabled, all admins in your User List will be given a reserved slot.
- **'Automatic VIP Kick Whitelist for Admins'** - When enabled, all admins in your User List will be given a VIP kick whitelist.
- **'Feed Server Spectator List'** - When enabled, the server's spectator list will include all players given the spectator whitelist special player group.
- **'Automatic Spectator Slot for Admins'** - When enabled, all admins in your User List will be given a spectator slot.
- **'Feed Stat Logger Settings'** - When enabled, stat logger is fed settings appropriate for AdKats, including correct database time offset, instant chat logging, etc. The following settings are sent to stat logger when using this option:
    - "Servertime Offset" (TIME OFFSET CONVERSION TO UTC TIME)
    - "Enable Chatlogging?" "Yes"
    - "Instant Logging of Chat Messages?" "Yes"
    - "Enable Statslogging?" "Yes"
    - "Enable Weaponstats?" "Yes"
    - "Enable KDR correction?" "Yes"
    - "MapStats ON?" "Yes"
    - "Session ON?" "Yes"
    - "Save Sessiondata to DB?" "Yes"
    - "Log playerdata only (no playerstats)?" "No"
    - "Enable Live Scoreboard in DB" is forced on at all times.
- **'Post Stat Logger Chat Manually'** - Sometimes stat logger chat upload glitches and stops, this overrides that posting and uploads all chat to the database through the AdKats script instead.
- **'Post Server Chat Spam'** - Whether to include server spam messages when posting stat logger chat manually.
- **'Exclude Commands from Chat Logs'** - Whether to exclude messages containing commands from being stored in the database.
- **'Banned Tags'** - List of clan tags which will cause players to be banned from the server.

---

## A17. Round Settings

- **'Round Timer: Enable'** - When enabled, rounds will be limited to X minutes.
- **'Round Timer: Round Duration Minutes'** - Number of minutes that the round will last before the current winning team wins (Will only work correctly in conquest/domination at the moment).

---

## A18. AntiCheat Settings

- **'Use LIVE Anti Cheat System'** - The LIVE AntiCheat system looks at active statistics and between round statistics to bolster the abilities of the AntiCheat script. The only downside to this is that it issues more requests to battlelog.
- **'LIVE System Includes Mass Murder and Aimbot Checks'** - When this is enabled then the LIVE system will also act on players using active stats mid-round. Players are acted on if they kill a very large amount of people in a short period of time (standard mass-murder), or if they have an extremely high headshot/kill ratio with non-sniper weapons. The stats used here are leaps and bounds above normal, so they should only trigger for the most blatant hacks, however this is still disabled by default.
- **'AntiCheat: DPS Checker: Ban Message'** - Message prefix to use when banning for damage mod.
- **'AntiCheat: HSK Checker: Enable'** - Whether the Aimbot portion of the AntiCheat system is enabled.
- **'AntiCheat: HSK Checker: Trigger Level'** - The headshot/kill ratio for automatic weapons that will trigger a ban. 100 kills minimum to trigger. After 3 months of testing, we suggest setting between 50 and 70 depending on the severity you want to enforce. You will get some false positives down near 50 but will catch many more aimbotters, setting near 70 will not result in false positives but also won't catch as many bots.
- **'AntiCheat: HSK Checker: Ban Message'** - Message prefix to use when banning for high HSK.
- **'AntiCheat: KPM Checker: Enable'** - Whether the KPM portion of the AntiCheat system is enabled.
- **'AntiCheat: KPM Checker: Trigger Level'** - Kills-per-minute with any included weapon that will trigger the ban.
- **'AntiCheat: KPM Checker: Ban Message'** - Message prefix to use when banning for high KPM.

---

## A19. Server Rules Settings

You can add any map or mode combination to the start of a rule to make it specific to that map/mode combination. The mode or map needs to be the exact name as displayed in the procon maplist tab. Examples are below:

- Operation Metro 2014/Conquest Large/This is my first rule which shows on conquest metro only.
- Operation Locker/Rush/[whitelistbypass]This is my second rule which shows on locker rush only, and will bypass whitelist.
- CTF/This is my third rule that shows on capture the flag, regardless of map.
- Zavod 311/[whitelistbypass]This is my fourth rule which shows on zavod, regardless of game mode, and will bypass whitelist.
- This is my fifth rule which shows on every map and mode.

**Setting List:**

- **'Rule Print Delay'** - Delay in seconds after rules are requested that they start being sent to the player.
- **'Rule Print Interval'** - Delay in seconds between each rule being sent to the player.
- **'Server Rule List'** - List of rules for the server. Raw text can be used here, or alternatively pre-message IDs.
- **'Server Rule Numbers'** - Whether to include rule numbers at the beginning of each line during rule printing.
- **'Yell Server Rules'** - Whether to send rules in both yell and say to players.

---

## B20. AFK Settings

- **'AFK System Enable'** - Whether to enable the AFK management system.
- **'AFK Ignore Chat'** - Events are used to cancel AFK timeout for players. When this is enabled, players just sitting in the spawn screen chatting will be kicked. They must play in order to stay in the server.
- **'AFK Auto-Kick Enable'** - Whether to automatically kick or not. When disabled the afk command must be used for kicking afk players.
- **'AFK Trigger Minutes'** - The number of minutes a player can do nothing before being considered AFK.
- **'AFK Minimum Players'** - Minimum number of players that must be in the server before the system will kick AFK players.
- **'AFK Ignore User List'** - Whether to ignore all users on the user list.
- **'AFK Ignore Roles'** - Visible when not ignoring all users on the user list. List the role keys that will be ignored.

---

## B21. Ping Enforcer Settings

- **'Ping Enforcer Enable'** - Whether to enable the Ping Enforcer.
- **'Current Ping Limit (Display)'** - The current ping limit based on all the settings below, showing the formula for how it was calculated.
- **'Ping Moving Average Duration sec'** - The amount of time that should be used to average the player pings. Default is a 3 minute window.
- **'Ping Kick Low Population Trigger ms'** - The minimum ping that will trigger a kick in low population.
- **'Ping Kick Low Population Time Modifier'** - 24 lines, one for each hour of the day. Positive numbers will add to the current ping limit at this population level, negative numbers will take away from it.
- **'Ping Kick Medium Population Trigger ms'** - The minimum ping that will trigger a kick in medium population.
- **'Ping Kick Medium Population Time Modifier'** - 24 lines, one for each hour of the day. Positive numbers will add to the current ping limit at this population level, negative numbers will take away from it.
- **'Ping Kick High Population Trigger ms'** - The minimum ping that will trigger a kick in high population.
- **'Ping Kick High Population Time Modifier'** - 24 lines, one for each hour of the day. Positive numbers will add to the current ping limit at this population level, negative numbers will take away from it.
- **'Ping Kick Full Population Trigger ms'** - The minimum ping that will trigger a kick in full population.
- **'Ping Kick Full Population Time Modifier'** - 24 lines, one for each hour of the day. Positive numbers will add to the current ping limit at this population level, negative numbers will take away from it.
- **'Ping Kick Minimum Players'** - The minimum number of players that must be in the server before ping kicks will happen.
- **'Kick Missing Pings'** - Whether to kick players for having missing ping.
- **'Attempt Manual Ping when Missing'** - If the server does not provide the player a ping, attempt to fetch their ping manually using the Procon instance.
- **'Ping Kick Ignore User List'** - Whether to ignore all users on the user list.
- **'Ping Kick Ignore Roles'** - List the role keys that will be ignored. e.g. full_admin, guest_default.
- **'Ping Kick Message Prefix'** - Custom message to be displayed in ping kicks.
- **'Display Ping Enforcer Messages In Procon Chat'** - Used to enable/disable the display of ping warning messages in the procon chat tab. Kicks for ping are still displayed when this is disabled, but messages for ping spikes and ping being over the limit are not displayed.

---

## B22. Commander Manager Settings

- **'Commander Manager Enable'** - Whether to enable the Commander Manager.
- **'Minimum Players to Allow Commanders'** - Commanders will be automatically kicked when attempting to join with active player count less than this value. Existing commanders will be kicked if player count drops below 75% of this value.

---

## B23. Player Locking Settings

- **'Player Lock Manual Duration Minutes'** - When locking players via command, they will be locked for the given duration in minutes.
- **'Automatically Lock Players on Admin Action'** - When a player is acted on by an admin, they will be automatically locked from action by other admins.
- **'Player Lock Automatic Duration Minutes'** - When automatically locking players, they will be locked for the given duration in minutes.

---

## B24. Surrender Vote Settings

- **'Surrender Vote Enable'** - Whether to enable the Surrender Vote System.
- **'Percentage Votes Needed for Surrender'** - Percentage of a team required for surrender vote to complete.
- **'Minimum Player Count to Enable Surrender'** - The minimum number of players that must be in the server for a surrender vote to be allowed.
- **'Minimum Ticket Gap to Surrender'** - The minimum difference in tickets between teams for a surrender vote to be allowed.
- **'Enable Required Ticket Rate Gap to Surrender'** - Whether to require a minimum ticket loss/gain rate between teams before a surrender vote is allowed. Use 'Display Ticket Rates in Procon Chat' in section A12 to monitor ticket loss/gain rates.
- **'Minimum Ticket Rate Gap to Surrender'** - The minimum difference in ticket rates between teams for a surrender vote to be allowed.
- **'Surrender Vote Timeout Enable'** - Whether to enable a timeout on the surrender vote. After this timeout all votes will be removed, and the surrender vote will be stopped.
- **'Surrender Vote Timeout Minutes'** - The number of minutes after surrender vote start that it will time out and remove all votes.

---

## B25. Auto-Surrender Settings

- **'Auto-Surrender Enable'** - Whether to enable the Auto-Surrender System. When enabled, all below values must be contained in a round for it to trigger an automatic round surrender.
- **'Auto-Surrender Use Optimal Values for Metro Conquest'** - If you are running Metro 2014 on Conquest, use this setting, it will issue auto-surrender when a baserape happens and the weak team cannot recover.
- **'Auto-Surrender Use Optimal Values for Locker Conquest'** - If you are running Operation Locker on Conquest, use this setting, it will issue auto-surrender when a baserape happens and the weak team cannot recover.
- **'Auto-Surrender Minimum Ticket Count'** - If either team is below this ticket count, auto-surrender will not fire.
- **'Auto-Surrender Maximum Ticket Count'** - If either team is above this ticket count, auto-surrender will not fire.
- **'Auto-Surrender Minimum Ticket Gap'** - The minimum difference in ticket counts between teams for auto-surrender to fire.
- **'Auto-Surrender Losing Team Rate Window Max'** - The losing team's ticket rate must not be greater than this value for auto-surrender to fire.
- **'Auto-Surrender Losing Team Rate Window Min'** - The losing team's ticket rate must not be less than this value for auto-surrender to fire.
- **'Auto-Surrender Winning Team Rate Window Max'** - The winning team's ticket rate must not be greater than this value for auto-surrender to fire.
- **'Auto-Surrender Winning Team Rate Window Min'** - The winning team's ticket rate must not be less than this value for auto-surrender to fire.
- **'Auto-Surrender Trigger Count to Surrender'** - Triggers happen every 10 seconds. The above values must be hit this number of times for auto-surrender to fire. Admins and players are optionally informed of triggers.
- **'Auto-Surrender Message'** - The message that will be sent to the server when an auto-surrender is fired. Place %WinnerName% in the string for the name of the winning team.
- **'Nuke Winning Team Instead of Surrendering Losing Team'** - When an auto-surrender would have been triggered on the losing team due to the settings above, instead, nuke the winning team.
- **'Start Surrender Vote Instead of Surrendering Losing Team'** - When an auto-surrender would have been triggered on the losing team due to the settings above, instead, simply start a surrender vote, with AutoAdmin giving 1 vote toward surrender.

---

## B25-2. Auto Settings

- **'Maximum Auto-Nukes Each Round'** - The maximum number of nukes that the auto-nuke system can fire before stopping.
- **'Reset Auto-Nuke Trigger Count on Fire'** - When this is enabled, regardless of how many triggers have been fired toward the nuke the number is reset when the actual nuke is fired. Use this if you have many flags in your server which need to stabilize before getting good numbers for ticket loss again.
- **'Switch to surrender after max nukes'** - Instead of completely stopping the script when the max number of nukes is reached, instead revert to using the auto-surrender script.
- **'Minimum Seconds Between Nukes'** - The minimum number of seconds after a nuke is fired before another is able to fire.
- **'Countdown Duration before a Nuke is fired'** - When an admin or the auto-nuke system issues a nuke on the server, this is the number of seconds warning that the server is given before the nuke is actually fired.
- **'Fire Nuke Triggers if Winning Team up by X Tickets'** - An override to fire a nuke if there is too large of a ticket gap between the two teams.
- **'Announce Nuke Preparation to Players'** - Nuke preparation percentages are calculated in the background. Use this setting to display the percentage progress toward firing the next nuke to all players in the server.
- **'Allow Auto-Nuke to fire on losing teams'** - Normally the script completely blocks issuing of nukes on the losing team, this is by design. For the ambitious few however this setting is available to allow nukes on the losing team if they take over the map regardless.
- **'Maximum Nuke Ticket Difference for Losing Team'** - If we are not nuking losing teams, this setting is how many tickets a team must be losing by before a nuke is issued on them.
- **'Auto-Nuke High Pop Duration Seconds'** - The duration of a nuke when the server is in high population. During this time the target team is held dead as the server counts down the number of seconds you define here.
- **'Auto-Nuke Medium Pop Duration Seconds'** - Same as above but for when the server is in medium population.
- **'Auto-Nuke Low Pop Duration Seconds'** - Same as above but for when the server is in low population.
- **'Auto-Nuke Consecutive Duration Increase'** - If a team is clearly overpowered and keeps getting nuked, this setting will increase the number of seconds the nuke is fired for, with no upper limit. For example, if you have this setting at 10 seconds, and a high population nuke is fired for 15 seconds, but this is the 3rd nuke to be fired against this team, the resulting nuke is 35 seconds long.
- **'Auto-Nuke Duration Increase Minimum Ticket Difference'** - The minimum ticket difference between teams before the nuke duration is allowed to increase.
- **'Auto-Nuke Message'** - The message that will be sent to the server when an auto-nuke is fired. Place %WinnerName% in the message for the name of the winning team being nuked.

---

## B26. Statistics Settings

- **'Post Map Benefit/Detriment Statistics'** - Whether to post statistics on which maps are most beneficial/detrimental to the population of the server. Queries to extract meaning from this information can be acquired in the main AdKats forum thread.

---

## B27. Populator Monitor Settings - Thanks CMWGaming

- **'Monitor Populator Players - Thanks CMWGaming'** - When enabled, players who help populate servers can be automatically monitored and given perks.
- **'Populator Players (Display)'** - Current display of populator players using the below options.
- **'Monitor Specified Populators Only'** - When enabled, players must be placed under populator whitelist in order to be considered for populator status on this server.
- **'Monitor Populators of This Server Only'** - When enabled, only population counts of this server are used to count toward populator stats on this server.
- **'Count to Consider Populator Past Week'** - Players will be considered populator if they have this many populations in the past week.
- **'Count to Consider Populator Past 2 Weeks'** - Players will be considered populator if they have this many populations in the past 2 weeks.
- **'Enable Populator Perks.'** - When enabled, populator perk options are made visible.
- **'Populator Perks - Reserved Slot.'** - When enabled, populators are given reserved slots.
- **'Populator Perks - Autobalance Whitelist.'** - When enabled, populators are given MULTIBalancer whitelist.
- **'Populator Perks - Ping Whitelist.'** - When enabled, populators are given whitelist from ping kicks.
- **'Populator Perks - TeamKillTracker Whitelist.'** - When enabled, populators are given a whitelist in TeamKillTracker.

---

## B28. Teamspeak Monitor Settings - Thanks CMWGaming

- **'Monitor Teamspeak Players - Thanks CMWGaming'** - When enabled, the teamspeak player monitor settings will be displayed.
- **'Teamspeak Players (Display)'** - Current display of online players who are matched to teamspeak users.
- **'Enable Teamspeak Player Monitor'** - When enabled, the below settings will be used to monitor players in the targeted teamspeak server.
- **'Teamspeak Server IP'** - IP address of the teamspeak server.
- **'Teamspeak Server Port'** - Public port number of the teamspeak server.
- **'Teamspeak Server Query Port'** - Query port number of the teamspeak server.
- **'Teamspeak Server Query Username'** - Username to use for teamspeak connection.
- **'Teamspeak Server Query Password'** - Password to use for teamspeak connection.
- **'Teamspeak Server Query Nickname'** - Nickname to use for the teamspeak connection.
- **'Teamspeak Main Channel Name'** - Main channel to grab players from. Must be set on connection start, cannot be modified afterwards.
- **'Teamspeak Secondary Channel Names'** - Any additional channels to pull players from.
- **'Debug Display Teamspeak Clients'** - Display console debug when relevant events happen.
- **'TeamSpeak Player Join Announcement'** - Whether to announce players who join in both teamspeak and the game.
- **'TeamSpeak Player Join Message'** - Message to announce joining teamspeak players with.
- **'TeamSpeak Player Update Seconds'** - How often the system will query teamspeak for client updates. Minimum 5 seconds.
- **'Enable Teamspeak Player Perks'** - Whether to give players in teamspeak any automatic perks.
- **'Teamspeak Player Perks - VIP Kick Whitelist'** - When enabled, teamspeak players are given VIP Kick Whitelist.
- **'Teamspeak Player Perks - Autobalance Whitelist'** - When enabled, teamspeak players are given MULTIBalancer whitelist.
- **'Teamspeak Player Perks - Ping Whitelist'** - When enabled, teamspeak players are given whitelist from ping kicks.
- **'Teamspeak Player Perks - TeamKillTracker Whitelist'** - When enabled, teamspeak players are given a whitelist in TeamKillTracker.

---

## B29. Discord Player Monitor Settings

- **'Monitor Discord Players'** - When enabled, the discord player monitor settings will be displayed.
- **'[#] Discord Players (Display)'** - Current display of online players who are matched to discord members.
- **'[#] Discord Channel Members (Display)'** - The full list of discord members in the list of monitored channels.
- **'[#] Discord All Members (Display)'** - List of all members in the discord server.
- **'Enable Discord Player Monitor'** - When enabled, the below settings will be used to monitor players in the targeted discord server.
- **'Discord Server ID'** - The ID of the discord server to monitor. This value can be found in the widget.json URL for the server.
- **'Discord Channel Names'** - The list of discord channels to monitor.
- **'Require Voice in Discord to Issue Admin Commands'** - When this is enabled, a player must be recognized as being online in the discord server in order to issue admin commands. The current issue with this is the 5 minute update frequency from discord because procon with .net 3.5 doesn't have access to websockets.
- **'Discord Player Join Announcement'** - Whether to announce players who join in both discord and the game.
- **'Discord Player Join Message'** - Message to announce joining discord players with.
- **'Enable Discord Player Perks'** - Whether to give players in discord any automatic perks.
- **'Discord Player Perks - Reserved Slot'** - When enabled, discord players are given VIP Kick Whitelist.
- **'Discord Player Perks - Autobalance Whitelist'** - When enabled, discord players are given MULTIBalancer whitelist.
- **'Discord Player Perks - Ping Whitelist'** - When enabled, discord players are given whitelist from ping kicks.
- **'Discord Player Perks - TeamKillTracker Whitelist'** - When enabled, discord players are given a whitelist in TeamKillTracker.
- **'Debug Display Discord Members'** - Display console debug when relevant events happen.

---

## C30. Team Power Monitor

- **'Team Power Active Influence'** - How much players performance in the current round should be weighted against their overall statistics. I've found the best value for this to be 35.
- **'Team Power (Display)'** - The current power levels of each team and the percentage difference between them.
- **'Player Power (Display)'** - The current list of active players in the server with their team assignments and power levels. A team key with a + after it means they are locked to that team. A team -> team means they are assigned to the other team and waiting to be moved. The first number following their name is the most important, the others are for debug. Player power ranges from 7-35.
- **'Enable Team Power Scrambler'** - Completely experimental system, use with caution. This system uses team power metrics to scramble teams based on their power levels, keeping squads together. Players are then locked to their assigned teams for the duration of the round unless they use assist or are moved by an admin. I've noticed that this system does not work well for metro since the rounds are so volatile and people quit and join at such a high rate. Should be more useful for TDM or conquest vehicles where the player turnover rate is lower during a round.
- **'Enable Team Power Join Reassignment'** - Using team power metrics this system will reassign newly joining players to the weak team. If a 64 man server is nearly full and the weak team needs a lot of help it will allow up to a 4 player advantage for the weak team.
- **'Team Power Join Reassignment Leniency'** - Normally join reassignment only kicks in if a team is weaker, and they have less of the map controlled. This leniency kicks in as an override so that if a team is VERY behind in power it will still get players assigned to it even if they have more map control at the moment. The configuration for this is power ratio percentage a team must be behind before this will activate. For example if it's set to 30, the other team must be a full 30% more powerful before this override will kick in.
- **'Team Power Join Reassignment Leniency Percent'** - The percentage of power that a team must be behind in order to still get players assigned to it when they normally wouldn't be.
- **'Enable Team Power Unswitcher'** - Using team power metrics this system blocks players from moving themselves to the more powerful team. Still allows players to move themselves to the weaker team.
- **'Enable Team Power Seeder Control'** - A basic seeder balancer using team power metrics and placements on the map. Seeders are evenly balanced between teams, and when there is an odd number of seeders the extra seeder is placed on the more powerful team.

---

## C31. Weapon Limiter Settings

- **'Use NO EXPLOSIVES Limiter'** - Whether to enable the internal no explosives limiter.
- **'NO EXPLOSIVES Weapon String'** - List of weapon codes or partial weapon codes that will cause punishment for a no explosive server.
- **'NO EXPLOSIVES Exception String'** - Any weapon code or partial weapon code previously matched by 'no explosive weapon string' but also matching this setting, will block action on that item. Useful for weapons like the ones ending in SHG, which in BF4 is the dart variant of the M26/M320.
- **'Use Grenade Cook Catcher'** - When the no explosives limiter is enabled, having this setting also enabled will cause AdKats to monitor for grenade cookers. In battlefield when you kill someone who is holding or throwing a grenade, the grenade becomes yours. Some players will take advantage of this to get other players acted on by autoadmins on no explosive servers. This script works to mitigate that problem.

---

## C32. Challenge Settings

- **'Use Challenge System'** - Whether the challenge system is active. On disable any active server-wide round rules are cancelled.
- **'Challenge System Minimum Players'** - The minimum number of players which must be active in the server before challenges will accept any progress. Players can start challenges in low population but they will not gain any progress until the server has more players. Challenges which are death-based will not have deaths counted until this limit is reached either.
- **'Use Server-Wide Round Rules'** - Whether the system will choose a server-wide round rule that all players can join. Valid rules that can be chosen by this system must be enabled, round-based, be tier 1, and have a round count of 1. The current chosen rule will be assigned to any player who is currently not playing a challenge and queries the !ch info command. Round rules are chosen randomly at first until each is played once, then the least played rule is chosen.
- **'Challenge System Auto-Assign Round Rules'** - Whether the system will automatically assign the current round rule to a player when they get a kill that matches the rule.
- **'Use Different Round Rule For Each Players'** - Only visible if you have both above settings enabled. Will automatically assign a random round rule to each player instead of the whole server. Prevents issues where some people could get annoyed by the whole server being told, for example, to use shotguns.
- **'[1] Displays - Active Entries (Display)'** - The current challenge entries which are not completed, cancelled, or failed. They are sorted by rule, then by completion percentage. If there is a server-wide round rule, those entries are excluded from this list.
- **'[1] Displays - Current Server-Wide Round Rule (Display)'** - The name of the current server-wide round rule, if any.
- **'[1] Displays - Active Round Rule Entries (Display)'** - Same as the active entries display, except only for the server-wide round rule.
- **'[2] Actions - Run Round Challenge ID'** - Choose a server-wide round rule to run.
- **'[3] Definitions - Add Definition?'** - Enter a name for the new definition here to add it. Definitions are visible on all servers and form the basis of WHAT a player must do to complete a challenge.
- **'[3] Definitions - Change Name?'** - Change the name of a definition. Note this name is only internal, not shown to players. The rule name is shown to players.
- **'[3] Definitions - Add Damage Type?'** - Adds a damage type to the current definition.
- **'[3] Definitions - Add Weapon?'** - Adds a specific weapon to the current definition.
- **'[3] Definitions - Delete Definition?'** - Enter 'delete' in this setting to delete the definition. All rules and player completions of this definition will also be deleted if you delete this definition.
- **'[3] Definitions - Weapon - Weapon Name'** - Change the weapon for a definition detail with this setting. A definition can only have one of each particular weapon at a time.
- **'[3] Definitions - Weapon - Kill Count'** - The kill count required with this weapon to complete its part of the challenge.
- **'[3] Definitions - Weapon - Delete Detail?'** - Enter 'delete' in this setting to delete the weapon detail.
- **'[3] Definitions - Damage - Damage Type'** - Change the damage type for a definition detail with this setting. A definition can only have one of each damage type at a time.
- **'[3] Definitions - Damage - Weapon Count'** - A damage type requires a weapon count, specifying how many different weapons must be used to complete it.
- **'[3] Definitions - Damage - Kill Count'** - The kill count for each weapon in the damage type to complete the challenge. So if you have 5 weapons, and 5 kills, that means 25 total kills would be required to complete the challenge.
- **'[3] Definitions - Damage - Delete Detail?'** - Enter 'delete' in this setting to delete the damage type detail.
- **'[4] Rules - Add Rule?'** - Select a definition to create a server-specific rule based on it. Rules are how fast a player must complete a specific challenge, and are server specific.
- **'[4] Rules - Definition'** - Change the definition that this rule belongs to with this setting.
- **'[4] Rules - Name'** - The name of the rule. This is the name that is shown to players.
- **'[4] Rules - Enabled'** - Whether the rule is enabled. Disabled by default.
- **'[4] Rules - Tier'** - The tier of the rule. In general lower tier rules should be easier than higher tier rules.
- **'[4] Rules - Completion'** - What metric should be used to determine when the challenge ends. Either round count, minute count, or death count.
- **'[4] Rules - Round Count'** - The number of rounds that the challenge will run after starting.
- **'[4] Rules - Duration Minutes'** - The number of minutes that the challenge will run after starting.
- **'[4] Rules - Death Count'** - The number of deaths that the player is allowed after starting.
- **'[4] Rules - Delete Rule?'** - Enter 'delete' in this setting to delete the rule.
- **'[5] Rewards - Challenge Command Lock Timeout Hours'** - After a player receives the command lock timeout reward, they cannot get that reward again until this many hours has passed. Any challenges containing the command lock reward can still be completed, and any other rewards on that challenge will still be applied.
- **'[5] Rewards - Add Reward?'** - Enter a tier to add a reward to that tier. Each tier can have one of each reward type.
- **'[5] Rewards - Tier Level'** - The tier level that this reward belongs to. When a reward of this tier is completed, this reward will be applied if it is enabled.
- **'[5] Rewards - Reward Type'** - The type of reward that will be given when this tier is completed.
- **'[5] Rewards - Enabled'** - Whether this reward is enabled. Defaults to disabled.
- **'[5] Rewards - Duration Minutes'** - The number of minutes length that the reward is applied for.
- **'[5] Rewards - Delete Reward?'** - Enter 'delete' in this setting to delete the reward.

---

## D99. Debug Settings

- **'Debug level'** - Indicates how much debug-output is printed to the plugin-console. 0 turns off debug messages (just shows important warnings/exceptions/success), 7 documents nearly every step. Don't edit unless you really want to be spammed with console logs, it will also slow down the plugin when turned up.
- **'Debug Soldier Name'** - When this soldier issues commands in your server the duration for any command to complete is told in-game. Duration is from the time you entered the message until all aspects of the command have been completed.
- **'Enforce Single Instance'** - Enabled by default, and should remain enabled in almost all cases. This makes sure that only one instance of AdKats is enabled at one time on a single server. This may be disabled if you notice issues with /AdKatsInstanceCheck messages being logged in your external tools like RCONNET.
- **'Disable Automatic Updates'** - Disables automatic updates for the plugin. Should only be disabled if you've modified the plugin code manually.
- **'Command Entry'** - Enter commands here just like in game, mainly for debug purposes. Don't let more than one person use this at any time.

---

## X98. Proxy Settings

- **'Use Proxy for Battlelog'** - Send all battlelog requests over a proxy server.
- **'Proxy URL'** - The full URI of the proxy in the format `http://IP:PORT` or `http://USER:PW@IP:PORT`.
