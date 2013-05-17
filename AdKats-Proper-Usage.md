Proper Usage Documentation for the ADK Admin Tool Set. 

If you are an ADK Admin, read the below document completely. If you have any questions, please contact your superiors. This document will be updated when new rules and policies come about, so stay up to date to avoid penalties. You can see when this page was last edited at the bottom.

# Command Usage

## Old Commands

All basic commands are still available for use. This includes Kill, Kick, TBan, Ban, Move, FMove, Moveme, Say, Yell, PSay, and PYell, These commands operate generally as they did before with other admin systems, but some have been changed slightly.

### Old Command Changes

* The player name completion system has been completely reconstructed to work better than before.
* All Yell messages will be automatically changed to all caps, so don't worry about capitalizing them.
* Move has been fixed, it will now swap players when they die instead of failing like the default in-game admin.
* Move, Fmove, and Moveme all use teamswap now, their functions are the same, but internally they use teamswap.
* Now all player interaction commands MUST have a reason, and will reject your command if no reason is given. Move, Fmove, and Moveme do not require reasons.
* @report and @admin now require players to enter a reason and confirm a full player name. Prophet's gcp is not set up to use this yet though and will still beep at you with incomplete names and reasons. However AdKats will tell you when you're in-game the full player name and full reason for the report or admin call.

### Old Command Usage

Now you may ONLY use old player interaction commands (Kill, Kick, TBan, or Ban) in the following two cases. 

1. Extreme cases such as hackers or glitchers, where the player is directly TBanned or Banned.
2. Server management. Examples: A player asks to be killed, killing yourself as an admin, kicking an AFK player to allow more players in, etc.

No actions should be taken using these commands for player infractions against server rules, no matter how severe the rule break (besides the extreme cases above). Also, what you know about a player's history should NOT affect your use of these commands over new ones when a player breaks rules, if they have a history the punish system will catch up to them.

**If you are found using any commands in an improper manner you will be punished with a temporary removal of powers.**

## New Commands

* Punish Command - currently @punish.
 * This command should be the ONLY command used for player infractions against server rules, besides hacking/glitching. It requires a reason as all other player interaction commands. It will tell you what action was taken against the player once their punishment is calculated, and if the action was a TBan or Ban you must put in a ban submission just like before. There is currently a 30 second punishment timeout on players, this is meant to prevent the case where multiple admins see a single player commit an infraction and thus punish them multiple times for the same infraction. It will tell you when a punishment timeout is active.

* Forgive Command - currently @forgive.
 * This command will forgive the targeted player 1 infraction point. You can use this command if they say sorry in-game for a previous infraction or come to the website to say sorry. It is not required to forgive players, but it is a good gesture available at the discretion of the admin. Forgive requires a reason. **Do not overuse forgiveness, it is here for a purpose. Action will be taken against you if this command is used improperly or overused.**

# Admin and TeamSwap Lists
### General Info

All admins and teamswap whitelisted players will have their power access pulled from the database now with their exact player names.

### New Admins and New Whitelisted Players

Whenever a player tries to use a command and they don't have access AdKats will re-check the database to see if they have access yet. This means new admins and new whitelisted players will auto-update into AdKats once they are added to the database, no need for a restart.

### Admin Name Changes

If you have your IGN changed you must inform an admin with database access to update your record. Version 2.x is planned to dish out powers based on GUID so your IGN can change without affecting powers.

