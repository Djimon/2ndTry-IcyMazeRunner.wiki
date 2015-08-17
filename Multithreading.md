# Threads

Chronologisch:
 * Thread 1 : Hauptmenü, Steuerung, Grafiken
 bei Auswahl -> im Thread 1 Gamestate "Cutscene" laden (Ladebildschirm) bis loadcontent meldet "fertig"

 * Thread 2: während ladebidschirm lädt, Map, texturen, inGame, etc. 
 wenn fertig: kill Thread 1 und werde Main-Thread.
 wenn Ziel näher als 500 neuer Thread -> Levelübergang

-> neuer Thread wenn Cutscenes für neue Skillz, Hinweise im Level sind vorladen

 * Thread 1: wenn im Spiel inGame menü gewählt wird, sofort neuer Thread:
 * Thread 2: lädt schonmal das Hauptmenü.
 * Thread 3: lädt schonmal Worldmap

algemein: neuer Thread wenn über GPU gerendert wird.

 
