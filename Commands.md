## Commands
Command | What it does | Who can do it?
--- | --- | ---
`!help` | Gives a list of all of the commands | Everyone
`!math <math question>` | Can do nearly everything you want in math | Everyone
`!summon` | Bot will join your channel if you're in a voice channel | Restricted
`!leaveChannel` | Bot will leave your channel | Restricted
`!patrol` | Bot will set people in jail if they do not currently play a game | Restricted
`!play <music link> ` | Bot will join your channel and start playing fine tunes. It require a link to the music source. | Restricted
`!stop` | Bot will stop playing music. | Restricted
`!setvolume <a number between 0 - 100>`| Bot will change the volume to the given prosent | Restricted
`!smug`| Bot will reply with a smug image | Everyone
`!smugadd <a http link to image that are to be added>` | needs link to a image, and will add it to the smug list | Restricted
`!queue <music link>` | Add a song to the queue | Everyone
`!next` | If the queue is not empty, the next song will be prepared| Everyone
`!start` | Playes the song at the front of the queue | Everyone

Usergroups | # |
--- | ---
Everyone | Everyone in the channel, default usergroup
Restricted | Restricted accsess. default the owner of the bot

As you can see many of these commands are restricted to the owner of the bot, which are the admin(s) in the server. You can find the logic for authenticating permissions [here](https://github.com/Cmoen11/BuffBot/blob/master/BuffBot/global_methods.py) 