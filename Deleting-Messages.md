# Deleting Messages

Because of current implementation, DiscordChannel.DeleteMessage() or DiscordMessage.Delete() are not available because those 'classes' do not store the parent (in this case, the bot and/or channel). This will change soon.


You can get all Channels for a guild id using:

> DiscordBot.DeleteMessageID(char[] channel, char[] msgid, OnMessageDeleted fCallback = INVALID_FUNCTION, any data=0);
> DiscordBot.DeleteMessage(DiscordChannel channel, DiscordMessage msg, OnMessageDeleted fCallback = INVALID_FUNCTION, any data=0);


###
>typedef OnMessageDeleted = function void(DiscordBot bot, any data);
