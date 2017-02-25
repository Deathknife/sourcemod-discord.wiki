Requires atleast version 0.1.92

## Getting Online Members in a Guild
> void GetGuildOnlineMembers(char[] guild, OnGetOnlineMembers fCallback, int limit=250, char[] afterUserID="");

Retrieves online members in a guild.

| Parameter 	| Description			|
|-------	|-------			|
| guild 	| Unique Guild Snowflake	|
| fCallback   	| OnGetOnlineMembers callback called when member list is retrieved |
| limit		| Amount of users to display (1-1000) 250 is recommended. |
| afterUserID	| the highest user id in the previous page (i.e it will display users only after that) Leave blank to start from beginning    	|

***

## Getting All Online Members in a Guild
> void GetGuildOnlineMembersAll(char[] guild, OnGetOnlineMembers fCallback, int perPage=250, char[] afterUserID="");

Retrieves all online guild members starting from afterUserID.

| Parameter 	| Description			|
|-------	|-------			|
| guild 	| Unique Guild Snowflake	|
| fCallback   	| OnGetOnlineMembers callback called when member list is retrieved |
| perPage	| Amount of users to display (1-1000) 250 is recommended. |
| afterUserID	| the highest user id in the previous page (i.e it will display users only after that) Leave blank to start from beginning    	|

***
## Callback for getting Online Members

> OnGetOnlineMembers = function void(DiscordBot bot, char[] guild, Handle hMemberList);

| Parameter 	| Description			|
|-------	|-------			|
| bot	 	| DiscordBot Handle of the bot (The handle will be different). Handle is closed after callback finished |
| guild   	| Unique Guild Snowflake |
| hMemberList	| JSON Array List containing [DiscordGuildUser](https://github.com/Deathknife/sourcemod-discord/wiki/Guild-Member-Object) Objects. Handle is closed after callback finished |


***
## Examples
```
gBot.GetGuildOnlineMembers(id, OnGetOnlineMembers);
gBot.GetGuildOnlineMembersAll(id, OnGetOnlineMembersAll);
```

```
public void OnGetOnlineMembers(DiscordBot bot, char[] guild, Handle hMemberList) {
	for(int i = 0; i < json_array_size(hMemberList); i++) {
		DiscordGuildUser GuildUser = view_as<DiscordGuildUser>(json_array_get(hMemberList, i));
		
		DiscordUser user = GuildUser.GetUser();
		char name[64];
		char discrim[6];
		user.GetUsername(name, sizeof(name));
		user.GetDiscriminator(discrim, sizeof(discrim));
		PrintToChatAll("Guild: %s User: %s#%s", guild, name, discrim);
		
		delete user;
		
		delete GuildUser;
	}
}

public void OnGetOnlineMembersAll(DiscordBot bot, char[] guild, Handle hMemberList) {
	for(int i = 0; i < json_array_size(hMemberList); i++) {
		DiscordGuildUser GuildUser = view_as<DiscordGuildUser>(json_array_get(hMemberList, i));
		
		DiscordUser user = GuildUser.GetUser();
		char name[64];
		char discrim[6];
		user.GetUsername(name, sizeof(name));
		user.GetDiscriminator(discrim, sizeof(discrim));
		PrintToChatAll("Guild: %s User: %s#%s", guild, name, discrim);
		
		delete user;
		
		delete GuildUser;
	}
}
```