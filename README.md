# Digitaler Würfel mit Farb-Anzeige

## Einführung @showdialog
Programmiere deinen eigenen digitalen Würfel! Wenn du **Knopf A** drückst, zeigt der Calliope mini eine Zahl von 1 bis 6 an. 

* Bei einer **ungeraden** Zahl (1, 3, 5) leuchtet die LED **blau**.
* Bei einer **geraden** Zahl (2, 4, 6) leuchtet die LED **rot**.

## Schritt 1: Knopf A programmieren
Hole aus der Kategorie ``||input:Eingabe||`` den Block ``||input:wenn Knopf A gedrückt||`` und ziehe ihn auf die Arbeitsfläche.

```blocks
input.onButtonEvent(Button.A, input.buttonEventClick(), function () {
    
})
```

## Schritt 2: Variable anlegen
Erstelle in der Kategorie ``||variables:Variablen||`` eine neue Variable mit dem Namen **Wuerfel**. 

Ziehe den Block ``||variables:setze Wuerfel auf 0||`` in den Block ``||input:wenn Knopf A gedrückt||``.

```blocks
let Wuerfel = 0
input.onButtonEvent(Button.A, input.buttonEventClick(), function () {
    Wuerfel = 0
})
```

## Schritt 3: Zufallszahl würfeln
Hole aus ``||math:Mathematik||`` den Block ``||math:wähle eine zufällige Zahl von 0 bis 10||`` und setze ihn anstelle der `0` ein. 

Ändere die Werte auf **1** bis **6**.

```blocks
let Wuerfel = 0
input.onButtonEvent(Button.A, input.buttonEventClick(), function () {
    Wuerfel = randint(1, 6)
})
```

## Schritt 4: Zahl auf dem Display anzeigen
Ziehe aus ``||basic:Grundlagen||`` den Block ``||basic:zeige Zahl 0||`` unter den `setze Wuerfel`-Block.

Setze die Variable ``||variables:Wuerfel||`` aus ``||variables:Variablen||`` anstelle der `0` ein.

```blocks
let Wuerfel = 0
input.onButtonEvent(Button.A, input.buttonEventClick(), function () {
    Wuerfel = randint(1, 6)
    basic.showNumber(Wuerfel)
})
```

## Schritt 5: Entscheidung einbauen
Wir wollen prüfen, ob die Zahl ungerade oder gerade ist. 

Ziehe aus ``||logic:Logik||`` den Block ``||logic:wenn wahr dann ... sonst ...||`` unter den Block ``||basic:zeige Zahl||``.

```blocks
let Wuerfel = 0
input.onButtonEvent(Button.A, input.buttonEventClick(), function () {
    Wuerfel = randint(1, 6)
    basic.showNumber(Wuerfel)
    if (true) {
    	
    } else {
    	
    }
})
```

## Schritt 6: Ungerade Zahlen prüfen
Baue jetzt die Bedingung für ungerade Zahlen (1, 3 oder 5) in das Feld ``||logic:wahr||`` ein. Du brauchst dafür zwei ``||logic:oder||``-Blöcke und drei ``||logic:0 = 0||``-Vergleiche aus der Kategorie ``||logic:Logik||``.


```blocks
let Wuerfel = 0
input.onButtonEvent(Button.A, input.buttonEventClick(), function () {
    Wuerfel = randint(1, 6)
    basic.showNumber(Wuerfel)
    if (Wuerfel == 1 || (Wuerfel == 3 || Wuerfel == 5)) {
    	
    } else {
    	
    }
})
```

## Schritt 7: LED-Farben festlegen
Wenn die Zahl ungerade ist, soll die LED blau leuchten, sonst rot:

1. Ziehe ``||basic:setze LED-Farbe auf rot||`` aus ``||basic:Grundlagen||`` in den **dann**-Bereich und ändere die Farbe auf **blau**.
2. Ziehe einen zweiten Block ``||basic:setze LED-Farbe auf rot||`` in den **sonst**-Bereich.

```blocks
let Wuerfel = 0
input.onButtonEvent(Button.A, input.buttonEventClick(), function () {
    Wuerfel = randint(1, 6)
    basic.showNumber(Wuerfel)
    if (Wuerfel == 1 || (Wuerfel == 3 || Wuerfel == 5)) {
        basic.setLedColor(0x0000ff)
    } else {
        basic.setLedColor(0xff0000)
    }
})
```

## Schritt 8: Testen und übertragen @showdialog
Klasse! Teste deinen Würfel jetzt im Simulator auf der linken Seite, indem du mehrmals auf **Knopf A** drückst. 

Wenn alles klappt, klicke auf **Herunterladen** und übertrage das Programm auf deinen Calliope mini!
