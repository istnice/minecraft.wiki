Diese Seite beschreibt wie man die allgemeinen NPCs auf dem Server managed. Allgemein heisst, die NPCs die angepasst und wiederverwendet werden können zB Chatter und Händler.. aber keine spezial NPCs die einmalige scripte haben, wie zB Die Chickenarena oder Bosse.

> Kann sein, dass die Befehle sich noch ändern, da die NPCs noch nicht fertig sind. 

## Citizen Plugin

### Sentinels

### Skins
* `/npc skin --url http://domain.com/skin.png`

#### Wiederverwendung
* `/skin save [NAME]`
* `/skin load [NAME]`

#### Nameplates
Die Nameplates (bzw. Hologramme) also die Namensanzeige über den NPCs ist per default genau wie die von Spielern. Das man bei vielen NPCs allerdings überall namen durch die wand sieht nervt. Garnicht zu wissen wer die NPCs sind nervt auch. Daher gibt es den "trick" den Namen so anzuzeigen als wuerde dessen spieler schleichen. Leider hält das nicht für immer, daher gibt es den Befehl `/fakesneak` der alle NPCs wieder in diesen Modus setzt. Mit `/npc name` (selected!) kann ein/aus geschaltet werden ob der Name überhaupt sichtbar ist. Um Namen tortzdem permanent voll hell anzuzeigen gibt es (noch #57) keine Möglichkeit.

## Eigene NPCs

### Chatter
Die Chatter sind sehr einfach zu erstellen/bedienen und können benutzt werden um schnell etwas fluff in die welt zu bringen.. Um irgendwo einen Chatter hinzustellen, der sonst nichts kann einfach: /npcchatter create [Name] und dann mit /npcchatter add [Nachricht] hinzufügen was er bei Rechtsklick sagen soll. Spieler in der Nähe können es ebenfalls lesen (5 block).

### Dialog

### Teleporter
Teleporter funktionieren immer paarweise. Am einfachsten ist es sie an den jeweiligen Orten direkt hintereinander zu erstellen, sodass sie sich automatisch mit einander verknüpfen. Durch selbes Aussehen/Namen/Transportmittel, kann/soll die Illusion erweckt werden, der Teleporter hätte sich mitbewegt. Eine kurze Zeitverzögerung sowie Schwarzblende, soll der Fantasie Raum für eine Reise geben. Teleporter können mit einer Rufvorraussetzung und/oder einem Preis versehen werden. Der exakte Ankunftspunkt des Spielers (inklusive blickrichtung) kann opitonal als Anker für beide "Seiten" gesetzt werden. Eine aktuelle Liste von Befehlen bekommt man ingame mit `/npcteleporter hilfe`.

### Quest
Wärend Quests als solche relativ kompliziert sind und noch (#32) direkt aus Dateien vom Server geladen werden, können die zugehörigen NPCs sehr einfach erstellt werden. Nach dem erstellen verlinkt man sie mit einer auf dem Server hinterlegten Quest. Ohne eine Quest sind sie allerdings entsprechend nutzlos ;). `/npcquest hilfe`

### Trader
Die Händler sind zwar aufwendig zu scripten, aber (hoffentlich) relativ gut und einfach in der Bedienung. Spawnen und Rufvorraussetzung sollte selbst erklärend sein. Skins können anschließend angepasst werden. 
> needs update

Die Trader stehen auf dem Markt und funktionieren schon prinzipiell. Ein klick auf ein Item in seinem Inventar kauft das Item, wenn genug geld, ein klick ins eigene verkauft, wenn Händler es will. Dieser Artikel bezieht sich nur auf händlerspezifische Funktionen. Allgemeine NPC Einstellungen wie Skins, Animationen etc. finden sich auf der algemeinen NPC Seite/Video.


Neuen Trader erstellen:
- `/npctrader create [NAME]`

Ruf Vorraussetzung:
- NPC auswählen `/npc sel`
- `/npctrader ruf [GILDE] [RUF]`  zB /npctrader ruf soldaten 50

Angebote hinzufügen:
- Npc auswählen: `/npc select
- Item in die Hand nehmen
- Verkauf hinzufügen : /npctrader add [PREIS]  (preis als zahl ohne einheit)
- Einkauf hinzufügen: /npctrader buy [PREIS]

Bearbeiten/Löschen:
- Npc auswählen: /npc select
- Übersicht was der trader hat/will: /npctrader info
- Angebot löschen : /npctrader rem offers [SLOT] (für slot siehe info)
- Einkauf löschen : /npctrader rem buys [SLOT] (für slot siehe info)
- ALLES löschen: /npctrader clear

TODOs:
- Das Eigene Geld sollte noch irgendwo angezeigt und live angepasst werden (inventartitel?)
- Bei manchen items funktioniert es nicht einfach nur das material zu benutzen (zB schild wird zum banner :/)
- strg/shift klick um alles zu kaufen/verkaufen (stack)
- anzahl der verkäufe limitieren
- permission requireemts für ruf händler

### Monster

### Tier

Ein Npc-Tier ist eig. mehr oder weniger ein normaler Vanilla-Mob, mit dem Unterschied, dass es nach dem Tod automatisch respawnt. Der Respawnpunkt wird automatisch beim erstellen durch `/npctier neu` gesetzt. Wenn man sie nicht weiter anpasst, laufen die Tiere in einem Radius von 30 Blöcken (5 vertikal) um ihren Spawn frei herum. Ob bzw. was Tiere per default droppen ist noch nicht ausgehandelt. Einzelnen Tieren kann man aber schon einzelne loot items mit `/loot` zuweisen (achtung command collides mit phatloot #56). 

## Spezial NPCs
* Bettler
* Rezeptionist
* Captains
* Hinterhofarena