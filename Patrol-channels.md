These features allow you to let Buffbot take control and manage your channels for you. This feature will go through every voice channel and it'll check each members current game status and will move members to correct channels for you. 

_You can find the implementation of these features in [database.py](https://github.com/Cmoen11/BuffBot/blob/master/BuffBot/database.py) and [commands.py](https://github.com/Cmoen11/BuffBot/blob/master/BuffBot/commands.py)  _

### Basic usage is:

`!flagChan`
This function will flag your game up with the channel, so you can flag channel for this game.

`!flagChan free`
This function will flag the channel as free to ALL games.. It will delete previous flags.

`!removeFlags`
This function will remove all flags from the channel.

`!patrol`
This function will start Buffbot patrolling voice channels and moving members to correct channels.
 