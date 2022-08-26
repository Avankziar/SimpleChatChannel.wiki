Note: When talking about color code, it means the old color code "&x" and the new hex code "&#xxxxxx".

# Plugin
Status 31.05.2021
plugin.yml
```
name: SimpleChatChannels
main: main.java.me.avankziar.scc.spigot.SimpleChatChannels
version: 40
author: Avankziar
api version: 1.16
description: A chat plugin
softdepend: [AfkRecord]
```

bungee.yml
```
name: SimpleChatChannels
main: main.java.me.avankziar.scc.bungee.SimpleChatChannels
version: 40
author: Avankziar
softdepends: [AfkRecord]
```
# Config
## IFH Administration
```
useIFHAdministration: true //If true, then Scc uses everything from the IFH provider of the interface administration for the language, server and mysql.
IFHAdministrationPath: scc //The Path for the IFH Administration
```
## Basic
```
Language: GER //ENG for English, GER for German, for the rest see language
Server: economy //What the spigot server is called. (On Bungeecord it doesn't matter).
IsBungeeActive: true //Ob Bungeecord is active (On Bungeecord it doesn't matter).
```
## Mysql
```
Mysql:
  Status: true
  Host: 127.0.0.1
  Port: 3306
  DatabaseName: mydatabase
  SSLEnabled: false
  AutoReconnect: true
  VerifyServerCertificate: false
  User: admin
  Password: not_0123456789
```
## Mail
```
Use:
  Mail: true //Do you use the mail commands? Otherwise they won't be loaded at all.
Mail:
  UseChannelForMessageParser: Global //The "channel" in which the mails are formatted.
  ConsoleReplacerInSendedMails: Console //The name of the console, if the console writes mails.
  CCSeperator: '@' //The CC seperator, aka if you want to write to multiple players, like Avankziar@Tragur@kuroinuki etc.
  SubjectMessageSeperator: <> //The seperator between subject and the actual message.
```
## Predefined channels
```
PrivateChannel:
  UseDynamicColor: true //If you want you can have a choice of colors for the private chat, see more at PrivateChannel.
  DynamicColorPerPlayerChat:
  - '&#F5A9F2'
  - '&#F7819F'
  - '&#FA58F4'
  - '&#FE2E64'
  - '&#FF00FF'
  - '&#DF013A'
  - '&#B404AE'
  - '&#8A0829'
  - '&#D0A9F5'
  - '&#D0A9F5'
  - '&#9A2EFE'
PermanentChannel:
  AmountPerPlayer: 1 //What amount of permanent channels may exist per player as owner.
  InviteCooldown: 60 //How long you have to wait until you are allowed to invite someone again in seconds.
TemporaryChannel:
  InviteCooldown: 60 //How long you have to wait until you are allowed to invite someone again in seconds.
```
## Other
```
Mute:
  SendGlobal: true //Should, when someone is muted, broadcast the global.
MsgSoundUsage: true //Ob the sound output be issued globally?
JoinMessageDefaultValue: true //Defines if at the beginning the Join and Leaves messages must see the players and disabled or enabled.
CleanUp:
  RunAutomaticByRestart: true //Should the cleanup be executed at all?
  DeletePlayerWhichJoinIsOlderThanDays: 120 //How long a player has to be unjoined for his data to be deleted.
  DeleteReadedMailWhichIsOlderThanDays: 120 //How old must a read mail be for it to be deleted.
```
## ChatReplacer
There is a lot that can be done here. Concretely, it usually always follows a scheme.
Mostly there is a beginning, middle and end.
Beginning and end define the replacer. Aka which one is meant here. The middle part defines the content.
Here are some examples:
|Function|ChatInput|What comes out|Note|
|---------|---------|---------|---------|
|Suggested command|cmd/warp+spawn+Avankziar|&7[&fClickCmd: warp spawn&7] (with the click command /**warp spawn** and a hover)|The + is a placeholder in the command to indicate that a ' ' space should actually go here.|
|immediately executed command|cmd//warp+spawn+Avankziar|&7[&fClickCmd: warp spawn&7] (with the click command /**warp spawn** and a hover)|Attention, the command is not put into the chat line by the player, but executed directly after the click.|
|Item|&lt;item:UltraHacke&gt;|**The name of the item will come here. If the item doesn't have one, the material will come here.**|Will only work if you have set an item to **/scc item** and renamed it to **UltraHacke** with **/scc item rename**.|
|Book|&lt;book:Rulebook&gt;|**Here will come the name of the book.**|Will only work if you have set a signed book in **/scc item** and renamed it with **/scc item rename** that to **Rulebook**.|
|Emoji|Start part of emoji, path in emoji.yml(for example: umbrella) and end part of emoji|☂|Since each server will most likely want to use their own emojis, I only submitted one. More about this at Emojis.|
|mention|@@Avankziar|&4Avankziar (and if allowed a sound)|/|
|position|&lt;pos&gt;|&7[&9%server% &dworldname &eX-value Y-value Z-value&7]|/|
|New line|~ ! ~ (Without space)|(A new line is started.|/|
```
Note that there must be a space before and after the function.
ChatReplacer:
  Command:
    RunCommandStart: cmd// 
    SuggestCommandStart: cmd/
    CommandStartReplacer: '&7[&fClickCmd: '
    CommandEndReplacer: '&7]'
    SpaceReplacer: +
  Item:
    Start: <item
    Seperator: ':'
    End: '>'
  Book:
    Start: <book
    Seperator: ':'
    End: '>'
  Emoji:
    Start: :|
    End: '|:'
  Mention:
    Start: '@@'
    Color: '&4
    SoundEnum: ENTITY_WANDERING_TRADER_REAPPEARED
  Position:
    Replacer: <pos>
    Replace: '&7[&9%server% &d%world% &e%x% %y% %z%&7]'
  NewLine: ~!~
```
## Gui
```
Gui:
  ActiveTerm: '&a✔' //When a value is true, this is displayed instead.
  DeactiveTerm: '&c✖' //When a value is false, this is displayed instead.
  Channels:
    RowAmount: 6 //The size of the gui.
GuiList: //Do not touchy
- CHANNELS
- DUMMY
```
# Permission
The following permissions are extra permissions. The permissions of commands are self-explanatory and are located in the commands.yml like the extra permissions.
|Permission path|Description|
|---------|---------|
|Bypass.Color.Channel|The simple permission to use colors in channels, if this can be used actively in the channel.|
|Bypass.Color.Bypass|The permission to bypass the channel to use it anyway.
|Bypass.Item.Channel|The simple permission to use an item in a channel, if it can be used actively in the channel.
|Bypass.Item.Bypass|The permission to bypass the channel and still use it.|
|Bypass.Book.Channel|The simple permission to use Book in channels, if it can be used actively in the channel.|
|Bypass.Book.Bypass|The permission to bypass the channel and still use it.|
|Bypass.RunCommand.Channel|The simple permission to use RunCommands in channels, if this is allowed to be used actively in the channel.|
|Bypass.RunCommand.Bypass|The permission to bypass the channel to use it anyway.|
|Bypass.SuggestCommand.Channel|The simple permission to use SuggestCommand in channels, if it is allowed to be used actively in the channel.|
|Bypass.SuggestCommand.Bypass|The permission to bypass the channel to still use it.|
|Bypass.Website.Channel|The simple permission to use a website in a channel, if it is allowed to use it actively in the channel.|
|Bypass.Website.Bypass|The permission to bypass the channel and still use it.|
|Bypass.Emoji.Channel|The simple permission to use emoji in channels, if it can be used actively in the channel.|
|Bypass.Emoji.Bypass|The permission to bypass the channel to use it anyway.|
|Bypass.Mention.Channel|The simple permission to use mentions in channels, if this can be used actively in the channel.|
|Bypass.Mention.Bypass|The permission to bypass the channel and still use it.|
|Bypass.Position.Channel|The simple permission to use positions in channels, if this can be used actively in the channel.|
|Bypass.Position.Channel|The simple permission to use positions in channels, if this can be used actively in the channel.|
|Bypass.Position.Bypass|The permission to bypass the channel to use it anyway.|
|Bypass.Sound.Channel|The simple permission to hear the sound on mentions.|
|Bypass.Ignore|Bypass to be able to write to players who ignore you.|
|Bypass.OfflineChannel|Bypass to be able to write to players who have disabled private messaging.|
|Bypass.PermanentChannel|Bypass for PC commands like info, delete and player.|
|Bypass.BookOther|Allows you to read books that other players have posted.|
|Bypass.Mail.ReadOther|Allows to read mails from other players.|
|Custom.ItemReplacerStorage|At the end of the permission must be a number that determines how many inventory lines (9*x) of items the player is allowed to put.|
# Language
The plugin supports ~ 500 custom languages. However, only English and German are included from the beginning. The rest you can see here:
![](https://user-images.githubusercontent.com/48923414/103370012-fab64d80-4acb-11eb-9b3f-3e7a133d0e4c.JPG)
# ChatTitle
A chat title is a nicer paraphrase for prefixes and suffixes. Other than in the older versions, they can now be created completely dynamically.<br>
The properties of ChatTitle are as follows:
|Property/Path|Expected Value|Description|
|------------|------------|------------|
|UniqueIdentifierName|String|Internal definition|
|IsPrefix|Boolean|true for prefix, false for suffix|
|InChatName|Text|The full text of the ChatTitle with color code etc|
|InChatColorCode|Text|The color code representing the ChatTitle|.
|SuggestCommand|Text|The text which should appear as suggestion in the chat line when clicking on the ChatTitle. Does not have to be a command.|
|Hover|Text|The text that should appear as hover when hovering over the ChatTitle but not clicking.|
|Permission|Text|The permission which defines which player has this ChatTitle.|
|Weight|Integer|The weight of the ChatTitle. Determines in which order the ChatTitle will be displayed. The ChatTitle with the highest weight is always shown first.|

For the ChatTitle all properties are important, means, all must be given so that the ChatTitle can be loaded.<br>
When starting the server you can see if a ChatTitle could not be loaded because of an error.
# Channels
Channels defined the virtual space where you write in. they can be defined in the channels.yml. Unlike in older versions, they can now be created dynamically.<br>
The property of channels are as follows:<br>
*Important value describes that this value must always be specified.
|Property/Path|Expected Value|Important Value|Description|
|------------|------------|------------|------------|
|UniqueIdentifierName|Text|Yes|Internal definition|
|Symbol|Text|Yes|InputSymbol, "NULL" for no symbol.|
|InChatName|Text|Yes|Ingame chat name, full text with color code|
|InChatColorMessage|Text|Yes|Ingame chat color code, which will be used for the messages posted in this channel|
|Permission|Text|Yes|The permission to post in the channel. At each join, each channel is checked to see if the permissions are still there. If not, the join will be revoked.|
|JoinPart|Text|Yes|The part that is shown when joining under "Active Channels:".
|ChatFormat|Text as format|Yes|The general formal, structure, of the channel. More about this in ChatFormat.|
|UseIncludedServer|TextList|No|Activates the IncludedServer function|
|IncludedServer|TextListe|Nein|IncludedServer now enables channels to match the servers where the player(s) are located with the list. As long as the players are on the servers named in the list, they can write or receive messages in the channel.|
|UseExcludedServer|TextList|No|Activates the ExcludedServer function|
|ExcludedServer|TextListe|Nein|ExcludedServer now enables channels to match the servers where the player(s) are located with the list. As long as the players are NOT on the servers that the list names, they can write or receive messages in the channel.|
|UseSpecificServer|Boolean|No|Truth value which defines if only the players with the permission can read a message if the sender is on the same spigot server. UseSpecificServer, UseSpecificsWorld and UseBlockRadius are mutually exclusive. The server is always served first, then the world and only last the block radius.
|UseSpecificsWorld|Boolean|No|True value, which defines whether only the players with the permission can read a message, if the sender is on the same world. UseSpecificServer, UseSpecificsWorld and UseBlockRadius are mutually exclusive. The server is always served first, then the world and only last the block radius.
|UseBlockRadius|Integer/Integer|No|Defines the block radius if you have permission to see the message only within a certain range. UseSpecificServer, UseSpecificsWorld and UseBlockRadius are mutually exclusive. The server is always served first, then the world and only last the block radius.
|MinimumTimeBetweenMessages|Long/Integer|No|Time in milliseconds how long you have to leave between your messages in this channel.|
|MinimumTimeBetweenSameMessages|Long/Integer|No|Time in milliseconds, how long you have to leave between your same messages, Aka advertisements etc., in this channel.|
|PercentOfSimiliarityOrLess|Double/Float|No|Whether messages are "equal" is determined by this value, in percent. The percentage of equality of messages must be less than or equal to the specified value.
|TimeColor|Text|No|The color code for the TimeReplacer.|
|PlayernameCustomColor|Text|No|An additional color code for player names, if you don't want to take the color codes of the ChatTitle.
|OtherPlayernameCustomColor|Text|No|An additional color coder for player names, for the credited player, if you don't want to use the color codes of the ChatTitle.
|SeperatorBetweenPrefix|Text|No|Seperator character between each prefix.
|SeperatorBetweenSuffix|Text|No|Seperator characters between the suffixes.|
|MentionSound|Enum as text|No|Defines which sound should be played when being "Mentioned".|
|ServerConverter|Text as format|No|Format that defines how ServerReplacers should be displayed. The format is divided with ;. The first value is the internal designation for the server designation. Since the bungeecord has no internal designation, "proxy" is taken for it. The second value represents the ingame chat full text. The third value represents the ClickEvent text, which is set as a suggestion in the chat line when you click on the server. The last value represents the hover text which appears when hovering over the ingame chat server name with the mouse.
|WorldConverter|Text as format|No|Format, which defines how WorldReplacers should be displayed. The format is divided with ;. The first value is the internal name for the world label. The second value represents the ingame chat full text. The third value represents the ClickEvent text, which is set as a suggestion in the chat line when you click on the world. The last value represents the hovertext which appears when hovering over the ingame chat world name with the mouse.
|UseColor|Boolean|No|Truth value which defines if players who have the simple color right are allowed to use it in this. Aka are allowed to write in other colors. The BypassPermission bypasses this truth value.|
|UseItemReplacer|Boolean|No|Truth value which defines if players who have the simple item right are allowed to use it in this one. The BypassPermission bypasses this truth value.|
|UseBookReplacer|Boolean|No|Truth value which defines if players who have the simple item right are allowed to use it in this one. The BypassPermission bypasses this truth value.|
|UseRunCommandReplacer|Boolean|No|Truth value which defines if players who have the simple item right are allowed to use it in this one. The BypassPermission bypasses this truth value.|
|UseSuggestCommandReplacer|Boolean|No|Truth value which defines if players who have the simple item right are allowed to use it in this one. The BypassPermission bypasses this truth value.|
|UseWebsiteReplacer|Boolean|No|Truth value which defines if players who have the simple item right are allowed to use it in this one. The BypassPermission bypasses this truth value.|
|UseEmojiReplacer|Boolean|No|Truth value which defines if players who have the simple item right are allowed to use it in this one. The BypassPermission bypasses this truth value.|
|UseMentionReplacer|Boolean|No|Truth value which defines if players who have the simple item right are allowed to use it in this one. The BypassPermission bypasses this truth value.|
|UsePositionReplacer|Boolean|No|Truth value which defines if players who have the simple item right are allowed to use it in this one. The BypassPermission bypasses this truth value.|

Note: The *NULL* channel defines the channel which does not need an input symbol. Logically, there can only be one that is defined this way.<br>
Note: There are ALWAYS 3 channels (Private, Permanent and Temporary) predefined. Almost all values can be changed from these three. The exception is the icon. Permanent and Temporary cannot be **NULL**. If this is implemented, the default symbols are used. In private, the symbol is always ignored, because a command is used. For this in the private is ALWAYS the Booean of the *Mention*, thus the mention issued.<br>
Notes: How to use chatreplacer, you can read in the section with the same name.
## ChatFormat
The chat format describes the general arrangement of the chat in this channel. The ChatFormatReplacers represent, where which Infomartionen are indicated. These Replacers are:<br>
*Note: If in the Replacer "other" occurs, it always designates the other player in a private conversation. (And only there it works)*
|Replacer|Description|
|----------|----------|
|%time%|The time in the format *HH:mm*, as hours and minutes.|
|%times%|The server time in the format *HH:mm:ss*, as hours, minutes and seconds.|
|%server%|The server on which player is located. Here, if a ServerReplacer exists in the channel for this server, the server will have a FullText, Hover, and ClickEvent.|
|%other_server%|The server on which the player is located. If a ServerReplacer exists in the channel for this server, the server will be equipped with a FullText, Hover and ClickEvent.|
|%world%|The world on which the player is located. Thereby, if a WorldReplacer exists in the channel for this server, the world will be equipped with a FullText, Hover and ClickEvent.|
|%other_world%|The world on which the player is located. Thereby, if a worldReplacer exists in the channel for this server, the world will be equipped with a FullText, Hover and ClickEvent.|
|%newline%|A new line will be started.|
|||
|%channel%|Creates a text with the ingame chat name, an informative hover and as a click event the symbol of the channel to be able to write directly in the channel.|
|%prefixhigh%|The highest prefix of the player.|
|%prefixall%|All prefixes of the player sorted from highest to lowest. These are separated by the channel separator of the prefixes.|
|%prefixlow%|The lowest prefix of the player.|
|%playername%|The player name without colors or other.|
|%playername_with_customcolor%|The player name with the predefined custom color of the channel. (Aka not the "normal" color of the channel)|
|%playername_with_prefixhighcolorcode%|The player name with the color of the highest prefix main color.|
|%playername_with_suffixhighcolorcode%|The player name with the color of the highest suffix main color.|
|%suffixhigh%|The player's highest suffix.|
|%suffixall%|All suffix of the player sorted from highest to lowest. These are separated by the channel separator of the suffixes.|
|%suffixlow%|The lowest suffix of the player.|
|||
|%other_prefixhigh%|The highest prefix of the player.|
|%other_prefixall%|All prefixes of the player sorted from highest to lowest. These are separated by the channel separator of the prefixes.|
|%other_prefixlow%|The lowest prefix of the player.|
|%other_playername%|The player name without colors or other.|
|%other_playername_with_customcolor%|The player name with the predefined custom color of the channel. (Aka not the "normal" channel color)|
|%other_playername_with_prefixhighcolorcode%|The player name with the color of the highest prefix main color.|
|%other_playername_with_suffixhighcolorcode%|The player name with the color of the highest suffix main color.|
|%other_suffixhigh%|The player's highest suffix color.|
|%other_suffixall%|All suffix of the player sorted from highest to lowest. These are separated by the channel separator of the suffixes.|
|%other_suffixlow%|The lowest suffix of the player.|
|||
|%message%|Replacer for the player's actual message. It is recommended to put this at the end of the chat format because of readability.|
# Wordfilter
The wordfilter is a system to block "bad or not wanted words". There is a seperate file for this. Just add the words to the list.
# Gui
## Channelgui
The Channelgui is the alternative to switch channels virtualized on and off. The file in the Gui folder must be set so that your channels, which I have created, are also displayed there.<br>
In order to insert a channel in this Gui, one proceeds as follows:<br>.
In this example we assume that we have created an *Event* channel. This has the following properties
```
event:
  UniqueIdentifierName: event
  symbol: '%'
  InChatName: '&#86c0db[Event]'
  InChatColorMessage: '&#86c0db'
  Permission: scc.channels.event
  JoinPart: '&3Event &7= &3%'
  ChatFormat: '&7[%time%&7] %channel% %prefixhigh% %playername_with_prefixhighcolorcode%
    %suffixhigh%&7: %message%'
  UseSpecificServer: false
  UseSpecificsWorld: false
  UseBlockRadius: 0
  MinimumTimeBetweenMessages: 500
  MinimumTimeBetweenSameMessages: 1000
  PercentOfSimiliarityOrLess: 75.0
  TimeColor: '&7'
  PlayernameCustomColor: '&e'
  OtherPlayernameCustomColor: '&e'
  SeperatorBetweenPrefix: ' '
  SeperatorBetweenSuffix: ' '
  MentionSound: ENTITY_WANDERING_TRADER_REAPPEARED
  ServerConverter:
  - proxy;&2BungeeCord;/warp spawn;&The proxy is the administrator of all spigo servers.
  - hub;&aHub;/warp hub;&eFrom the hub you can get to all~!~&other servers.
  - economy;&cEconomy;/warp spawn;&The spawn of &6Secret&1Craft
  WorldConverter:
  - spawn;&aSpawn;/warp spawn;&eFrom the spawn you can get to all~!~&other servers.
  - nether;&cNether;/warp nether;&cHell
  UseColor: false
  UseItemReplacer: true
  UseBookReplacer: true
  UseRunCommandReplacer: true
  UseSuggestCommandReplacer: true
  UseWebsiteReplacer: true
  UseEmojiReplacer: true
  UseMentionReplacer: true
  UsePositionReplacer: true
```
Now to add this in the gui we just need the *UniqueIdentifyName* which is *Event*.
Then in the gui file we add it like this:
```
CHANNELGUI_FUNCTION_Event:
  NOLEVEL:
    Name: '&#86c0dbEvent %boolean%'
    Slot: 28
    Material: BOOKSHELF
    Amount: 1
```
It is only important that the slot is not assigned more than once and that the top path contains the *UniqueIdentifierName*.
However, these are only the basic values, it is possible to specify Lore/Description, [Itemflags](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html), [Enchantments](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html) and if you specify PLAYER_HEAD as material, special [Player heads](https://minecraft-heads.com/player-heads/miscellaneous/40579-github). To do this, copy the download link there on the website and paste it here.<br>.
Here times an extended example:<br>
```
CHANNELGUI_FUNCTION_Event:
  NOLEVEL:
    Name: '&#86c0dbEvent %boolean%'
    Slot: 28
    Material: PLAYER_HEAD
    Amount: 1
    PlayerHeadTexture: 'http://textures.minecraft.net/texture/833e21a0832090d2d03b5154f5e8bf7fd766a6fef2c69acdbc64d3c03c1e01a4'
    Lore:
    - '&the even channel,'
    - '&where everything concerning an ongoing event is discussed.'
    Itemflag:
   - HIDE_ATTRIBUTES
   - HIDE_DESTROYS
   - HIDE_POTION_EFFECTS
   - HIDE_ENCHANTS
   - HIDE_UNBREAKABLE
   enchantments:
   - ARROW_DAMAGE;2
   - ARROW_FIRE;1
   - ARROW_INFINITE;1
```
# Items
To be able to use the Item & BookReplacer, you have to follow certain steps.
* First you take the desired item (for books, it must be signed, so that you can read it) into the inventory.
* Then enter **/scc item**. A gui/inventory will open, if you have the rights.
* To add an item to your replacers, just click on the item in the lower part of the gui. (The actual inventory). To delete an item from your replacers, click on the item in the upper part.
* The item is now added. It has automatically been given a sequential number as a replacer name. For example, the item would now be displayed in the chat with &lt;item:1599&gt;.
* To see all your own replacers, type **/scc item replacers**. Now all replacers are shown with hover (as they will be shown in the chat) and accessName/Id.
* If you want to change the accessName/ID, find the old name/ID and enter **/scc item rename &lt;Old name&gt; &lt;New name&gt;**.
* Done
# Emoji
Since I didn't want to put any emojis in front of you, I only included one emoji.<br>
Here follows a selection of emojis. But not all emojis from these websites work!
* https://de.wikipedia.org/wiki/Unicodeblock_Mathematische_Operatoren
* https://de.wikipedia.org/wiki/Unicodeblock_Verschiedene_technische_Zeichen
* https://de.wikipedia.org/wiki/Unicodeblock_Symbole_für_Steuerzeichen Only the last one
* https://de.wikipedia.org/wiki/Unicodeblock_Umschlossene_alphanumerische_Zeichen
* https://de.wikipedia.org/wiki/Unicodeblock_Rahmenzeichnung
* https://de.wikipedia.org/wiki/Unicodeblock_Blockelemente
* https://de.wikipedia.org/wiki/Unicodeblock_Geometrische_Formen
* https://de.wikipedia.org/wiki/Unicodeblock_Verschiedene_Symbole
* https://de.wikipedia.org/wiki/Unicodeblock_Pfeile
* https://de.wikipedia.org/wiki/Unicodeblock_Zus%C3%A4tzliche_Pfeile-A
* https://de.wikipedia.org/wiki/Unicodeblock_Zus%C3%A4tzliche_Pfeile-B
* https://de.wikipedia.org/wiki/Unicodeblock_Zus%C3%A4tzliche_Pfeile-C
* https://de.wikipedia.org/wiki/Unicodeblock_CJK-Symbole_und_-Interpunktion
* https://de.wikipedia.org/wiki/Unicodeblock_CJK-Kompatibilit%C3%A4tsformen
* https://de.wikipedia.org/wiki/Unicodeblock_W%C3%A4hrungszeichen
* https://de.wikipedia.org/wiki/Unicodeblock_I-Ging-Hexagramme
* https://de.wikipedia.org/wiki/Unicodeblock_Zahlzeichen
* https://de.wikipedia.org/wiki/Unicodeblock_Dingbats
* https://www.weblog-deluxe.de/sonderzeichen-und-symbole-ascii-art-fur-second-life/
* https://de.wikipedia.org/wiki/Unicodeblock_Umschlossene_alphanumerische_Zeichen
* https://de.wikipedia.org/wiki/Unicodeblock_Zus%C3%A4tzliche_umschlossene_alphanumerische_Zeichen
# Channel Examples
Following are some channel examples with explanation of their purpose.<br>
**Local**<br>
The channel should be aligned so that only those players who are 50 blocks or less away can read the message.
```
local:
  UniqueIdentifierName: local
  Symbol: 'NULL
  InChatName: '&f[Local]''
  InChatColorMessage: '&f'
  Permission: scc.channels.local
  JoinPart: '&fLocal &7= &fNo icon'
  ChatFormat: '&7[%time%&7] %channel% %prefixall% %playername_with_prefixhighcolorcode%
    %suffixall%&7: %message%'
  UseSpecificServer: false
  UseSpecificsWorld: false
  UseBlockRadius: 50
  MinimumTimeBetweenMessages: 500
  MinimumTimeBetweenSameMessages: 1000
  PercentOfSimiliarityOrLess: 75.0
  TimeColor: '&7'
  PlayernameCustomColor: '&e'
  OtherPlayernameCustomColor: '&e'
  SeperatorBetweenPrefix: ' '
  SeperatorBetweenSuffix: ' '
  ServerConverter:
  - proxy;&2BungeeCord;/warp spawn;&The proxy is the administrator of all spigo servers.
  - hub;&aHub;/warp hub;&eFrom the hub you can get to all~!~&other servers.
  - economy;&cEconomy;/warp spawn;&The spawn of &6Secret&1Craft
  WorldConverter:
  - spawn;&aSpawn;/warp spawn;&eFrom the spawn you can get to all~!~&other servers.
  - nether;&cNether;/warp nether;&cHell
  UseColor: false
  UseItemReplacer: true
  UseBookReplacer: true
  UseRunCommandReplacer: true
  UseSuggestCommandReplacer: true
  UseWebsiteReplacer: true
  UseEmojiReplacer: true
  UseMentionReplacer: true
  UsePositionReplacer: true
  MentionSound: ENTITY_WANDERING_TRADER_REAPPEARED
```
**Team**<br>
The channel should be aligned so that only those players who are in the server team can read the message.
```
team:
  UniqueIdentifierName: Team
  Symbol: +t
  InChatName: '&c[Team]''
  InChatColorMessage: '&c'
  Permission: scc.channels.team
  JoinPart: '&cTeam &7= &c+t'
  ChatFormat: '&7[%time%&7] %channel% %prefixhigh% %playername_with_prefixhighcolorcode%
    %suffixhigh%&7: %message%'
  UseSpecificServer: false
  UseSpecificsWorld: false
  UseBlockRadius: 0
  MinimumTimeBetweenMessages: 500
  MinimumTimeBetweenSameMessages: 1000
  PercentOfSimiliarityOrLess: 75.0
  TimeColor: '&7'
  PlayernameCustomColor: '&e'
  OtherPlayernameCustomColor: '&e'
  SeperatorBetweenPrefix: ' '
  SeperatorBetweenSuffix: ' '
  ServerConverter:
  - proxy;&2BungeeCord;/warp spawn;&The proxy is the administrator of all spigo servers.
  - hub;&aHub;/warp hub;&eFrom the hub you can get to all~!~&other servers.
  - economy;&cEconomy;/warp spawn;&The spawn of &6Secret&1Craft
  WorldConverter:
  - spawn;&aSpawn;/warp spawn;&eFrom the spawn you can get to all~!~&other servers.
  - nether;&cNether;/warp nether;&cHell
  UseColor: false
  UseItemReplacer: true
  UseBookReplacer: true
  UseRunCommandReplacer: true
  UseSuggestCommandReplacer: true
  UseWebsiteReplacer: true
  UseEmojiReplacer: true
  UseMentionReplacer: true
  UsePositionReplacer: true
  MentionSound: ENTITY_WANDERING_TRADER_REAPPEARED
```