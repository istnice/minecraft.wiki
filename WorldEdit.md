Kleiner Guide und Sammlung der wichtigsten Befehle zum copy pasten.

## Commands

### Bereich Auswählen

* `//pos1` Legt eine Ecke (`//pos2` die andere) der Auswahl auf den eigenen block (füße) 
* `//hpos1` alternative zu `//pos1` mit dem block den man anschaut, statt den wo man steht
* alternativ kann auch die normale Holzaxt benutzt werden (links/rechts klick sind dann das selbe wie //hpos1 bzw. //hpos2)

### Copy/Paste
Bereich ist relativ zur spielerposition beim kopieren, aber NICHT zur Blickrichtung

* `//copy` speichert aktuelle auswahl in Zwischenablage
* `//paste` fügt aktuelle Zwischenablage ein (`//paste -a` fügt air nicht mit ein, sodass keine box ausgeschnitten wird)

Neben einfachem copy/pasten kann auch das laden direkt aus dateien oder speichern in dateien (namen) hilfreich sein (zb um mehrere objekte parat zu haben oder um zwischen welten zu kopieren oder nen backup zu machen)..
* `//schem load [NAME]` lädt eine vorher gespeichertes objekt in Zwischenablage
* `//schem save [NAME]` speichert aktuelle Zwischenablage (nicht auswahl) als Objekt (also erst noch `//copy` machen)
* `//schem list` listet alle zur Zeit gespeicherten Objekte auf

In manchen situationen auch praktisch einfach mit rechtsklick pasten zu können (zB laternen/bäume usw..)
* `//br clipboard` TODO: parameter, dass immer auf boden (bei ausführung drauf achten wo man steht)

### Fußweg

* `//br set sphere 1 light_blue_wool`  macht das werkzeug in der hand zum wolle pinsel
* `//mask <air` legt fest, dass der pinsel nur die oberste schicht blöcke anpasst
* `/fussweg` shortcut um die wolle durch random gehwegpattern zu ersetzen (in 30 block radius)
