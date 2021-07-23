# Preface
All commands and command related permissions are changeable! All what follows are the default settings!<br>
<b>Tip: If for a permission group only one permission is to be assigned in each case, in order to make everything somewhat simpler, one can set in commands.yml with all commands these. So you save work. Just drag the yml over to the other servers.</b>

# Meaning of characters
Commands always use characters to describe states. Here follows therefore a list to the understanding.
* [] = argument is optional
* <> = argument must be used
* [<> <> []] = argument row is optional, however if used argument 1 and 2 are obligatory, argument 3 is further optional
* <[] <>> [] [] = argument row is mandatory, however if 2 arguments are specified, the 1 argument is no longer optional.

# Scc Base
|Use|Description|Features|
|----------|-----------|-----------|
|**/scc**|Info command. Returns all included commands from the plugin, |BungeeCord & Spigot|
|**/scc book &lt;name of book&gt;**|Opens a book which has been signed with /scc item. Only signed books work.|Spigot|
|**/scc broadcast &lt;Message...&gt;**|Write a broadcast message to all players. Can be executed by console. If a Spigotconsole runs this and BungeeCord is connected, the message will be transmitted to the BungeeCord and sent to all players on the network.|BungeeCord & Spigot|
|**/scc channel &lt;Channel&gt;**|Enables or disables Channel|BungeeCord & Spigot|
|**/scc channelgui**|Opens a menu where the channels can be activated or deactivated.|Spigot|
|**/scc ignore &lt;player name&gt;**|Takes or sets the player on the own ignore list|BungeeCord & Spigot|
|**/scc ignorelist [player name]**|Opens own or specified player's ignore list|BungeeCord & Spigot|
|**/scc item**|Opens a menu where you can set items for your replacers in chat|Spigot|
|**/scc item rename &lt;Old name&gt; &lt;New name&gt;**|Renames the access name for the replacers.|Spigot|
|**/scc item replacer**|Displays all replacers.|Spigot|
|**/scc mute &lt;player name&gt; [Format: y:&lt;number&gt;;M:&lt;number&gt;;d:&lt;number&gt;;H:&lt;number&gt;;m:&lt;number&gt; or s:&lt;number&gt; ... (Multiple entries possible]**|Mutes a player. y = years, M = months, d = days, H = hours, m = minutes, and s = seconds. Ex: y:2 M:10 H:5 means that the player is unmuted for 2 years, 10 months and 5 hours.|BungeeCord & Spigot|
|**/scc unmute &lt;player name&gt;**|Mute a player|BungeeCord & Spigot|
|**/scc option**|Intermediate command|BungeeCord & Spigot|
|**/scc option channel**|Enables or disables the message when joining which channels you have enabled|BungeeCord & Spigot|
|**/scc option join**|Enables or disables the messages when players join or leave the server.|BungeeCord & Spigot|
|**/scc option spy**|Enables or disables the spy function|BungeeCord & Spigot|
|**/scc updateplayer &lt;player name&gt;**|Updates all channels of the specified player according to usage rights|BungeeCord & Spigot|
||||
|**/scc pc**|Intermediate command|BungeeCord & Spigot|
|**/scc pc ban &lt;channel name&gt; &lt;player name&gt;**|Ban the player from the pc.|BungeeCord & Spigot|
|**/scc pc changepassword &lt;Channel name&gt; &lt;New password&gt;**|Changes the password of the permanent channel|BungeeCord & Spigot|
|**/scc pc channels &lt;Channel name&gt;**|Displays all permanent channels with info command|BungeeCord & Spigot|
|**/scc pc chatcolor &lt;Channel name&gt; &lt;ChatColor&gt;**|Changes the base color of the permanent channel|BungeeCord & Spigot|
|**/scc pc create &lt;ChannelName&gt; [Password]**|Creates a permanent channel optionally with password|BungeeCord & Spigot|
|**/scc pc delete &lt;channel name&gt; [confirm]**|Deletes the PC.|BungeeCord & Spigot|
|**/scc pc info &lt;channel name&gt;**|Information output for the PC.|BungeeCord & Spigot|
|**/scc pc inherit &lt;channel name&gt; &lt;player name&gt;**|Inherit the PC.|BungeeCord & Spigot|
|**/scc pc invite &lt;channel name&gt; &lt;player name&gt;**|Invites a player to the pc.|BungeeCord & Spigot|
|**/scc pc join &lt;channel name&gt; [password]**|Join a PC.|BungeeCord & Spigot|
|**/scc pc kick &lt;channel name&gt; &lt;player name&gt;**|Kicks a player from the PC.|BungeeCord & Spigot|
|**/scc pc leave &lt;channel name&gt; [confirm]**|Leaves the PC.|BungeeCord & Spigot|
|**/scc pc namecolor &lt;Channel name&gt; &lt;ColorCode&gt;**|Changes the color of the name of the PC.|BungeeCord & Spigot|
|**/scc pc player &lt;Player name&gt;**|Displays all PCs of the player.|BungeeCord & Spigot|
|**/scc pc rename &lt;Channel name&gt; &lt;New name&gt;**|Renames the PC.|BungeeCord & Spigot|
|**/scc pc symbol &lt;Channelnamen&gt; &lt;Symbol&gt;**|Changes the access symbol of the PC. The actual symbol for permanent channels must still be written in front of it.|BungeeCord & Spigot|
|**/scc pc unban &lt;channel name&gt; &lt;player name&gt;**|Unban the player in the PC so he can join again.|BungeeCord & Spigot|
|**/scc pc vice &lt;channel name&gt; &lt;player name&gt;**|Promotes a player to vice or demotes him.|BungeeCord & Spigot|
||||
|**/scc tc**|intermediate command|BungeeCord & Spigot|
|**/scc tc ban &lt;player name&gt;**|Ban a player from the TC.|BungeeCord & Spigot|
|**/scc tc changepassword &lt;Password&gt;**|Changes the password of the TC.|BungeeCord & Spigot|
|**/scc tc create &lt;Channel name&gt;**|Creates a TC.|BungeeCord & Spigot|
|**/scc tc info**|Gives all info from the TC.|BungeeCord & Spigot|
|**/scc tc invite &lt;player name&gt;**|Invites a player to the temporary channel.|BungeeCord & Spigot|
|**/scc tc join &lt;channel name&gt;**|joins the temporary channel.|BungeeCord & Spigot|
|**/scc tc kick &lt;player name&gt;**|Kicks the player from the TC.|BungeeCord & Spigot|
|**/scc tc leave**|Leaves the TC.|BungeeCord & Spigot|
|**/scc tc unban &lt;player name&gt;**|Unbans the player from the TC so he can join again.|BungeeCord & Spigot|
||||
|**/msg &lt;Player name&gt; &lt;Message...&gt;**|Writes a message to a player. All players who are online are tabbar.|BungeeCord & Spigot|
|**/re &lt;Player name&gt; &lt;Message...&gt;**|Writes a message to a player. All players who have already written with you are tabbar.|BungeeCord & Spigot|
|**/r &lt;Message...&gt;**|Write a message to the player who wrote you a message last.|BungeeCord & Spigot|
|**/w &lt;Player name&gt; &lt;Message...&gt;**|Dedicated command for the console to write to players. If a Spigotconsole executes this command AND Bungeecord is turned on, the message will be uploaded to Bungeecord and sent to the player on the whole network.|BungeeCord & Spigot|
|**/clch**|Missing**|BungeeCord & Spigot|
||||
|**/mail**|Show all unread mails.|BungeeCord & Spigot|
|**/mail lastmails &lt;page number&gt; &lt;player name&gt;**|Displays the last messages.|BungeeCord & Spigot|
|**/mail read &lt;ID&gt;**|Reads the mail.|BungeeCord & Spigot|
|**/mail send &lt;Player name (multiple separated with @)&gt; &lt;Subject...&gt; &lt;Separator from config&gt; &lt;Message...&gt;**|Sends a mail. Ex: **/mail send Avankziar@Tragur@kuroinuki This here is the subject &lt;Separator from the config&gt; This is the message. &cColors as well as all replacers of the chat are possible. Commands, Item etc.**|BungeeCord & Spigot|