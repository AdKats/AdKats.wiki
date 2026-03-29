< [Home](Home) | [Previous: Challenge System](Challenge-System) | [Next: Commands](Commands) >

# External Commands API

This page covers database disconnect handling, commanding AdKats from external sources, BFAdminCP integration, database records, and the external plugin API.

## Automatic Database Disconnect/Malfunction Handling System

If the connected database goes offline, or becomes over encumbered to the point of being unusable, AdKats will automatically handle that state. If that state is reached, AdKats will temporarily halt all interaction with the database, disable stat logger, and wait for the situation to be rectified. Checks for fixed connection are made every 30 seconds, and once restored stat logger and AdKats connections with the database are re-enabled.

## Commanding AdKats from External Source

#### BFAdminCP can be used for this.

There are currently two ways to interact with AdKats externally. (A third coming soon if possible).

### Adding Database Records

Have your external system add a row to the record table with a new record to be acted on. All information is needed in the row just like the ones sent from AdKats to the database. Review the ones already in your database before attempting this, and ask ColColonCleaner any questions you may have. The only exception is you need to make the 'adkats_read' column for that row = "N", this way AdKats will act on that record. Every 5-10 seconds the plugin checks for new input in the table, and will act on them if found.

### Using external plugin API

Two available MatchCommands have been added, one for issuing commands through AdKats, and the second for fetching admin lists. These can be called by other plugins to integrate their functionality with AdKats and its database.

#### FetchAuthorizedSoldiers

Plugin: AdKats
Method: FetchAuthorizedSoldiers

**Parameters:**

- **caller_identity** - String with ID unique to the plugin sending the request. No whitespace or special characters. e.g. "InsaneLimits"
- **response_requested** - true
- **response_class** - Class/plugin where the callback will be sent.
- **response_method** - Method within the target plugin that will accept the response
- **user_subset** - "admin", "elevated", or "all". Admin meaning they have access to player interaction commands, elevated meaning they do not. Returns all soldiers in that subset.
- **user_role** - Returns all soldiers belonging to users in a specific role.

(user_subset and user_role cannot be used at the same time, pick one or the other.)

**Response:**

- **caller_identity** - AdKats
- **response_requested** - false
- **response_type** - FetchAuthorizedSoldiers
- **response_value** - List of soldiers that matched the given parameters. CPluginVariable.EncodeStringArray used to compact into one field. CPluginVariable.DecodeStringArray can be used to parse the field back into an array.

#### IssueCommand

Plugin: AdKats
Method: IssueCommand

**Parameters:**

- **caller_identity** - String with ID unique to the plugin sending the request. No whitespace or special characters. e.g. "InsaneLimits"
- **response_requested** - true/false. Whether the caller would like a response with the outcome of the command.
- **response_class** - Only if response_requested is true. Class/plugin where the callback will be sent.
- **response_method** - Only if response_requested is true. Method within the target plugin that will accept the response.
- **command_type** - Command key that references the desired command. Examples: player_kill, player_ban_perm, admin_say.
- **command_numeric** - Used for commands like player_ban_temp that require a numerical input. Currently player_ban_temp is the only command that requires a command numeric, and will throw errors if a numeric is not provided. In all other cases this field is optional.
- **source_name** - Name of the source you would like database logged. For example an admin name, plugin name, or a custom name like AutoAdmin.
- **target_name** - The exact name of the target you would like to issue the command against, usually a player name. For commands like admin_nuke which don't accept a player name, special syntax is used, documentation of such is provided in the readme.
- **target_guid** - Only required when binding to onJoin, onLeave, or other events where the player may not be loaded into AdKats' live player list yet. If the player cannot be found in the live player list by target_name then this guid is used to fetch their information from the database and perform the command.
- **record_message** - The message or reason that should be used with the command. e.g. Baserape. Message can be up to 500 characters.

**Response:**

- **caller_identity** - AdKats
- **response_requested** - false
- **response_type** - IssueCommand
- **response_value** - List of all messages sent for the command, comparable to what an admin would see in-game. CPluginVariable.EncodeStringArray used to compact into one field. CPluginVariable.DecodeStringArray can be used to parse the field back into an array. If the command succeeds without issue there should (generally) only be one message.

If all the required parameters are provided, the command will execute and log to the database. Response sent if it was requested.

#### Plugin Example

```csharp
var requestHashtable = new Hashtable{
     {"caller_identity", "YourPlugin"},
     {"response_requested", false},
     {"command_type", "player_ban_perm"},
     {"source_name", "AutoTest"},
     {"target_name", "ColColonCleaner"},
     {"target_guid", "EA_698E70AF4E420A99824EA9A438FE3CB1"},
     {"record_message", "Testing"}
};
ExecuteCommand("procon.protected.plugins.call", "AdKats", "IssueCommand", "YourPlugin", JSON.JsonEncode(requestHashtable));
```

#### InsaneLimits Example (OnKill Activation)

```csharp
Hashtable command = new Hashtable();
command.Add("caller_identity", "InsaneLimits");
command.Add("response_requested", false);
command.Add("command_type", "player_punish");
command.Add("source_name", "AutoAdmin");
command.Add("target_name", player.Name);
command.Add("target_guid", player.EAGuid);
command.Add("record_message", "Using restricted weapon " + kill.Weapon);
plugin.CallOtherPlugin("AdKats", "IssueCommand", command);
```
