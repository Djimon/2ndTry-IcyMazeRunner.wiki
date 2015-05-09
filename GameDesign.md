##Re-Design (Aufbau der Level, Spielfortschritt)

Winterthema/Sommerthema → zu statisch.
Name: kein Eyecatcher  („mazerunner“  gibt Erwartung vor → film)
 * → Gruppenbrainstorming

Vorschlag:
Mittelpunkt: Die Spielerfigur  (Arbeitstitel „Johnny“)
emotionale Motivation: warum sollte ich durch das dumme Labyrinth laufen
 * → Johnny will zu seiner geliebten, wurde aber eingesperrt: muss sich einen Weg suchen.
(komplette Story hätte ich bei Bedarf schon im Kopf)

#Allgemein: 
dynamisches auto-save (je level) nicht durch Spieler →sonst zu einfach
stetige Schwierigkeitsprogression
kein instant-tot, sondern 3 Leben? (→ statt Rewind; platzhalter)


#Features werden einzeln nacheinander dem Spieler vorgestellt (Weiterspiel-Motivation).
Durch pausieren des Spiels + Cutscene.
Beispiel-Rohling

Tutorial + Level 1:
 * Johnny muss nur den richtigen Weg finden

Level 2-5:
 * Johnny muss den richtigen Weg finden
 * es gibt Löcher im Boden, die ihn eine Ebene (level -= 1)tiefer fallen lassen.

Level 6-10:
 * Weg finden
 * Löcher (ab level 8)
 * Fallen*, die Johnny töten/verletzen (Auslöser: Bodenplatte [trigger-block])

Level 11-15:
 * weg finden
 * Löcher (ab level 13)
 * Fallen (ab level 14)
 * bewegliche Mauern, die getaktet Wege versperren/freigeben

Level 16-19:
 * weg finden
 * Löcher (ab Level 17)
 * Fallen (ab level 18)
 * bewegliche Mauern (ab level 19)
 * Gegner, die Johnny verletzen wollen

Level 20:
 * weg finden
 * Fallen
 * bewegliche Mauern
 * 1. Endboss (siehe „Endboss-Mechanik“)

nächstes Gebiet, weitere Features: 
 * Gegenstände finden/aufsammeln (SpeedUp, Baumstamm, Puzzleteile, HP+, etc.)
 * Löcher überbrücken (Gegenstände oder Jump)
 * Objekte bewegen (Hebel/Steine) 
 * DeBuffs (HP-[dot], Slow, „kann nichts tragen“)

Endboss-Mechanik:
 * kein aktiver Schaden durch den Spieler
 * Boss muss durch Fallen gelockt werden, etc. 
 * oder Boss via Timer

>>generell können ALLE Gegner durch Fallen/Löcher gelockt werden → nehmen Schaden.