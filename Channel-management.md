These features allow you to let Buffbot take control and manage your channels for you. This feature will go through every voice channel and it'll check each members current game status and will move members to correct channels for you. 

You can find the implementation of these features in [database.py](https://github.com/Cmoen11/BuffBot/blob/master/BuffBot/database.py) and [voice.py](https://github.com/Cmoen11/BuffBot/blob/master/BuffBot/voice.py)  

### Basic usage is:
Every command listed is grouped under `!man`

`!man wipe`
Will wipe clean all flags from this channel

`!man flags`
Will give you a list of all flagged games for this channel

`!man addgame <game_name>`
Flag channels for games only. If you enter free, flag this channel as free for all games.. This will delete all of existing flags..

`!man patrol`
This function will start Buffbot patrolling voice channels and moving members to correct channels.
 