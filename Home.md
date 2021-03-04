> Diese Seite sammelt noch Konzepte aus dem Chat / Google docs, kann später auf jeweilig passendere Seiten verteilt werden.

## Spielverlauf
Spieler spawnen und spielen eine art prolog um essen / lumpige kleidung zu bekommen und in die Stadt zu gelangen.

Ruf kann auch mit quests außerhalb der exklusiven gebiete durch quests, oder eintauschen bestimmter gegenstaende auf dem markplatz erlangt werden.

Bei genug ruf bei einer Gilde, kann man dieser durch eine spezialquest/dungeon beitreten um zugang zu neuen quests / items / berechtigungen (bauen/farmen, reisen, minen, reiten/equippen, brauen/vz).
Eine Richtige Hauptstory gibt es noch nicht, aber die Magier sind etwas im verborgenen aber trotzdem der Kern der Stadt, diese Komische kugel stellt die quelle der örtlichen magie da, nur mitglieder der magier duerfen in ihre nähe. Soldaten verteidigen die stadt gegen weltliche bedrohungen. Handwerker/Farmer versorgen die stadt mit gütern. Piraten und zwerge haben eigene Basen und treten in der Stadt nur als Zweigstelle (Zwergendistrikt) bzw. im Untergrund auf.


## Ruf/Gilden-System
Nach dem Vorschlag zu Gilden ein paar konkrete Ideen. Alles bisher nur Ideensammlung nichts festgelegt. Alle oder manche quests bringen dem Spieler Ruf bei bestimmten Gilden, wodurch der Spieler neue Spielinhalte freispielen kann. Ab einem gewissen Punkt, sollte man sich für eine Gilde entscheiden, bzw. ein bestimmtes Ruflevel erreichen um exklusive Gildeninhalte/Vorteile zu bekommen. Die einfachen quests für täglich essen und geld sollte man trotzdem ueberall machen koennen.. Sich mit Gilden zu verfeinden oder irgendwie diplomatische zusammenhänge sind erstmal zu kompliziert (kann ja iwann noch kommen). Ideen mit * sind eher optional bzw. im Hinterkopf für irgenwann, ohne das man jetzt schon darauf hin arbeitet. Als Übergang/Vorraussetzung/Aufnahmeprüfung, für die Gilden, können die jeweiligen dungeons von Sören dienen. Das in der Stadt ist für Soldaten.

##  Technische Umsetzung
Bisher bekommt jeder Spieler flags (variablen, die im minecraft player gespeichert werden). Für verschiedene Gilden. Die flag für die Magiergilde beispielsweise ist ruf.magier. 
Es gibt einen Befehl /ruf [SPIELER] [GILDE] [RUF] um einem Spieler Ruf zu geben (oder wegzunehmen), dieser kann auch in quests eingebaut werden. (Belohnung -> Befehl, spielernamen mit <player> ersetzen). ncps, oder andere gescriptete sachen können abfragen wie hoch der ruf bei einer gilde ist und dann entscheiden, wie sie mit dem spieler umgehen.

## Wirtschaft/Handel
Um täglich an Essen und Stuff zu kommen, muss man sich Geld verdienen. Auf dem Marktplatz stehen schon einige Händler (https://github.com/istnice/minecraft/wiki/NPCs#trader[Händler](https://github.com/istnice/minecraft/wiki/NPCs#trader)), die verschiedene Ware im Angebot haben und nur bestimmte Gegenstände ankaufen. Eventuell kann man noch “Restehändler” einführen, oder einen Trödler, der einfach alles kauft, aber zu schlechten Preisen.. (crapbuyer). Eine Möglichkeit, dass spieler untereinander handeln können ist (noch) nicht geplant.

