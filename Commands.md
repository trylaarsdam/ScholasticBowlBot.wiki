## !clear
Usage: `!clear`, reaction confirmation

Permission required: `ADMINISTRATOR`

Use: Clears the past 100 messages in that channel.
## !mutechannel
Usage: `!mutechannel`

Permission required: `MUTE_MEMBERS`

Use: Server mutes everyone in the user's voice channel except users with the role `"Mute Exempt"`
## !unmutechannel
Usage: `!unmutechannel`

Permission required: `MUTE_MEMBERS`

Use: Removes the server mute from everyone in the user's voice channel
## !buzz
Usage: `!buzz`

Permission required: None
Roles required: `Team 1` or `Team 2`

Use: Un-server mutes the user and adds the user to the buzz list (if the user was first to buzz after a reset). If the user was not first to buzz, the user will be added to the buzz list.
## !buzzlist
Usage: `!buzzlist`

Permission required: None

Use: Displays a list of users who buzzed in order of which they buzzed. Reset on `!reset`
## !reset
Usage: `!reset`, reaction confirmation

Permission required: `ADMINISTRATOR`

Use: Resets the buzzer, buzz list, and re-mutes everyone who was muted before buzzing.
## !team
Usage: `!team [1,2,leave]`

Permission required: None

Use: Gives the user the Team 1 or Team 2 role, or removes their team role. Team roles allow the user to buzz.
## !help
Usage: `!help`

Permission required: None

Use: Sends a link to the bot documentation.
## !next
Usage: `!next`

Permission required: `ADMINISTRATOR`

Use: Mutes the person who was currently talking after buzzing, and moves to the next person in the line of buzzes.