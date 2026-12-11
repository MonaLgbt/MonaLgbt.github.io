---
title: Test 75
layout: default
protected: true
---

[Zurück zu index.md](../index.md)

> **Markdown ist einfach genug für den Alltag und interessant genug zum Entdecken.**

# Neues aus Nerdistan

**Oder wie merke ich mir nerdisches?**

Wenn man oft Texte für das Handy schreibt,  
dann ist der kleine Bildschirm vielleicht ein Problem.  
Die Zeilen können oft kurz sein.  
Dann kann es große Lücken im Text geben.  
Das sieht nicht schön aus. [^1]  

**Die Lösung: lange Wörter trennen**

Mit Silbentrennung kann man die Wörter am Zeilenende teilen.  
Dann sind die Lücken nicht mehr so groß.  
Die Texte sehen dann besser aus.  

### Interessant genug zum Entdecken

**Diese Funktion kann im ersten Moment schwierig wirken.  
Aber das sieht nur so aus und es macht Spaß.**

Es gibt den unsichtbaren Trennstrich. [^2]  
Das ist eine Kombination von Zeichen,  
die man an der entsprechenden Stelle in das Wort einfügt.  
Dann wird das Wort am Zeilenende korrekt getrennt.  
Das heißt:  
Das Wort wird geteilt und ein Trennstrich wird sichtbar.  
Aber nur wenn der erste Teil in die Zeile passt, sonst passiert nichts.  
Die Kombination von Zeichen bleibt immer unsichtbar.

**Zum Beispiel das Wort:** "Zeichenkombination"

**Daraus wird:**

```
Zeichen&shy;kombination
```

Also man gibt **hintereinander** ein:

```
Zeichen
&shy;
kombination
```

### Und wie merkt man sich das?

Vielleicht so: & = Und + shy = Uschi + ;  
Das Semikolon schließt bei solchen [HTML-Sonderzeichen](https://www.seobility.net/de/wiki/HTML_Sonderzeichen#content-definition) immer ab.  
**Also merkt man sich den Namen Uschi.**  
Das Ergebnis ist:  

```
Zeichen-  
kombination
```

[weiter](080_Ausgabe.md)

[^1]: Eine andere Lösung wäre: Blocksatz plus automatische Silbentrennung. So wie es hier im Wiki eingestellt ist. Aber auch dann kann Uschi helfen. Manchmal erzeugt nämlich ein langes, letztes Wort im Absatz eine unschöne Lücke.

[^2]: HTML Sonderzeichen sind besondere Zeichen im Internet. Du kannst diese Zeichen nicht auf der Tastatur finden. Zu diesen Zeichen gehört zum Beispiel der unsichtbare Trennstrich.
