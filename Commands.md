**A list of all the avaliable commands** <br>

_All commands are avaliable to be used with Discords slash-command integration. Commands that contain usernames can handle [mentions](https://github.com/skillor/Spark/wiki/Good-to-know#mentions)_
<br>
<br>

## User Commands

<kbd>/help</kbd> - A short list of avaliable commands

<kbd>/coinflip</kbd> - Toss a coin to your Witcher

<kbd>/random</kbd> - Generate a random number <br>
<kbd>/random {character1} {character2} {...}</kbd> - Give out one of the stated characters (number, letter, emoji, ...)

<kbd>/dice</kbd> - Rolls a six-sided dice

<kbd>/leaderboard</kbd> - Shows the ten users with the highest levels

<kbd>/profile</kbd> - Shows your profile-card <br>
<kbd>/profile {username}</kbd> - Show another users profile-card

<kbd>/boost</kbd> - See which user you are boosting and who is boosting you <br>
<kbd>/boost {username}</kbd> - Boost this user

<kbd>/promo</kbd> - Get your own promo code via direct messages from Spark
<br>
<br>
<br>

## Admin Commands

<kbd>/lvlsys</kbd> - Settings of the level system <br>
<kbd>/lvlsys update</kbd> - Instantly apply changes to the level system <br>
<kbd>/lvlsys get</kbd> - Display the current level system <br>
<kbd>/lvlsys set {level} {role_id}</kbd> - Add a role which is given to a user on levelup for the specified level <br>
<kbd>/lvlsys remove {level}</kbd> - Delete the role at specified level from the level system <br>
<kbd>/lvlsys blacklist {username}</kbd> - Blacklist a user from gaining xp <br>
<kbd>/lvlsys whitelist {username}</kbd> - Remove a user from the blacklist

<kbd>/setlvl {value}</kbd> - Set your own level to the specified value <br>
<kbd>/setlvl {value} {username}</kbd> - Set another users level <br>

<kbd>/settings</kbd> - Settings of Sparks backend <br>
<kbd>/settings get</kbd> - Display all the avaliable settings and their currend values <br>
<kbd>/settings get {setting name}</kbd> - Display the specified setting and it's value <br>
<kbd>/settings set {setting name} {value}</kbd> - Change a settings value <br>
<kbd>/settings reset {setting name}</kbd> - Reset a setting to it's default value <br>

<kbd>/info</kbd> - Get detailed information about yourself <br>
<kbd>/info {username}</kbd> - Get detailed information about another user

<kbd>/send {message}</kbd> - Let Spark send a message in the servers [system channel](https://github.com/skillor/Spark/wiki/Good-to-know#server-system-channel) <br>
<kbd>/send {channel_id} {message}</kbd> - Let Spark send a message in any text-channel

<kbd>/clear {number of messages}</kbd> - Clear the last few messages of a text-channel <br>
<kbd>/clear all</kbd> - Clear every message in a text-channel

<kbd>/ranking-all</kbd> - Posts all profile cards of all server members

<kbd>/reaction</kbd> - Configure custom respondes for specific trigger words <br>
<kbd>/reaction get</kbd> - Show all active reactions <br>
<kbd>/reaction add {trigger} {reaction}</kbd> - Add a new reaction <br>
<kbd>/reaction remove {trigger}</kbd> - Remove a reaction <br>

<kbd>/mreact</kbd> - Let the bot perform certain actions on message reactions <br>
<kbd>/mreact get</kbd> - Show all message reactions <br>
<kbd>/mreact add</kbd> - Show more information on how to setup a message reaction <br>
<kbd>/mreact add {message_id} {reaction_emoji}</kbd> - Just add an emoji as a reaction to an existing message <br>
<kbd>/mreact add {message_id} {reaction_emoji} add-role {role_id}</kbd> - On message reaction give users a role. The user can't undo this action <br>
<kbd>/mreact add {message_id} {reaction_emoji} trigger-role {role_id}</kbd> - On message reaction give users a role. By removing their reaction users will loose the specified role <br>
<kbd>/mreact add {message_id} {reaction_emoji} dm {dm_conten}</kbd> - On message reaction send users a direct message <br>
<kbd>/mreact remove {message_id} {reaction_emoji}</kbd> - Remove a message reaction <br>