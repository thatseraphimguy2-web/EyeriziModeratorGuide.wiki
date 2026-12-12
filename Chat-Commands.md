<a id="top"></a>
There are two different kinds of commands on Twitch:
* [Slash](#slash-commands) (`/`)
* [Exclamation mark](#exclamation-mark-commands) (`!`)

## Slash Commands
Slash commands come from Twitch itself, and are where the majority of moderator-based actions will come from. Most slash commands are unavailable to general chatters, and are limited to moderators only.

The most common slash commands you will use are:

### Warn
* `/warn [user] [reason]` - presents the specified user with a warning that they have to accept prior to being able to chat again. Their acceptance of the warning is noted in the moderator logs.
  * `[user]` is a required field, and can either be the chatter's name (i.e. /timeout Eyerizi) or an `@` mention (/timeout @Eyerizi). I personally prefer to use the `@` to ensure I'm spelling the name correctly.
  * `[reason]` technically optional but highly recommended, as it is what is displayed to the user to accept.
  
### Timeout
* `/timeout [user] [duration] [reason]` - prevents a user from chatting for [duration]. They can still view stream and the chat, but they cannot use redeems, post GIFs, or generally interact while timed out. I *believe* they can still gift subs, but I haven't been able to confirm this.
  * `[user]` is required; see example above.
  * `[duration]` is an optional field, and will default to 600 seconds (10 minutes). Can be entered as seconds, or with a modifier (i.e. 2d = 2 days, 6h = 6 hours). Maximum is 1,209,600 seconds, or 2 weeks.
  * `[reason]` is an optional field, and just adds a note to the Moderation log.
* `/untimeout` `[user]` - disables any remaining timeout duration of a timed out user
 
### Banning 
* `/ban [user] [reason]` - permanently bans a user from chatting, or interacting with stream at all. There is an option to prevent banned users from even viewing stream, however I do not know if this has been activated.
  * `[user]` is required; see example above.
  * `[reason]` is optional; see example above.
* `/unban` `[user]` - reverses the ban on the specified user

### Other
* `/poll` - opens the Poll menu - see [Polls](https://github.com/thatseraphimguy2-web/ModeratorGuide/wiki/chat-actions#polls)
* `/prediction` - opens the Prediction menu - see [Predictions](https://github.com/thatseraphimguy2-web/ModeratorGuide/wiki/chat-actions#predictions)
* `/shoutout [user]` - used to highlight a particular user's channel, providing chat a link to easily follow them. There is also a `!shoutout` command; either can be used. Often used to promote Eyerizi's streamer friends in chat if the auto-shoutout doesn't go off
* `/announce [message]` - used to show a particularly highlighted message in chat. It is designed to help chatters know of important information either in the current stream or upcoming streams
* `/raid [user]` - begins the raid countdown into the specified user's channel. Izi will most often be the initiator of this command, but it is good to know just in case
* `/unraid` - cancels any current raid countdown

[Back to top](#top)
  
## Exclamation Mark Commands
Exclamation mark commands are added by various bots within chat, and therefore have a wide variety of uses. Some of these may be limited to moderators, but many are often available to the general chat.
  
There are three primary chat bots that are used in Izi's channel:
* Sery bot
* Nightbot
* MixItUp (a.k.a Eyerizibot)

### Sery-bot
Full command list [here](https://docs.sery.bot/commands/all-commands-az/) - note that not all of these commands are active.
Sery is more of a fellow moderator than a chat bot, but has still accumulated a fair share of chat commands from its' development over the years. The ones most used in Avira's chat are `!dadjoke` or the various animal fact commands. These are available to all chatters.

### StreamElements
Command list [here](https://nightbot.tv/commands/custom).
Nightbot is the bot we (as moderators) have the most control over. Kitt and Seraphim have manager access, and can add custom JavaScript commands without needing to type in-chat. It is mostly being used just for that purpose, and controls the naughty and nice list commands.

### MixItUp
The MixItUp bot is the main one in chat, but is controlled almost entirely through the desktop application. Things like quotes, tracking the daily spores, and determining how stinky someone is are all powered through MixItUp. As the control is done through the desktop, only Izi (and maybe Kitt) has the power to add, change, or remove commands.

[Back to top](#top)
