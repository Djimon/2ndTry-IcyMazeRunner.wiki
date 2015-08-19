## Code-Conventions

### Format-Vorgaben
 - je Zeile nur 1 Anweisung ("{" und "}" zählen jeweils als eine Anweisung; "else" ist eine anweisung, danach immer enter)
 - wenn eine Klammerng {} länger als 10 Zeilen ist, wird die schließende Klammer kommntiert (z.B: "} // end if(true)" , "} //end class(player)) ; das erleichtert die Lesbarkeit um einiges.
 - zugehörige Codefragmente sind durch Einrücken deutlich zu machen (z.B.: nach "if(bedingung)" oder "else" ist in der nächsten Zeile einzurücken, gilt rekursiv -> merhfachverschachtelung)

### Klassen-Variablen
1-2 stelliges kleingeschriebenes Präfix zur Typbezeichnung vor dem Variablennamen in CamelCase groß beginnend.
- _gtVariablenName_ (GameTime)
- _spVariablenName_ (Sprite)
- _txVariablenName_ (Textur)
- _pVariablenName_ (Player)
- _vVariablenName_ (View)
- _mVariablenName_ (Map)
- _bmVariablenName_ (Bitmap)
- _eVariablenName_ (Enemy)

### Standard-Variablen
1 stelliges großgeschriebenes Präfix zur Typbezeichnung + "_" vor Varaiblennamen in camelCase klein beginnend.
- _I_variablenName_ (integer)
- _F_variablenName_ (float)
- _S_variablenName_ (String)
- _B_variablenName_ (bool)

### Kommentieren

- Kommentare, die Funktionen/variablen eklrären sind mit "summary" einzupflegen (nur WAS; das "wie" ist bei sauberem Code selbsterklärend ;) )
- übergebene Parameter sind mit "param" zu erklären
- wichtig dabei sind die 3 ///  -> Beispiel:

 * /// \<summary\> 
 * /// kurze sinnvolle Beschrebung. 
 * /// \</summary\> 
 * /// \<param name="_uebergabeParameter"\> Was, woher?. \</param\> 

# Stil

Wir haben einen künstlerischen Gesamtanspruch und wollen positive Werte vermitteln.
