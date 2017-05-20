One of the feature of Buffbot is the music player. The music player allows members of the channel to request and hear songs in a voice-channel. And if there is no request, no fear - it will keep playing!

Every music request added, it's also added to the database. When there is nothing in the queue, it'll start picking random tracks from the database. 

We've implemented that the bot will start sharing the current track in a separate text-channel named music. The format for each track will look like this. <br>
<img src="https://i.gyazo.com/a11b08dbc9b4cc8ee13b6a8dc1adba58.png"/>

We support tons of sources for music, including Youtube, soundclould .. <a href="https://gist.github.com/sky-y/1fac37a3c9db71e6af78"> here's a more detailed list of what it can take, just click here. </a>
<br>
<br>
<h3>Some commands, we'll start with those commands everyone can do. </h3>
<table>
<tr>
<th>!queue <i>link to the music source</i> </th><th> Will add the track to the queue </th>
</tr>
<tr>
<th>
!votenext
</th> <th>Start a vote for skipping current track </th>
</tr>
<tr>
<th>!playlist </th><th> Show all upcoming tracks.</th>
</tr>
<tr>
<th>!timeleft </th><th> output the amount of seconds left of current track.</th>
</table>

For some commands for the administrators of the bot..
<table>
<tr><th>!next</th><th>Will force to the next song without voting</th></tr>
<tr><th>!stop</th><th>Stops song from playing </th></tr>
<tr><th>!summon</th><th>Will summon the bot to the same channel as you're in</th></tr>
<tr><th>!leaveChannel</th><th>Bot will leave current server</th></tr>
<tr><th>!start <i>link to the music source</i> </th><th> force start new song without going into the queue </th></tr>
</table>
