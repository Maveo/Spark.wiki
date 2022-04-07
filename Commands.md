**A list of all the avaliable commands** <br>

_All commands are avaliable to be used with Discords slash-command integration. Commands that contain usernames can handle [mentions](https://github.com/Maveo/Spark/wiki/Good-to-know#mentions)_
<br>
<br>

## User Commands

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

<kbd>/levelsystem get</kbd> - Display the current level system <br>
<kbd>/levelsystem set {level} {role_id}</kbd> - Add a role which is given to a user on levelup for the specified level <br>
<kbd>/levelsystem remove {level}</kbd> - Delete the role at specified level from the level system <br>
<kbd>/levelsystem blacklist {username}</kbd> - Blacklist a user from gaining xp <br>
<kbd>/levelsystem whitelist {username}</kbd> - Remove a user from the blacklist

<kbd>/levelsystem set-level {username} {level}</kbd> - Set a users level <br>

<kbd>/settings get {setting name}</kbd> - Display the specified setting and it's value <br>
<kbd>/settings set {setting name} {value}</kbd> - Change a settings value <br>
<kbd>/settings reset {setting name}</kbd> - Reset a setting to it's default value <br>

<kbd>/send {channel} {message}</kbd> - Let Spark send a message in any text-channel
