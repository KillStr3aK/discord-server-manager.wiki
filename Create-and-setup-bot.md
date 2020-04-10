# STEP 1: CREATE A BRAND NEW BOT
### Follow the steps here: https://github.com/Deathknife/sourcemod-discord/wiki/Setting-up-a-Bot-Account
### Except the last one, that code no longer works
Here is the new one:

```var ws = new WebSocket('wss://gateway.discord.gg/?v=6&encoding=json');

ws.onopen = () => {
    var mystring = JSON.stringify({
     "op": 2,
     "d": {
     "token": "YOURBOTTOKEN",
     "properties": {
     "$os": "linux",
     "$browser": "sometestingbrowser",
     "$device": "sometestingdevice",
     "$referrer": "",
     "$referring_domain": "",
     },
     "compress": true,
     "large_threshold": 250,
     } 
    });

    ws.send(mystring);
}```