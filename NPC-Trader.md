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