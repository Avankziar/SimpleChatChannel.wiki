Anmerkung: Wenn von Farbcode gesprochen wird, bedeutet das den alten Farbcode "&x" und den neuen Hexcode "&#xxxxxx".

# Plugin
Stand 31.05.2021
plugin.yml
```
name: SimpleChatChannels
main: main.java.me.avankziar.scc.spigot.SimpleChatChannels
version: 40
author: Avankziar
api-version: 1.16
description: A Chat Plugin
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
useIFHAdministration: true //Wenn true, dann nutzt Scc für die Sprache, den Server und Mysql alles von dem IFH Anbieter des Interface Administration
IFHAdministrationPath: scc //Der Path für die IFH Administration
```
## Basic
```
Language: GER //ENG für Englisch, GER für Deutsch, für den Rest siehe Sprache
Server: wirtschaft //Wie der Spigotserver heißt. (Auf Bungeecord ist das egal).
IsBungeeActive: true //Ob Bungeecord aktiv ist (Auf dem Bungeecord ist das egal).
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
  Mail: true //Nutzt man die Mail befehle? Sonst werden die garnicht erst geladen.
Mail:
  UseChannelForMessageParser: Global //Der "Channel", in welche die Mail mit formatiert werden.
  ConsoleReplacerInSendedMails: Console //Der Name der Console, falls die Console Mails schreibt.
  CCSeperator: '@' //Der CC Seperator, aka wenn man mehreren Spieler schreiben möchte, wie Avankziar@Tragur@kuroinuki etc.
  SubjectMessageSeperator: <> //Der Seperator zwischen Betreff und der eigentlichen Nachricht.
```
## Vordefinierte Channels
```
PrivateChannel:
  UseDynamicColor: true //Wenn man möchte kann man eine Auswahl an Farben für den PrivatChat haben, siehe mehr bei PrivatChannel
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
  AmountPerPlayer: 1 //Wieviel permanente Channel pro Spieler als Eigentümer existieren dürfen.
  InviteCooldown: 60 //Wie lange man warten muss, bis man wieder jemanden einladen darf in Sekunden.
TemporaryChannel:
  InviteCooldown: 60//Wie lange man warten muss, bis man wieder jemanden einladen darf in Sekunden.
```
## Sonstiges
```
Mute:
  SendGlobal: true //Soll, wenn jemand gemutet wird, das Global ausgestrahlt wird.
MsgSoundUsage: true //Ob die Soundausgabe global ausgestellt sein?
JoinMessageDefaultValue: true //Definiert ob zu Beginn die Join und Leaves Nachrichten die Spieler sehen und deaktiviert oder aktivieren müssen.
CleanUp:
  RunAutomaticByRestart: true //Soll das Cleanup überhaupt ausgeführt werden?
  DeletePlayerWhichJoinIsOlderThanDays: 120 //Wie lange muss ein Spieler nicht gejoint sein, damit seine Daten gelöscht werden sollen.
  DeleteReadedMailWhichIsOlderThanDays: 120 //Wie alt muss eine gelesene Mail sein, damit diese gelöscht wird.
```
## ChatReplacer
Hier ist sehr viel machbar. Konkret folgt es meist immer einem Schema.
Meist gibt es einen Anfang, Mittelteil und Ende.
Anfang und Ende definieren den Replacer. Aka welcher hier gemeint ist. Der Mittelteil definiert dann den Inhalt.
Hier mal ein paar Beispiele:
|Funktion|ChatInput|Was rauskommt|Anmerkung|
|---------|---------|---------|---------|
|Vorgeschlagener Befehl|cmd/warp+spawn+Avankziar|&7[&fClickCmd: warp spawn&7] (mit dem Klickbefehl /**warp spawn Avankziar** und einem Hover)|Das + ist ein Platzhalter bei dem Befehl um zu signalisieren, dass hier eigentliche ein ' ' Leerzeichen hinkommt.|
|Sofort ausgeführter Befehl|cmd//warp+spawn+Avankziar|&7[&fClickCmd: warp spawn&7] (mit dem Klickbefehl /**warp spawn Avankziar** und einem Hover)|Achtung, der Befehl wird nicht in die ChatZeile vom Spieler gelegt, sondern direkt nach dem Klicken ausgeführt.|
|Item|&lt;item:UltraHacke&gt;|**Hier wird der Name des Items kommen. Wenn das Item keinen hat, kommt hier das Material.**|Funktioniert nur, wenn man ein Item in **/scc item** eingestellt hat und es mit **/scc item rename** das in **UltraHacke** umbenannt haben.|
|Buch|&lt;book:Regelwerk&gt;|**Hier wird der Name des Buches kommen.**|Funktioniert nur, wenn man ein signierte Buch in **/scc item** eingestellt hat und es mit **/scc item rename** das in **Regelwerk** umbenannt haben.|
|Emoji|Startteil von Emoji, pfadangabe in emoji.yml(bespielsweise: umbrella) und Endteil von Emoji|☂|Da jeder Server sehr wahrscheinlich seine eigenen emojis nutzen will, habe ich nur eins vorgelegt. Mehr dazu unter Emojis.|
|Erwähnung|@@Avankziar|&4Avankziar (sowie wenn erlaubt einen Sound)|/|
|Position|&lt;pos&gt;|&7[&9%server% &dWeltenname &eX-Wert Y-Wert Z-Wert&7]|/|
|Neue Zeile|~ ! ~ (Ohne Leerzeichen)|(Eine Neue Zeile wird angebrochen.|/|
```
Bedenkt vor und hinter Funktion muss ein Leerzeichen sein.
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
    Color: '&4'
    SoundEnum: ENTITY_WANDERING_TRADER_REAPPEARED
  Position:
    Replacer: <pos>
    Replace: '&7[&9%server% &d%world% &e%x% %y% %z%&7]'
  NewLine: ~!~
```
## Gui
```
Gui:
  ActiveTerm: '&a✔' //Wenn ein Wert true ist, wird das hier stattdessen angezeigt.
  DeactiveTerm: '&c✖' //Wenn ein Wert false ist, wird das hier stattdessen angezeigt.
  Channels:
    RowAmount: 6 //Die Größe des Gui.
GuiList: //Do not touchy
- CHANNELS
- DUMMY
```
# Permission
Die nachfolgende Permission sind extra Permissions (Hier dargestellt sind Dateipfade, da sich die eigentlichen Permissions ändern lassen). Die Permission von Befehlen sind selbsterklärend und **befinden sich wie die extra Permission in der commands.yml**.
|Permission Pfad|Beschreibung|
|---------|---------|
|Bypass.Color.Channel|Die einfache Permission um Farben in Channels nutzen zu dürfen, falls dies im Channel aktiv genutzt werden darf.|
|Bypass.Color.Bypass|Die Permission um den Channel zum Umgehen um trotzdem es zu nutzten.|
|Bypass.Item.Channel|Die einfache Permission um Item in Channels nutzen zu dürfen, falls dies im Channel aktiv genutzt werden darf.||
|Bypass.Item.Bypass|Die Permission um den Channel zum Umgehen um trotzdem es zu nutzten.|
|Bypass.Book.Channel|Die einfache Permission um Book in Channels nutzen zu dürfen, falls dies im Channel aktiv genutzt werden darf.||
|Bypass.Book.Bypass|Die Permission um den Channel zum Umgehen um trotzdem es zu nutzten.|
|Bypass.RunCommand.Channel|Die einfache Permission um RunCommands in Channels nutzen zu dürfen, falls dies im Channel aktiv genutzt werden darf.||
|Bypass.RunCommand.Bypass|Die Permission um den Channel zum Umgehen um trotzdem es zu nutzten.|
|Bypass.SuggestCommand.Channel|Die einfache Permission um SuggestCommand in Channels nutzen zu dürfen, falls dies im Channel aktiv genutzt werden darf.||
|Bypass.SuggestCommand.Bypass|Die Permission um den Channel zum Umgehen um trotzdem es zu nutzten.|
|Bypass.Website.Channel|Die einfache Permission um Webseite in Channels nutzen zu dürfen, falls dies im Channel aktiv genutzt werden darf.||
|Bypass.Website.Bypass|Die Permission um den Channel zum Umgehen um trotzdem es zu nutzten.|
|Bypass.Emoji.Channel|Die einfache Permission um Emoji in Channels nutzen zu dürfen, falls dies im Channel aktiv genutzt werden darf.||
|Bypass.Emoji.Bypass|Die Permission um den Channel zum Umgehen um trotzdem es zu nutzten.|
|Bypass.Mention.Channel|Die einfache Permission um Erwähnungen in Channels nutzen zu dürfen, falls dies im Channel aktiv genutzt werden darf.||
|Bypass.Mention.Bypass|Die Permission um den Channel zum Umgehen um trotzdem es zu nutzten.|
|Bypass.Position.Channel|Die einfache Permission um Positionen in Channels nutzen zu dürfen, falls dies im Channel aktiv genutzt werden darf.||
|Bypass.Position.Bypass|Die Permission um den Channel zum Umgehen um trotzdem es zu nutzten.|
|Bypass.Sound.Channel|Die einfache Permission um den Sound bei Erwähnungen zu hören.|
|Bypass.Ignore|Bypass um Spieler, welche einen ignorieren trotzdem anschreiben zu können.|
|Bypass.OfflineChannel|Bypass um Spieler, welche die Privatnachrichten deaktiviert haben, trotzdem anschreiben zu können.|
|Bypass.PermanentChannel|Bypass bei PC Befehlen, wie info, delete und player.|
|Bypass.BookOther|Ermöglich Bücher zu lesen, die andere Spieler eingestellt haben.|
|Bypass.Mail.ReadOther|Ermöglich Mails anderer Spieler zu lesen.|
|Custom.ItemReplacerStorage|Am Ender der Permission muss eine Zahl, welche bestimmt, wieviele InventarZeilen (9*x) der Spieler an Items einstellen darf.|
# Sprache
Das Plugin unterstützt ~ 500 eigene Sprachen. Jedoch nur Englisch und Deutsch sind von Anfang an dabei. Den Rest könnt Ihr hier sehen:
![](https://user-images.githubusercontent.com/48923414/103370012-fab64d80-4acb-11eb-9b3f-3e7a133d0e4c.JPG)
# ChatTitle
Ein Chattitel ist eine schönere Umschreibung für Pre- und Suffixe. Anderes wie in den älteren Versionen können sie nun komplett dynamisch erstellt werden.<br>
Die Eigenschaften von ChatTitle sind wie folgt:
|Eigenschaft/Pfad|Erwarteter Wert|Beschreibung|
|------------|------------|------------|
|UniqueIdentifierName|String|Interne Definierung|
|IsPrefix|Boolean|true für Prefix, false für Suffix|
|InChatName|Text|Der Volltext des ChatTitle mit Farbcode etc.|
|InChatColorCode|Text|Der Farbcode, der für den ChatTitle steht.|
|SuggestCommand|Text|Der Text, welcher als Vorschlag in der ChatZeile erscheinen soll, wenn man auf den ChatTitle klicken soll. Muss nicht unbedingt ein Befehl sein.|
|Hover|Text|Der Text, welcher als Hover erscheinen soll, wenn man mit der Maus über den ChatTitle fährt aber nicht klickt.|
|Permission|Text|Die Permission, welches definiert, welcher Spieler diesen ChatTitle hat.|
|Weight|Integer/Ganzzahl|Das Gewicht des ChatTitle. Bestimmt, in welche Reihenfolge die ChatTitle angezeigt werden. Dabei ist der ChatTitle mit dem höchsten Gewicht immer zuerst genannt.|

Beim ChatTitle sind alle Eigenschaften wichtig, bedeutet, alle müssen angegeben werden damit der ChatTitle geladen werden kann.<br>
Beim Starten des Servers kann eingesehen werden, falls ein ChatTitle nicht geladen werden konnte, weil sich dort ein Fehler eingeschleust hat.
# Channels
Channels definierten den virtuellen Raum, wo man drin schreibt. sie können in der channels.yml definiert werden. Anders wie in älteren Versionen können sie nun dynamisch erstellt werden.<br>
Die Eigenschaft von Channels sind wie folgt:<br>
*Wichtiger Wert beschreibt, dass dieser Wert immer angegeben werden muss.*
|Eigenschaft/Pfad|Erwarteter Wert|Wichtiger Wert|Beschreibung|
|------------|------------|------------|------------|
|UniqueIdentifierName|Text|Ja|Interne Definierung|
|Symbol|Text|Ja|Eingangssymbol|
|InChatName|Text|Ja|Ingame Chat Name, VollText mit Farbcode|
|InChatColorMessage|Text|Ja|Ingame Chat Farbcode, welcher für die Nachrichten benutzt wird, welche in diesem Channel gepostet wird.|
|Permission|Text|Ja|Die Permission, damit man in den Channel schreiben kann. Bei jedem Join wird jeder Channel geprüft, ob die Rechte noch vorhanden sind. Falls nicht, wird der Zutritt widerrufen.|
|JoinPart|Text|Ja|Der Teil, welches beim Joinen unter "Aktive Channels:" aufgezeigt wird.|
|ChatFormat|Text als Format|Ja|Das generelle Formal, Aufbau, des Channels. Mehr dazu in ChatFormat.|
|UseIncludedServer|TextListe|Nein|Aktiviert die IncludedServerfunktion|
|IncludedServer|TextListe|Nein|IncludedServer befähigt nun Channels dazu, die Server, wo sich der/die Spieler befinden mit der Liste abzugleichen. Solange die Spieler auf den Server sind, welche die Liste nennt, können sie im Channel schreiben bzw. Nachrichten empfangen.|
|UseExcludedServer|TextListe|Nein|Aktiviert die ExcludedServerfunktion|
|ExcludedServer|TextListe|Nein|ExcludedServer befähigt nun Channels dazu, die Server, wo sich der/die Spieler befinden mit der Liste abzugleichen. Solange die Spieler NICHT auf den Server sind, welche die Liste nennt, können sie im Channel schreiben bzw. Nachrichten empfangen.|
|UseSpecificServer|Boolean|Nein|Wahrheitswert, welcher definiert, ob nur die Spieler, mit der Berechtigung, eine Nachricht lesen können, sofern sich der Absender auf dem gleichen Spigot Server befindet. UseSpecificServer, UseSpecificsWorld und UseBlockRadius schließen sich gegenseitig aus. Dabei wird immer zuerst der Server, dann die Welt und erst zuletzt der Blockradius bedient.|
|UseSpecificsWorld|Boolean|Nein|Wahrweitswert, welcher definiert, ob nur die Spieler, mit der Berechtigung, einen Nachricht lesen könne, sofern sich der Absender auf der gleichen Welt befindet. UseSpecificServer, UseSpecificsWorld und UseBlockRadius schließen sich gegenseitig aus. Dabei wird immer zuerst der Server, dann die Welt und erst zuletzt der Blockradius bedient.|
|UseBlockRadius|Integer/Ganzzahl|Nein|Definiert den Blockradius, sofern man die Berechtigung hat, dass man die Nachricht nur in einer Bestimmten Reichweite sehen kann. UseSpecificServer, UseSpecificsWorld und UseBlockRadius schließen sich gegenseitig aus. Dabei wird immer zuerst der Server, dann die Welt und erst zuletzt der Blockradius bedient.|
|MinimumTimeBetweenMessages|Long/Ganzzahl|Nein|Zeit in Millisekunden, wie lange man zwischen seinen Nachrichten in diesem Channel Zeit lassen muss.|
|MinimumTimeBetweenSameMessages|Long/Ganzzahl|Nein|Zeit in Millisekunden, wie lange man zwischen seinen gleichen Nachrichten, Aka Werbung etc., in diesem Channel Zeit lassen muss.|
|PercentOfSimiliarityOrLess|Double/Fließpunktzahl|Nein|Ob Nachrichten "gleich" sind, bestimmt dieser Wert, in Prozent. Dabei muss die Prozent der Gleichheit der Nachrichten kleiner oder gleich sein, als der angegebene Wert.|
|TimeColor|Text|Nein|Der Farbcode für den ZeitReplacer.|
|PlayernameCustomColor|Text|Nein|Ein Zusätzlicher Farbcoder für Spielernamen, wenn man nicht die Farbcodes der ChatTitle nehmen möchte.|
|OtherPlayernameCustomColor|Text|Nein|Ein Zusätzlicher Farbcoder für Spielernamen, für den Angeschriebenen Spieler, wenn man nicht die Farbcodes der ChatTitle nehmen möchte.|
|SeperatorBetweenPrefix|Text|Nein|Seperator Zeichen zwischen den einzelnen Prefixe.|
|SeperatorBetweenSuffix|Text|Nein|Seperator Zeichen zwischen den einzelnen Suffixe.|
|MentionSound|Enum als Text|Nein|Definiert, welcher Sound abgespielt werden soll, wenn man "Erwähnt" wird.|
|ServerConverter|Text als Format|Nein|Format, welches definiert, wie ServerReplacer dargestellt werden sollen. Dabei ist das Format mit ; unterteilt. Der erste Wert ist die interne Bezeichnung für die Serverbezeichung. Da der Bungeecord keine interne Bezeichnung hat, wird dafür "proxy" genommen. Der zweite Wert stellt den Ingame Chat VollText dar. Der dritte Wert stellt den ClickEvent Text, welcher als Vorschlag in die ChatZeile gesetzt wird, wenn man auf den Server klickt. Der letzte Wert stellt den Hovertext dar, welcher erscheint, wenn man über den Ingame Chat Servernamen mit der Maus hovert.|
|WorldConverter|Text als Format|Nein|Format, welches definiert, wie WeltenReplacer dargestellt werden sollen. Dabei ist das Format mit ; unterteilt. Der erste Wert ist die interne Bezeichnung für die Weltenbezeichung. Der zweite Wert stellt den Ingame Chat VollText dar. Der dritte Wert stellt den ClickEvent Text, welcher als Vorschlag in die ChatZeile gesetzt wird, wenn man auf die Welt klickt. Der letzte Wert stellt den Hovertext dar, welcher erscheint, wenn man über den Ingame Chat Weltennamen mit der Maus hovert.|
|UseColor|Boolean|Nein|Wahrheitswert, welcher definiert ob Spieler, welche die einfache Farbrecht haben, dieses in diesem benutzen dürfen. Aka in anderen Farben schreiben dürfen. Die BypassPermission umgeht diesen Wahrheitswert.|
|UseItemReplacer|Boolean|Nein|Wahrheitswert, welcher definiert ob Spieler, welches das einfach Itemdarstellungsrecht haben, dieses in diesem benutzen dürfen. Die BypassPermission umgeht diesen Wahrheitswert.|
|UseBookReplacer|Boolean|Nein|Wahrheitswert, welcher definiert, ob Spieler, welche das einfach Buchdarstellungsrecht haben, dieses in diesem benutzen dürfen. Die BypassPermission umgeht diesen Wahrheitswert.|
|UseRunCommandReplacer|Boolean|Nein|Wahrheitswert, welcher definiert ob Spieler, welches das einfach SofortBefehldarstellungsrecht haben, dieses in diesem benutzen dürfen. Die BypassPermission umgeht diesen Wahrheitswert.|
|UseSuggestCommandReplacer|Boolean|Nein|Wahrheitswert, welcher definiert ob Spieler, welches das einfach Vorgeschlagener Befehlsdarstellungsrecht haben, dieses in diesem benutzen dürfen. Die BypassPermission umgeht diesen Wahrheitswert.|
|UseWebsiteReplacer|Boolean|Nein|Wahrheitswert, welcher definiert ob Spieler, welches das einfach Webseitendarstellungsrecht haben, dieses in diesem benutzen dürfen. Die BypassPermission umgeht diesen Wahrheitswert.|
|UseEmojiReplacer|Boolean|Nein|Wahrheitswert, welcher definiert ob Spieler, welches das einfach Emojidarstellungsrecht haben, dieses in diesem benutzen dürfen. Die BypassPermission umgeht diesen Wahrheitswert.|
|UseMentionReplacer|Boolean|Nein|Wahrheitswert, welcher definiert ob Spieler, welches das einfach Ewähnungsrecht haben, dieses in diesem benutzen dürfen. Die BypassPermission umgeht diesen Wahrheitswert.|
|UsePositionReplacer|Boolean|Nein|Wahrheitswert, welcher definiert ob Spieler, welches das einfach Positiondarstellungsrecht haben, dieses in diesem benutzen dürfen. Die BypassPermission umgeht diesen Wahrheitswert.|

Anmerkung: Der *NULL*-Channel definiert den Channel, welcher kein Eingangssymbol benötigt. Es kann logischerweise nur einen geben, der so definiert wird.<br>
Anmerkung: Es sind IMMER 3 Channel (Privat, Permanent und Temporär) vordefiniert. Fast alle Werte lassen sich von diesen dreien verändern. Die Ausnahme bildet das Symbol. Permanent und Temporäre können nicht **NULL** sein. Sollte das eingebaut wird, wird auf die default Symbole zurückgeswitcht. Beim Privaten wird das Symbol grundsätzlich ignoriert, da ein Befehl benutzt wird. Dazu ist im Privaten IMMER das Booean des *Mention*, also der Erwähnung ausgestellt.<br>
Anmerkungen: Wie man Chatreplacer nutzt, kann man im gleichnamigen Abschnitt nachlesen.
## ChatFormat
Das Chatformat bezeichnet die generelle Anordnung des Chats in diesem Channel. Dabei stellen die ChatFormatReplacer dar, wo welche Infomartionen angezeigt werden. Diese Replacer sind:<br>
*Anmerkung: Wenn im Replacer "other" vorkommt, bezeichnet es immer den Anderen Spieler in einem Privatgespräch. (Und auch nur dort funktioniert das)*
|Replacer|Beschreibung|
|----------|----------|
|%time%|Die Zeit im Format *HH:mm*, als Stunden und Minuten.|
|%times%|Die Serverzeit im Format *HH:mm:ss*, als Stunden, Minuten und Sekunden.|
|%server%|Der Server, auf dem Spieler befindet. Dabei wird, falls ein ServerReplacer im Channel für diesen Server existiert, der Server mit einem VollText, Hover und ClickEvent ausgestattet.|
|%other_server%|Der Server, auf dem Spieler befindet. Dabei wird, falls ein ServerReplacer im Channel für diesen Server existiert, der Server mit einem VollText, Hover und ClickEvent ausgestattet.|
|%world%|Die Welt, auf dem Spieler befindet. Dabei wird, falls ein WeltReplacer im Channel für diesen Server existiert, die Welt mit einem VollText, Hover und ClickEvent ausgestattet.|
|%other_world%|Die Welt, auf dem Spieler befindet. Dabei wird, falls ein WeltReplacer im Channel für diesen Server existiert, die Welt mit einem VollText, Hover und ClickEvent ausgestattet.|
|%newline%|Es wird einen neue Zeile angebrochen.|
|||
|%channel%|Erstellt ein Text mit dem IngameChatName, dazu ein informativer Hover und als ClickEvent das Symbol des Channels um direkt in dem Channel schreiben zu können.|
|%prefixhigh%|Das höchste Prefix des Spieler.|
|%prefixall%|Alle Prefix des Spielers sortiert vom höchsten zum niedrigsten. Diese werden durch den Seperator des Channels der Prefixe getrennt.|
|%prefixlow%|Das niedrigste Prefix des Spielers.|
|%playername%|Der Spielername ohne Farben oder anderes.|
|%playername_with_customcolor%|Der Spielername mit der vordefinierten custom Farbe des Channels. (Aka nicht die "normale" Farbe des Channels)|
|%playername_with_prefixhighcolorcode%|Der Spielername mit der Farbe des höchsten Prefix Hauptfarbe.|
|%playername_with_suffixhighcolorcode%|Der Spielername mit der Farbe des höchsten Suffix Hauptfarbe.|
|%suffixhigh%|Höchstes Suffix des Spielers.|
|%suffixall%|Alle Suffix des Spielers sortiert vom höchsten zum niedrigsten. Diese werden durch den Seperator des Channels der Suffixe getrennt.|
|%suffixlow%|Das niedrigste Suffix des Spielers.|
|||
|%other_prefixhigh%|Das höchste Prefix des Spieler.|
|%other_prefixall%|Alle Prefix des Spielers sortiert vom höchsten zum niedrigsten. Diese werden durch den Seperator des Channels der Prefixe getrennt.|
|%other_prefixlow%||
|%other_playername%|Der Spielername ohne Farben oder anderes.|
|%other_playername_with_customcolor%|Der Spielername mit der vordefinierten custom Farbe des Channels. (Aka nicht die "normale" Farbe des Channels)|
|%other_playername_with_prefixhighcolorcode%|Der Spielername mit der Farbe des höchsten Prefix Hauptfarbe.|
|%other_playername_with_suffixhighcolorcode%|Der Spielername mit der Farbe des höchsten Suffix Hauptfarbe.|
|%other_suffixhigh%|Höchstes Suffix des Spielers.|
|%other_suffixall%|Alle Suffix des Spielers sortiert vom höchsten zum niedrigsten. Diese werden durch den Seperator des Channels der Suffixe getrennt.|
|%other_suffixlow%|Das niedrigste Suffix des Spielers.|
|||
|%message%|Replacer für die eigentliche Nachricht des Spielers. Es ist wegen der Lesbarkeit zu empfehlen, dieses am Ende des Chatformat zu packen.|
# Wordfilter
Der Wortfilter ist ein System um "böse oder nicht gewollte Wörter" abzublocken. Dazu ist eine seperate Datei vorhanden. Dort einfach die Wörter in die Liste eintragen.
# Gui
## Channelgui
Das Channelgui ist die Alternative um Channels virtualisiert ab und anzuschalten. Dabei muss im Gui Ordner die Datei so eingestellt werden, dass eure Channel, welche ich erschaffen habt, dort auch angezeigt werden.<br>
Um grundlegend ein Channel in dieser Gui einzufügen, geht man wie folgt vor:<br>
In diesem Beispiel gehen wir davon aus, dass wir einen *Event*-Channel erstellt haben. Dieser hat folgende Eigenschaften
```
event:
  UniqueIdentifierName: Event
  Symbol: '%'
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
  - proxy;&2BungeeCord;/warp spawn;&eDer Proxy ist der Verwalter aller Spigotserver.
  - hub;&aHub;/warp hub;&eVom Hub kommst du zu alle~!~&eandere Server.
  - wirtschaft;&cWirtschaft;/warp spawn;&eDer Spawn von &6Secret&1Craft
  WorldConverter:
  - spawn;&aSpawn;/warp spawn;&eVom Spawn kommst du zu alle~!~&eandere Server.
  - nether;&cNether;/warp nether;&cDie Hölle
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
Um diesen nun in der Gui hinzuzufügen brauchen wir nur den *UniqueIdentifiereName*, welcher *Event* ist.
Dann fügen wir in der Gui Datei es so hinzu:
```
CHANNELGUI_FUNCTION_Event:
  NOLEVEL:
    Name: '&#86c0dbEvent %boolean%'
    Slot: 28
    Material: BOOKSHELF
    Amount: 1
```
Wichtig ist nur, dass der Slot nicht mehrfach vergeben ist und in dem obersten Pfad der *UniqueIdentifierName* steht.
Jedoch sind dies nur die Grundwerte, es ist möglich, Lore/Beschreibung, [Itemflags](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html), [Enchantments](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html) und falls man als Material PLAYER_HEAD angibt, spezielle [Spielerköpfe](https://minecraft-heads.com/player-heads/miscellaneous/40579-github) anzugeben. Dazu dort auf der Webseite den Downloadlink kopieren und hier einfügen.<br>
Hier mal ein erweitertes Beispiel:<br>
```
CHANNELGUI_FUNCTION_Event:
  NOLEVEL:
    Name: '&#86c0dbEvent %boolean%'
    Slot: 28
    Material: PLAYER_HEAD
    Amount: 1
    PlayerHeadTexture: 'http://textures.minecraft.net/texture/833e21a0832090d2d03b5154f5e8bf7fd766a6fef2c69acdbc64d3c03c1e01a4'
    Lore:
    - '&eDer Even-Channel,'
    - '&ewo mal alles Bezüglich eines laufenden Events bespricht.'
    Itemflag:
   - HIDE_ATTRIBUTES
   - HIDE_DESTROYS
   - HIDE_POTION_EFFECTS
   - HIDE_ENCHANTS
   - HIDE_UNBREAKABLE
   Enchantments:
   - ARROW_DAMAGE;2
   - ARROW_FIRE;1
   - ARROW_INFINITE;1
```
# Items
Um den Item & BookReplacer nutzen zu können, muss man bestimmte Schritte einhalten.
* Zuerst nimmt man das gewünschte Item (Bei Bücher, muss dieses Signiert sein, damit man es lesen kann) ins Inventar.
* Danach gibt man **/scc item** ein. Es öffnet sich ein Gui/Inventar, sofern man die Rechte besitzt.
* Um ein Item zu deinen Replacern hinzuzufügen, klicke einfach auf das Item in dem Unteren Teil der Gui. (Dei eigentliches Inventar). Um ein Item aus denen Replacer zu löschen, klicke auf das Item im Oberen Teil.
* Das Item wurde nun hinzugefügt. Es hat automatisch eine fortlaufende Nummer als ReplacerNamen bekommen. Bspw. Würde man das Item nun mit &lt;item:1599&gt; im Chat angezeigt bekommen.
* Um alle eigenen Replacer einzusehen, gibt man **/scc item replacers** ein. Nun werden alle Replacers mit Hover (wie sie dann im Chat angezeigt werden) und ZugangsNamen/Id angegeben.
* Möchtest du den ZugangsName/ID ändern, so suche dir den alten Namen/ID heraus und gebe ein **/scc item rename &lt;Alter Name&gt; &lt;Neuer Name&gt;** ein.
* Fertig
# Emoji
Da ich euch nicht irgendwelche Emojis vorsetzten wollte, habe ich nur ein Emoji eingebaut.<br>
Hier folgt eine Auswahl an Emojis. Aber nicht alle emojis von diesen Webseiten funktionieren!
* https://de.wikipedia.org/wiki/Unicodeblock_Mathematische_Operatoren
* https://de.wikipedia.org/wiki/Unicodeblock_Verschiedene_technische_Zeichen
* https://de.wikipedia.org/wiki/Unicodeblock_Symbole_für_Steuerzeichen Nur das letzte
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
Es folgen einige Channel Beispiele mit Erklärung zum Zweck dieser.<br>
**Lokal**<br>
Der Channel soll so ausgerichtet sein, dass nur jene Spieler die Nachricht lesen können, welche maximal 50 Blöcke entfernt sind.
```
local:
  UniqueIdentifierName: Lokal
  Symbol: 'NULL'
  InChatName: '&f[Lokal]'
  InChatColorMessage: '&f'
  Permission: scc.channels.local
  JoinPart: '&fLokal &7= &fKein Symbol'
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
  - proxy;&2BungeeCord;/warp spawn;&eDer Proxy ist der Verwalter aller Spigotserver.
  - hub;&aHub;/warp hub;&eVom Hub kommst du zu alle~!~&eandere Server.
  - wirtschaft;&cWirtschaft;/warp spawn;&eDer Spawn von &6Secret&1Craft
  WorldConverter:
  - spawn;&aSpawn;/warp spawn;&eVom Spawn kommst du zu alle~!~&eandere Server.
  - nether;&cNether;/warp nether;&cDie Hölle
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
Der Channel soll so ausgerichtet sein, dass nur jene Spieler die Nachricht lesen können, welche im Serverteam sind.
```
team:
  UniqueIdentifierName: Team
  Symbol: +t
  InChatName: '&c[Team]'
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
  - proxy;&2BungeeCord;/warp spawn;&eDer Proxy ist der Verwalter aller Spigotserver.
  - hub;&aHub;/warp hub;&eVom Hub kommst du zu alle~!~&eandere Server.
  - wirtschaft;&cWirtschaft;/warp spawn;&eDer Spawn von &6Secret&1Craft
  WorldConverter:
  - spawn;&aSpawn;/warp spawn;&eVom Spawn kommst du zu alle~!~&eandere Server.
  - nether;&cNether;/warp nether;&cDie Hölle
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