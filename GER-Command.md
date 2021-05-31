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
|Benutzung|Beschreibung|Funktioniert auf|
|----------|-----------|-----------|
|**/scc**|Infobefehl. Gibt alle beinhalteten Befehle vom Plugin, wieder.|BungeeCord & Spigot|
|**/scc book &lt;Name des Buches&gt;**|Öffnet ein Buch, welches mit /scc item hinterlegt wurde. Es funktionieren nur signierte Bücher.|Spigot|
|**/scc broadcast &lt;Nachricht...&gt;**|Schreib einen Rundnachricht an alle Spieler. Kann per Console ausgeführt werden. Wenn eine Spigotconsole dies ausführt und BungeeCord angeschlossen ist, wird die Nachricht auf zum BungeeCord übermittelt und dort allen Spielern im Netzwerk gesendet.|BungeeCord & Spigot|
|**/scc channel &lt;Channel&gt;**|Aktiviert oder deaktiviert Channel|BungeeCord & Spigot|
|**/scc channelgui**|Öffnet eine Menü, wo die Channels aktiviert oder deaktiviert werden können.|Spigot|
|**/scc ignore &lt;Spielernamen&gt;**|Nimmt oder setzten den Spieler auf die eigene Ignorierungsliste|BungeeCord & Spigot|
|**/scc ignorelist [Spielernamen]**|Öffnet die eigene oder die vom angegebenen Spieler Ignorierungsliste|BungeeCord & Spigot|
|**/scc item**|Öffnet ein Menü, wo man Items für seine Replacer im Chat einstellen kann.|Spigot|
|**/scc item rename &lt;Alter Name&gt; &lt;Neuer Name&gt;**|Benennt den Zugangsnamen für die Replacer um.|Spigot|
|**/scc item replacer**|Zeigt alle Replacer an.|Spigot|
|**/scc mute &lt;Spielername&gt; [Format: y:&lt;Zahl&gt;;M:&lt;Zahl&gt;;d:&lt;Zahl&gt;;H:&lt;Zahl&gt;;m:&lt;Zahl&gt; oder s:&lt;Zahl&gt; ... (Mehrfache Angaben möglich]**|Mutet einen Spieler. y = Jahre, M = Monate, d = Tage, H = Stunden, m = Minuten und s = Sekunden. Bsp.: y:|BungeeCord & Spigot|
|**/scc unmute &lt;Spielernamen&gt;**|Entmutet einen Spieler|BungeeCord & Spigot|
|**/scc option**|Zwischenbefehl|BungeeCord & Spigot|
|**/scc option channel**|Aktiviert oder Deaktiviert die Nachricht beim Joinen, welche Aktivien Channels man hat.|BungeeCord & Spigot|
|**/scc option join**|Aktiviert oder Deaktiviert die Nachrichten, wenn Spieler den Server betreten oder verlassen.|BungeeCord & Spigot|
|**/scc option spy**|Aktiviert oder deaktiviert die Spy-Funktion|BungeeCord & Spigot|
|**/scc updateplayer &lt;Spielernamen&gt;**|Updatet alle Channel des angegeben Spielers nach Ntzungsrechte.|BungeeCord & Spigot|
||||
|**/scc pc**|Zwischenbefehl|BungeeCord & Spigot|
|**/scc pc ban &lt;Channelnamen&gt; &lt;Spielernamen&gt;**|Bannt den Spieler aus dem PC.|BungeeCord & Spigot|
|**/scc pc changepassword &lt;Channelnamen&gt; &lt;Neues Passwort&gt;**|Ändert das Passwort des permanenten Channels|BungeeCord & Spigot|
|**/scc pc channels &lt;Channelnamen&gt;**|Zeigt alle permanenten Channels an mit Infobefehl.|BungeeCord & Spigot|
|**/scc pc chatcolor &lt;Channelnamen&gt; &lt;ChatColor&gt;**|Ändert die Basisfarbe des permanenten Channels|BungeeCord & Spigot|
|**/scc pc create &lt;Channelnamen&gt; [Passwort]**|Erstellt einen permanenten Channel optional mit Passwort.|BungeeCord & Spigot|
|**/scc pc delete &lt;Channelnamen&gt; [bestätigen]**|Löscht den|BungeeCord & Spigot|
|**/scc pc info &lt;Channelnamen&gt;**||BungeeCord & Spigot|
|**/scc pc inherit &lt;Channelnamen&gt; &lt;Spielernamen&gt;**||BungeeCord & Spigot|
|**/scc pc invite &lt;Channelnamen&gt; &lt;Spielernamen&gt;**||BungeeCord & Spigot|
|**/scc pc join &lt;Channelnamen&gt; [Passwort]**||BungeeCord & Spigot|
|**/scc pc kick &lt;Channelnamen&gt; &lt;Spielernamen&gt;**||BungeeCord & Spigot|
|**/scc pc leave &lt;Channelnamen&gt; [bestätigen]**||BungeeCord & Spigot|
|**/scc pc namecolor &lt;Channelnamen&gt; &lt;ColorCode&gt;**||BungeeCord & Spigot|
|**/scc pc player &lt;Spielernamen&gt;**||BungeeCord & Spigot|
|**/scc pc rename &lt;Channelnamen&gt; &lt;Neuer Name&gt;**||BungeeCord & Spigot|
|**/scc pc symbol &lt;Channelnamen&gt; &lt;Symbol&gt;**||BungeeCord & Spigot|
|**/scc pc unban &lt;Channelnamen&gt; &lt;Spielernamen&gt;**||BungeeCord & Spigot|
|**/scc pc vice &lt;Channelnamen&gt; &lt;Spielernamen&gt;**||BungeeCord & Spigot|
||||
|**/scc tc**|Zwischenbefehl|BungeeCord & Spigot|
|**/scc tc ban &lt;Spielernamen&gt;**||BungeeCord & Spigot|
|**/scc tc changepassword &lt;Passwort&gt;**||BungeeCord & Spigot|
|**/scc tc create &lt;Channelnamen&gt;**||BungeeCord & Spigot|
|**/scc tc info**||BungeeCord & Spigot|
|**/scc tc invite &lt;Spielernamen&gt;**||BungeeCord & Spigot|
|**/scc tc join &lt;Channelnamen&gt;**||BungeeCord & Spigot|
|**/scc tc kick &lt;Spielernamen&gt;**||BungeeCord & Spigot|
|**/scc tc leave**||BungeeCord & Spigot|
|**/scc tc unban &lt;Spielernamen&gt;**||BungeeCord & Spigot|
||||
|**/msg &lt;Spielernamen&gt; &lt;Nachricht...&gt;**||BungeeCord & Spigot|
|**/re &lt;Spielernamen&gt; &lt;Nachricht...&gt;**||BungeeCord & Spigot|
|**/r &lt;Nachricht...&gt;**||BungeeCord & Spigot|
|**/w &lt;Spielernamen&gt; &lt;Nachricht...&gt;**||BungeeCord & Spigot|
|**/clch**||BungeeCord & Spigot|
||||
|**/mail**||BungeeCord & Spigot|
|**/mail lastmails &lt;Seitenzahl&gt; &lt;Spielernamen&gt;**||BungeeCord & Spigot|
|**/mail read &lt;ID&gt;**||BungeeCord & Spigot|
|**/mail send &lt;Spielernamen (Mehrfache getrennt mit @)&gt; &lt;Betreff...&gt; &lt;Trennzeichen von der Config&gt; &lt;Nachricht...&gt;**||BungeeCord & Spigot|