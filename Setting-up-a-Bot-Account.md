# How to create a Discord app

Link: [discordapp.com/developers/applications/me](https://discordapp.com/developers/applications/me)

# Step 1: Create App

[![https://gyazo.com/b591abd8a281ae0f259b9374b8785f20](https://i.gyazo.com/b591abd8a281ae0f259b9374b8785f20.gif)](https://gyazo.com/b591abd8a281ae0f259b9374b8785f20)

# Step 2: Create Bot User + Save IDs & tokens

[![https://gyazo.com/65d254b0e00ff688f8e8a289c7d97b42](https://i.gyazo.com/65d254b0e00ff688f8e8a289c7d97b42.gif)](https://gyazo.com/65d254b0e00ff688f8e8a289c7d97b42)

# Step 3: Authorize Bot

Use the ClientID you got last step, edit this url and authorize the bot on your server:
[https://discordapp.com/oauth2/authorize?client_id=**281160912305812367**&scope=bot](https://discordapp.com/oauth2/authorize?client_id=281160912305812367&scope=bot)

[![https://gyazo.com/160445f91344dff877c7942446a7eef1](https://i.gyazo.com/160445f91344dff877c7942446a7eef1.gif)](https://gyazo.com/160445f91344dff877c7942446a7eef1)

# Step 4: Init Bot

- Use the **bot token** you got **step 2** and replace the example token below, copy the code.
- Open a **web browser** and it's **dev console** and **execute it** once.
- As soon the code is executed the bot should show as online on our discord server.
- By now it will timeout after some time, but it will be able to send and receive messages from now on.
- **Check** if the bot has **all permissions** it needs like read and write permissions etc.

```
var ws = new WebSocket('wss://gateway.discord.gg');

var mystring = JSON.stringify({
 "op": 2,
 "d": {
 "token": *M123MTYwOT123jA1ODA51233.C4T7Hw.c123YVd123lxj123AO4L8qKsAmFQ",
 "properties": {
 "$os": "linux",
 "$browser": "sometestingbrowser",
 "$device": "sometestingdevice",
 "$referrer": "",
 "$referring_domain": "",
 },
 "compress": true,
 "large_threshold": 900,
 } 
});

ws.onopen = function(e) {
    console.log("Connection established!");
    ws.send(mystring);
};
```

[![https://gyazo.com/71603758861649eab39e49247842603c](https://i.gyazo.com/71603758861649eab39e49247842603c.gif)](https://gyazo.com/71603758861649eab39e49247842603c)


***

Thanks to Zipcore for creating the page [here](https://gitlab.com/Zipcore/Kraken/wikis/how-to-create-discord-app)