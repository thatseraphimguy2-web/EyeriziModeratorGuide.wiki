<a id="top"></a>
While the vast majority of moderation activities can be done in regular chat view, there are some tasks that can only be done through Moderator View. In addition, you are presented with more information, history, logs etc. in Mod View. To access it, either click on the sword icon below chat (on desktop) or tap the three dots beside the text box and select "Moderator View" (on mobile).  

* [Desktop](#desktop)
* [Mobile](#mobile)
  
# Desktop
The initial appearance on desktop may be slightly overwhelming, but one of the best things about Mod View is how much you can customise it to your needs. For any of the available modules, you can click the three vertical dots and select "Minimize to Dock" to have it moved to the side bar. Conversely, you can click any of the icons on the side bar, click the three vertical dots, and select "Move to Grid" to have it appear on screen. You can also select "Popout" to have that module appear in its own browser window, freeing up space in the grid while maintaining visibility. You can also rearrange and resize the grid as needed.
  
This is typically the layout I use:  
<img width=100% height=100% src="https://github.com/user-attachments/assets/95599745-4a2d-433b-9b9d-ee90dea0dcdc" />
  
<a id="desktop"></a>
The modules are:
* [Stream](#stream)
* [Chat](#chat)
* [Mod Actions](#mod-actions)
* [AutoMod Queue](#automod-queue)
* [Active Mods](#active-mods)
* [Whispers](#whispers)
* [Suspicious User Activity](#suspicious-user-activity)
* [Unban Requests](#unban-requests)
* [Predictions](#predictions)
* [Batch Reporting Tool](#batch-reporting-tool)
* [Activity Feed](#activity-feed)
* [Reward Requests Queue](#reward-request-queue)
* [Community](#community)

## Stream
This pane holds the video player for the stream, along with stream information like concurrent viewers, stream tags, category, and title.
  
[Back to desktop list](#desktop)

## Chat
This pane holds the chat box, and retains all of the normal chat commands and actions available in regular mode. Click the three vertical buttons in the top left hand corner to access your personal chat settings (similar to the gear icon in normal view), and the gear icon in Moderator View to access global chat settings.

### Shield Mode
This is a "panic button" that locks down chat with a single click. For Avira, the settings are as follows:  
* Followers-Only Chat
* 30 second Slow Mode (each chatter can only send one message every 30 seconds)
* Chat Delay of 6 seconds (doesn't affect mods)
* GIFs disabled
* Raids disabled
* Chat cleared (for non mods)
This will allow us to get on top of any unruly raids or an influx of bots.

### Subscribers-Only Chat
This restricts the chatters to only include people who have a current subscription. Mods and VIPs are exempt from this, and can chat as normal.

### Emote-Only Chat
This restricts chatters to only using emotes. This does NOT include 7tv emotes or traditional emoji, only emotes accessed through Twitch itself. Mods and VIPs are exempt from this, and can chat as normal.

### Followers-Only
This restricts chat to only people who are currently following the channel. This can be set to 0 seconds (i.e. they just have to be following), or a duration that you have had to be following for before you're able to chat.

### Slow Mode
This restricts each chatter to only posting a message every X seconds. Mods and VIPs are exempt from this, and can chat as normal.

### Blocked and Permitted Terms
This is where particular words can be added or removed from AutoMod's filter. See [Automod Queue](#automod-queue) for more information.
  
[Back to desktop list](#desktop)

## Mod Actions
This is a log of all actions taken by moderators - things like deleting messages, shouting out other streamers, or giving warnings will all appear here.
  
[Back to desktop list](#desktop)

## AutoMod Queue
Any messages held by AutoMod will appear here, along with the reason why it was held and who permitted/denied it. You will also be given the option to add the caught term as a permitted term, meaning AutoMod will allow messages containing that term through in the future (useful if the streamer decides to nickname a character after a bodily fluid). Conversely, you can specify terms to be blocked that will hold those messages in chat.
  
[Back to desktop list](#desktop)

## Active Mods
This is just a list of all moderators, grouped into those with an active connection to chat and those without.
  
[Back to desktop list](#desktop)

## Whispers
This will show any whispers (Twitch DMs) that have been sent to you personally - you won't see other moderator's whispers.
  
[Back to desktop list](#desktop)

## Suspicious User Activity
Some Twitch users are flagged as suspicious, often through either repeated timeout/bans or reports from other channels. These show up with a yellow highlight in chat, and their activity is logged here.
  
[Back to desktop list](#desktop)

## Unban Requests
Once someone has been banned, they have an option to submit an appeal. Once submitted, you can either choose to uphold the ban, preventing further appeals, or you can revert the ban. Even if the ban is upheld, the user can be unbanned again later manually.
  
[Back to desktop list](#desktop)

## Predictions
See [Predictions](https://github.com/thatseraphimguy2-web/ModeratorGuide/wiki/chat-actions#predictions).
  
[Back to desktop list](#desktop)

## Batch Reporting Tool
This allows for bulk reporting of banned or timed out users - useful for if there is a surge of bots or an unruly raid where multiple users need to be reported.
  
[Back to desktop list](#desktop)

## Activity Feed
This module shows all chat activity that is not sending a message. The main ones you'll see are:
* Bits use
* Follows
* Subscriptions (both gifted and not)
* Channel point use
* Raids
* Watch streaks
This is most useful in the context of a Subathon, where the activity feed can be monitored for events that may otherwise have been missed.
  
[Back to desktop list](#desktop)

## Reward Requests Queue
This is where channel point redeems are managed. The system is odd - when a channel point redeem is used, it sends a "request" to the queue. This request can be approved or denied by moderators. However, in most cases, the redeem is handled by an external party (in our case, MixItUp), where it bypasses the queue completely, and appears on-stream or in-chat almost instantaneously. There are exceptions (such as the Shiny Rock redeem) that need to be handled manually, but for the most part the Reward Requests queue can be ignored.
  
Another exception is the refunding of channel points, either if a redeem is broken, missed, or in the case of moderators, deliberately refunded. To do this, I often find it easier to click the "<" in the Reward Requests Queue panel. This will show a list of each redeem, and the number of queued requests for each one. Clicking into each list allows you to either "Complete" or "Reject" redeems, either individually or in bulk. Completing a redeem will remove it from the queue, where Rejecting it will refund channel points to the user. Even if a redeem has already been completed (such as throwing Rupees or spawning the Keys of Doom) it can be Rejected to refund the points.
  
<img width="902" height="873" alt="Screenshot 2026-11-14 170950" src="https://github.com/user-attachments/assets/4b7838c3-b106-41ef-b9d8-78b5a33adcb5" />
  
[Back to desktop list](#desktop)

## Community
This is not part of the panels on the left-hand side, but instead a hidden tab on the right-hand side. When expanded, this breaks down all current members of the stream by category:
* Broadcaster
* Moderators
* VIPs
* Chat Bots
* Viewers
  
[Back to top](#top)

# Mobile
The Mod View on mobile is quite significantly different from the Desktop view. The buttons along the bottom are:
* [AutoMod Queue](#automod-queue)
* [Activity Feed](#activity-feed)
* [Chat](#chat)
* [Mod Actions](#mod-actions)
* [Predictions](#predictions)
* [Quick Menu](#quick-menu)
* [Reward Requests Queue](#reward-request-queue)
  
As most of the modules perform the same functions as on Desktop, I have linked back to the sections above. The only one that is different is...

## Quick Actions
This is a series of buttons that allow for quick access to several different moderator functions, and is probably one of the most useful parts of mobile Mod View. I'll be honest - I haven't tried many of these options, as I prefer moderating through chat itself.
  
<img width=50% height=50% src="https://github.com/user-attachments/assets/7bb87834-38f1-4960-9e3f-422884b6da20" />

[Back to top](#top)