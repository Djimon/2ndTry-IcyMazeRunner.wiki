## Level-Generator

Wir verwenden hier einen Sprite-generator, der die Welt aus Einzel-Blöcken zusammen baut.
Als Vorlage für jedes level dient eine Bitmap, die durch die Farbcodes, die Art der Blöcke definieren.
So gelingt ein relativ einfaches und bildliches Level-Design auch für Leien (s. How-To Labyrinth-Maske)
Bsp.:
 ![Bsp.:](https://github.com/Djimon/2ndTry-IcyMazeRunner/blob/master/IcyMazeRunner/Texturen/Miscellaneous/bsp.jpg)

### How-To Labyrinth-Maske malen

* der Stift:
* 1x1 pixel größe des "pinsels"
* die Farben:
* -#000000 : reinweiß -> der Weg
* -#ffffff: reinschwarz -> vertikale Mauer "Draufsicht"
* -#414141: grau -> horizontale Mauer (wird immer gedeckelt durch eine Mauer "Draufsicht")
* -#ff0000: reinrot -> leerblock (durchsichtig -> Background)
* -#00ff00: reingrün -> Spieler-Start-Positio
* -#0000ff: reinblau -> Ziel
* -#ff6600: orange -> Löcher im Boden


### Die Worldmap
Alpha-Raw-Worldmap (Konzept)
![WorldMap](https://raw.githubusercontent.com/Djimon/2ndTry-IcyMazeRunner/master/IcyMazeRunner/Texturen/Miscellaneous/WorldMap.jpg)

### Mauer

* Busch
* Stacheln
* felsen