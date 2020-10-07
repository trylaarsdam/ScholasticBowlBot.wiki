## !clear
Usage: `!clear`, reaction confirmation

Permission required: `ADMINISTRATOR`

Use: Clears the past 100 messages in that channel.
## !mutechannel
Usage: `!mutechannel`

Permission required: 'MUTE_MEMBERS'

Use: Server mutes everyone in the user's voice channel except users with the role `"Mute Exempt"`
## !unmutechannel
Usage: `!unmutechannel`

Permission required: 'MUTE_MEMBERS'

Use: Removes the server mute from everyone in the user's voice channel
## !buzz
Usage: `!buzz`

Permission required: None

Use: Un-server mutes the user and adds the user to the buzz list (if the user was first to buzz after a reset). If the user was not first to buzz, the user will be added to the buzz list.
## !buzzlist
Usage: `!buzzlist`

Permission required: None

Use: Displays a list of users who buzzed in order of which they buzzed. Reset on `!reset`
## !reset
Usage: `!reset`, reaction confirmation

Permission required: `ADMINISTRATOR`

Use: Resets the buzzer, buzz list, and re-mutes everyone who was muted before buzzing.