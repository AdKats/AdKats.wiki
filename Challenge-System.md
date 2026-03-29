< [Home](Home) | [Previous: Surrender and Nuke](Surrender-and-Nuke) | [Next: External Commands API](External-Commands-API) >

# Challenge System

This page covers the challenge system including definitions, rules, rewards, and a full setup example.

## Challenge System

The challenge system in AdKats is designed to be a multi-server stats-driven way to give players new goals with rewards. You can set up almost any combination of damage types or weapons to be used by players, in multiple tiers.

### Definitions (What the player must do.)

Definitions are global, not server specific, the same definitions are visible across all of your servers. They define the base goals that a player must complete to finish a challenge. For example, get 5 kills with 5 different assault rifles. Each definition needs a name to be created. Once created you can define weapons or damage types on the definition, as many as you want. When adding a damage type to a definition the kill count associated with it is for EACH weapon, not the total kill count, the total count in this example would end up being 25. For weapon count in a damage type that means X different weapons of the player's choosing, with Y kills for each weapon they decide to use. When adding a specific weapon code to a definition the kill count is for that specific weapon only. For a player to complete the resulting challenge they will need to perform all of the kills on the definition for that rule.

### Rules (How fast the player must do it.)

Rules are server specific. They define restrictions on how fast players must complete the challenge, what measuring system is used for that, whether the rule is enabled, and the rule's tier. Each rule is created by choosing a definition to base it on. When you select a definition and the rule is created an auto-generated name is created for it which you can edit as desired. THIS NAME, not the one on the definition, is the one shown to players. You can have multiple rules for the same definition if you want. For example, you could have the assault rifle definition above defined in two rules, one completing in 30 minutes, the other completing in 15 minutes for a harder challenge. You can choose between round based completion, minutes based completion, or deaths based completion. A player running this rule will need to complete the defined kills in the given constraint. The 'tier' of a rule is shorthand for how difficult it is.

### Rewards (What the player gets for doing it.)

Rewards are defined in tiers, 1 through 10. Supposedly tier 1 rules are the easiest and increase in difficulty through 10 being the hardest possible. You can define as many or few of these as you want. Personally I only have 3 tiers configured, 1 as easy, 2 as medium, and 3 as very hard. All rules of a certain tier will get the same reward. More rewards will be added as they are thought up but right now it's the following:

- **Reserved Slots.** Self explanatory, adds a reserved slot for the person completing the challenge. If they already have a reserved slot, the reward time is added to their existing time.
- **Spectator Slots.** Self explanatory, adds a spectator slot for the person completing the challenge. If they already have a spectator slot, the reward time is added to their existing time.
- **Autobalance Whitelisting.** Players are added to the MULTIBalancer plugin's whitelist. If they already have an autobalance whitelist, the reward time is added to their existing time.
- **Teamkill Whitelisting.** Players are added to the TeamKillTracker plugin's whitelist. If they already have a teamkill whitelist, the reward time is added to their existing time.
- **Command Lock.** Issues the lock command on players for the specified duration. The lock command blocks admins or autoadmins from acting on a player if the commands are run through AdKats. This essentially lets a player break rules for a specified period of time without penalties. While a player is locked an announcement message is sent to the server every 30 seconds so they know what's going on. There is a 24 hour timeout on this reward so players cannot grind for it more than once in a given day. The timeout is visible when running /ch rewards, or while playing a challenge with this reward in it. If you are running the loadout enforcer and are integrating with AdKats on that plugin, players who are currently locked will not be loadout enforced.

### Example

You want to set up a challenge to be run every round publicly, the challenge expires at the end of every round, and players need to get 10 kills with 3 different assault rifles (totalling 30 kills), and 5 kills with the magnum revolver. A player completing this should get 12 hours added to their reserved slot on the server.

Make sure "server-wide round rules" is enabled.

- With this setting enabled there will be challenges announced at the start of every round if one is available. Without this setting enabled players would need to choose their own challenge manually.

Make sure "auto-assign round rules" is enabled.

- With this setting enabled players will automatically be assigned the round challenge if one is running in two cases: They get a kill which fits the challenge, or they use the challenge command (by default !ch) to see the current challenge.

**Create a definition for the challenge.**

- In the Add Definition setting type in whatever you want but make it match what you're trying to make. For this one we'll type in "30 AR 5 Magnum".
- Once that is added you'll see a definition entry added in the list. Now you need to add the damages/weapons.
- In the Add Damage Type setting inside this "30 AR 5 Magnum" definition, select "Assault_Rifle".
- You'll see a detail added to the list called "Damage - Assault Rifle" under this definition. It has a default of 1 weapon, and 1 kill.
- Change that to what we want, 10 kills, 3 weapons. Doing this will make players need to get 10 kills with 3 different assault rifles, totalling 30 kills.
- Now to add the magnum. In the Add Weapon setting inside this "30 AR 5 Magnum" definition, select "Handgun\44 Magnum".
- You'll see another detail added to the list called "Weapon - 44 Magnum" under this definition. It has a default of 1 kill.
- Change that to what we want, 5 kills.
- We now have the definition set up with 30 assault rifle kills (3 weapons, 10 kills each), and 5 magnum revolver kills.

**Create a rule based on this definition.**

- Collapse the definition section so it's not in the way.
- Under the rules section you'll see an Add Rule setting. Select "30 AR 5 Magnum" in that setting.
- You'll see a new rule added with the name "30 AR 5 Magnum Rule X", X being the next index available for a rule.
- Rename that rule into something players would recognize, the name on this rule is what gets shown to players, not the definition name. Let's call this one "Magnum ARs". Just use the Name setting on the rule to change it.
- We want this to be a server-wide round rule. (If a rule doesn't qualify as a server-wide round rule players can still play the challenge but they need to select it manually.) So, this rule needs to have several things set: Completion type of "Rounds", Round Count of 1, Tier of 1, Enabled = true.
- Change the completion type on it from "None" to "Rounds".
- You'll see a Round Count setting appear, this needs to be kept at 1 for it to qualify as a server-wide round rule.
- You see a Tier setting, this needs to be kept at 1 for it to qualify as a server-wide round rule.
- You see an Enabled setting. Now that is is ready, change that setting to True.

**Create a reward for this tier.**

- Collapse the rule section so it's not in the way.
- Under the rewards section you'll see an Add Reward setting. Enter 1 in that setting. This 1 means you are creating a reward for tier 1 challenges.
- You'll see several settings appear for the new reward. Select the Reward Type setting and change it to ReservedSlot.
- Change Duration Minutes to 720.
- You see an Enabled setting. Now that is is ready, change that setting to True.
- You now have tier 1 challenges set up to add 12 hours to a player's reserved slot whenever it is completed. You can add more than one reward to a tier if you want, but not duplicates of the same reward on the same tier.

You are now set up with a new challenge players can use. On the next round it will be announced to the server. To get more info about the challenge system you can use !ch help
