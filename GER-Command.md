# Vorwort
Alle Befehle und Befehlszugehörigen Permissions sind änderbar! Alles was folgt sind die Standarteinstellungen!<br>
<b>Tipp: Falls für eine Permissiongruppe nur jeweils eine Permission vergeben werden soll, um alles etwas einfacher zu machen, kann man in commands.yml bei allen Befehlen diese einsetzten. So sparrt man sich Arbeit. Einfach die Yaml dann auf die anderen Server rüberziehen.</b>

# Bedeutung von Zeichen
Bei Befehlen werden immer Zeichen eingesetzt um Zustände zu beschreiben. Hier folgt deswegen eine Liste zum Verständnis.
* [] = Argument ist optional
* <> = Argument muss eingesetzt sein
* [<> <> []] = Argumentenreihe ist optional, jedoch falls genutzt sind Argument 1 und 2 pflicht, Argument 3 ist weiterhin optional
* <[] <>> [] [] = Argumentenreige ist Plicht, jedoch bei einer Angabe von 2 Argumenten, ist das 1 Argument nicht mehr optional.

# Scc Base
|Benutzung|Beschreibung|
|----------|-----------|
|**/scc**|Infobefehl. Gibt alle beinhalteten Befehle vom Plugin, wieder.|
|**/scc book &lt;Name des Buches&gt;**|Öffnet ein Buch, welches mit /scc item hinterlegt wurde. Es funktionieren nur signierte Bücher. Nur ausführtbar, wenn die Jar auf Spigotserver installiert ist.|
|**/scc broadcast &lt;Nachricht...&gt;**|Schreib einen Rundnachricht an alle Spieler. Kann per Console ausgeführt werden. Wenn eine Spigotconsole dies ausführt und BungeeCord angeschlossen ist, wird die Nachricht auf zum BungeeCord übermittelt und dort allen Spielern im Netzwerk gesendet.|
|**/scc channel &lt;Channel&gt;**||
|**/scc channelgui**||
|**/scc ignore &lt;Spielernamen&gt;**||
|**/scc ignorelist [Spielernamen]**||
|**/scc item**||
|**/scc item rename &lt;Alter Name&gt; &lt;Neuer Name&gt;**||
|**/scc item replacer**||
|**/scc mute &lt;Spielername&gt; [Format: y:<Zahl>;M:<Zahl>;d:<Zahl>;H:<Zahl>;m:<Zahl> oder s:<Zahl>**||
|**/scc unmute &lt;Spielernamen&gt;**||
|**/scc option**|Zwischenbefehl|
|**/scc option channel**||
|**/scc option join**||
|**/scc option spy**||
|**/scc updateplayer &lt;Spielernamen&gt;**||
|||
|**/scc pc**|Zwischenbefehl|
|**/scc pc ban &lt;Channelnamen&gt; &lt;Spielernamen&gt;**||
|**/scc pc changepassword &lt;Channelnamen&gt; &lt;Neues Passwort&gt;**||
|**/scc pc channels**||
|**/scc pc chatcolor &lt;Channelnamen&gt; &lt;ChatColor&gt;**||
|**/scc pc create &lt;Channelnamen&gt; &lt;Passwort&gt;**||
|**/scc pc delete &lt;Channelnamen&gt; [bestätigen]**||
|**/scc pc info &lt;Channelnamen&gt;**||
|**/scc pc inherit &lt;Channelnamen&gt; &lt;Spielernamen&gt;**||
|**/scc pc invite &lt;Channelnamen&gt; &lt;Spielernamen&gt;**||
|**/scc pc join &lt;Channelnamen&gt; [Passwort]**||
|**/scc pc kick &lt;Channelnamen&gt; &lt;Spielernamen&gt;**||
|**/scc pc leave &lt;Channelnamen&gt; [bestätigen]**||
|**/scc pc namecolor &lt;Channelnamen&gt; &lt;ColorCode&gt;**||
|**/scc pc player &lt;Spielernamen&gt;**||
|**/scc pc rename &lt;Channelnamen&gt; &lt;Neuer Name&gt;**||
|**/scc pc symbol &lt;Channelnamen&gt; &lt;Symbol&gt;**||
|**/scc pc unban &lt;Channelnamen&gt; &lt;Spielernamen&gt;**||
|**/scc pc vice &lt;Channelnamen&gt; &lt;Spielernamen&gt;**||
|||
|**/scc tc**|Zwischenbefehl|
|**/scc tc ban &lt;Spielernamen&gt;**||
|**/scc tc changepassword &lt;Passwort&gt;**||
|**/scc tc create &lt;Channelnamen&gt;**||
|**/scc tc info**||
|**/scc tc invite &lt;Spielernamen&gt;**||
|**/scc tc join &lt;Channelnamen&gt;**||
|**/scc tc kick &lt;Spielernamen&gt;**||
|**/scc tc leave**||
|**/scc tc unban &lt;Spielernamen&gt;**||
|||
|**/msg &lt;Spielernamen&gt; &lt;Nachricht...&gt;**||
|**/re &lt;Spielernamen&gt; &lt;Nachricht...&gt;**||
|**/r &lt;Nachricht...&gt;**||
|**/w &lt;Spielernamen&gt; &lt;Nachricht...&gt;**||
|**/clch**||
|||
|**/mail**||
|**/mail lastmails &lt;Seitenzahl&gt; &lt;Spielernamen&gt;**||
|**/mail read &lt;ID&gt;**||
|**/mail send &lt;Spielernamen (Mehrfache getrennt mit @)&gt; &lt;Betreff...&gt; &lt;Trennzeichen von der Config&gt; &lt;Nachricht...&gt;**||