# Bugs and Enhancements
## Github Usage
All bugs found and new features wanted must be submitted on github at this link.
[AdKats Issues](https://github.com/ColColonCleaner/AdKats/issues?state=open)

Any enhancement you want or bugs you find must be submitted there or they will not be acted on, it's not worth keeping things straight between adk sites, teamspeak, and github. Once submissions are there I'll see where I can fit them into the coming releases if it's an enhancement, or fix as soon as possible if it's a bug.

# All Available In-Game Commands

Usage of all commands, including who used them, their targets, and the reason for using them, is logged in the database.


<table>
	<tr>
		<td><b>Command</b></td>
		<td><b>Params</b></td>
		<td><b>Access</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td><b>kill</b></td>
		<td>[player][reason]</td>
		<td>Admin</td>
		<td>The in-game command used for killing players.</td>
	</tr>
	<tr>
		<td><b>kick</b></td>
		<td>[player][reason]</td>
		<td>Admin</td>
		<td>The in-game command used for kicking players.</td>
	</tr>
	<tr>
		<td><b>tban</b></td>
		<td>[minutes] [player] [reason]</td>
		<td>Admin</td>
		<td>The in-game command used temp-banning players.</td>
	</tr>
	<tr>
		<td><b>ban</b></td>
		<td>[player][reason]</td>
		<td>Admin</td>
		<td>The in-game command used for perma-banning players.</td>
	</tr>
	<tr>
		<td><b>punish</b></td>
		<td>[player][reason]</td>
		<td>Admin</td>
		<td>The in-game command used for punishing players. Will add a Punish record to the database, increasing a player's total points by 1.</td>
	</tr>
	<tr>
		<td><b>forgive</b></td>
		<td>[player][reason]</td>
		<td>Admin</td>
		<td>The in-game command used for forgiving players. Will add a Forgive record to the database, decreasing a player's total points by 1.</td>
	</tr>
	<tr>
		<td><b>move</b></td>
		<td>[player]</td>
		<td>Admin</td>
		<td>The in-game command used for moving players between teams. Will add players to a death move list, when they die they will be sent to TeamSwap.</td>
	</tr>
	<tr>
		<td><b>fmove</b></td>
		<td>[player]</td>
		<td>Admin</td>
		<td>The in-game command used for force-moving players between teams. Will immediately send the given player to TeamSwap.</td>
	</tr>
	<tr>
		<td><b>moveme</b></td>
		<td>None</td>
		<td>Admin and TeamSwap Whitelist</td>
		<td>The in-game command used for moving yourself between teams. Will immediately send the speaker to TeamSwap.</td>
	</tr>
	<tr>
		<td><b>report</b></td>
		<td>[player][reason]</td>
		<td>All Players</td>
		<td>The in-game command used for reporting players. Must have a reason, and will inform a player otherwise when using. Will log a Report tuple in the database(External GCP polls from there for external admin notifications), and notify all in-game admins.</td>
	</tr>
	<tr>
		<td><b>admin</b></td>
		<td>[player][reason]</td>
		<td>All Players</td>
		<td>The in-game command used for calling admin attention to a player. Same deal as report, but used for a different reason.</td>
	</tr>
	<tr>
		<td><b>say</b></td>
		<td>[message]</td>
		<td>Admin</td>
		<td>The in-game command used to send a message through admin chat.</td>
	</tr>
	<tr>
		<td><b>yell</b></td>
		<td>[message]</td>
		<td>Admin</td>
		<td>The in-game command used for to send a message through admin yell.</td>
	</tr>
	<tr>
		<td><b>psay</b></td>
		<td>[player][message]</td>
		<td>Admin</td>
		<td>The in-game command used for sending a message through admin chat to only a specific player.</td>
	</tr>
	<tr>
		<td><b>pyell</b></td>
		<td>[player][message]</td>
		<td>Admin</td>
		<td>The in-game command used for sending a message through admin yell to only a specific player.</td>
	</tr>
	<tr>
		<td><b>restart</b></td>
		<td>None</td>
		<td>Admin</td>
		<td>The in-game command used for restarting the round.</td>
	</tr>
	<tr>
		<td><b>nextlevel</b></td>
		<td>None</td>
		<td>Admin</td>
		<td>The in-game command used for running the next map in current rotation, but keep all points and KDRs from this round.</td>
	</tr>
	<tr>
		<td><b>endround</b></td>
		<td>[US/RU]</td>
		<td>Admin</td>
		<td>The in-game command used for ending the current round with a winning team. Either US or RU.</td>
	</tr>
	<tr>
		<td><b>yes</b></td>
		<td>None</td>
		<td>All Players</td>
		<td>The in-game command used for confirming other commands when needed.</td>
	</tr>
	<tr>
		<td><b>no</b></td>
		<td>None</td>
		<td>All Players</td>
		<td>The in-game command used to cancel other commands when needed.</td>
	</tr>
</table>