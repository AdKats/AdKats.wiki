< [Home](Home) | [Previous: User Roles and Permissions](User-Roles-and-Permissions) | [Next: Player Reputation](Player-Reputation) >

# Infraction System

This page covers the infraction tracking system, including punish/forgive mechanics, IRO punishments, the punishment hierarchy, teamkilling management, and auto-forgives.

## Infraction Tracking System

Infraction Tracking commands take the load off admins remembering which players have broken server rules and how many times. These commands have been dubbed "punish" and "forgive". Each time a player is punished a log is made in the database; The more punishes they get, the more severe the action gets. Available punishments include: warn, kill, kick, temp-ban 60 minutes, temp-ban 2 hours, temp-ban 1 day, temp-ban 2 days, temp-ban 3 days, temp temp-ban 1 week, temp-ban 2 weeks, temp-ban 1 month, and permaban. The order and severity of punishments can be configured to your needs.

Detailed Stuff: After a player is punished, their total infraction points are calculated using this very basic formula: **(Punishment Points - Forgiveness Points) = Total Points**. Then an action is decided using Total Points from the punishment hierarchy. Punishments should get harsher as the player gets more points. A player cannot be punished more than once every 20 seconds; this prevents multiple admins from accidentally punishing a player multiple times for the same infraction.

### TeamKilling Management

The punish and forgive commands in AdKats are admin use only. If you would like to integrate a teamkill punish/forgive system with the AdKats punish system, use the [Team Kill Tracker Plugin](https://forum.myrcon.com/showthread.php?8690) and enable the AdKats integration settings.

### IRO Punishments

When a player is punished and has already been punished in the past 10 minutes the new punish counts for 2 infraction points instead of 1 since the player is immediately breaking server rules again. A punish worth 2 points is called an "IRO" punish by the plugin, standing for Immediate Repeat Offence. "[IRO]" will be prepended to the punish reason when this type of punish is activated.

### Punishment Hierarchy

The punishment hierarchy is configurable to suit your needs, but the default is below.

| Total Points | Punishment Outcome | Hierarchy String |
|---|---|---|
| **1** | Warn | warn |
| **2** | Kill | kill |
| **3** | Kick | kick |
| **4** | Temp-Ban 1 hour | tban60 |
| **5** | Temp-Ban 2 hours | tban120 |
| **6** | Temp-Ban 1 Day | tbanday |
| **7** | Temp-Ban 2 Days | tbanday |
| **8** | Temp-Ban 3 Days | tbanday |
| **9** | Temp-Ban 1 Week | tbanweek |
| **10** | Temp-Ban 2 Weeks | tban2weeks |
| **11** | Temp-Ban 1 Month | tbanmonth |
| **12** | Perma-Ban | ban |
| **Greater Than 12** | Perma-Ban | ban |

Players may also be 'forgiven', which will reduce their infraction points by 1 each time, this is useful if you have a website where players can apologize for their actions in-game. Players cannot be forgiven into negative infraction point values.

Since you can run multiple servers with this plugin on the same database, if you want punishments to increase on the current server when infractions are committed on others (or vice-versa) enable "Combine Server Punishments". Punishments from another server won't cause increase in infractions on the current server if "Combine Server Punishments" is disabled. This is available since many groups run different rule sets on each server they own, so players breaking rules on one may not know rules on another, so they get a clean slate.

### Auto-Forgives

Players can optionally be automatically forgiven infraction points after a specified duration of clean play and positive reputation. Settings are available to specify the minimum day count since last forgiven and last punished before an auto-forgive will be issued. The reputation command can be used by players to find out when their next auto-forgive will happen if the auto-forgive system is enabled. Minimum of 7 days for each auto-forgive duration, with suggested/default values of 14 and 30 days for forgive and punish durations respectively.

**Suggestions:** When deciding to use the infraction system, 'punish' should be the only command used for player rule-breaking. Other commands like kill, or kick are not counted toward infractions since sometimes players ask to be killed, admins kill/kick themselves, or players get kicked for AFKing. Kill and kick should only be used for server management. Direct temp-ban and ban are of course still available for hacking/glitching situations, but that is the ONLY time they should be used.
