<p style="text-align: center; font-size: 125%; color: #777; border-bottom: 1px solid #eee">**Minmal spannende Bäume**</p>

Unser Thema **Minimale Spannbäume** ist Teil der Graphentheorie.

<p>
Ein Spammbaum in einem Graphen ist ein Teilgraph der alle Knoten eines zusammenhängenden, ungerichteten Graphen mit einer minimalen Anzahl von Kanten verbindet.<br>
Wenn ein Graph darüber hinaus ***kantengewichtet*** ist, lässt sich ein **minimaler Spannbaum** (MST) bestimmen.<br>
Dabei handelt es sich um einen Spannbaum mit möglichst geringer Summe der Kantengewichte.
</p>

<table style="border: none; font-family: serif"
<tr>
<td style="border: none; text-align: center">
<div style="max-width: 100ex">
<img style="padding: 1em" alt="Abb. 1" src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/spanning-tree.png"></img>
<div style="padding: 0 5em; text-align: center">**Abb. 1**:  Spannbaum in einem Graphen</div>
</div>
</td>
<td style="border: none; text-align: center">
<div style="max-width: 100ex">
<img style="padding: 1em" alt="Abb. 2" src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/minimal-spanning-tree.png"></img>
<div style="padding: 0 5em; text-align: center">**Abb. 2**: Minimaler Spannbaum in einem Graphen</div>
</div>
</td>
</tr>
</table>

<br>
<p style=" font-size: 125%; color: #777; border-bottom: 1px solid #eee">**Algorithmen**</p>

Die Algorithmen zur Bestimmung minimale Spannbäume die wir behandeln sind **Kruskal** und **Prim**.

<p>
Kruskal arbeitet ***kantenbasiert***. Es durchläuft die Kanten in der Reihenfolge aufsteigender Kantengewichte und wählt jede Kante, die mit allen zuvor gewählten Kanten keinen Kreis schließt.<br>
Um zu ermitteln ob eine Kante einen Kreis schließt, wird intern eine Union Find Datenstruktur verwendet.
</p>


<p>
Prim hingegen arbeitet ***knotenbasiert***. Zuerst wird für den zu erzeugenden minimalen Spammbaum **T** ein Wurzelknoten bestimmt, welcher der Startpunkt des Algorithmus ist.<br>
Bei jedem Schritt wird die günstigste der in **T** vorhandenen Knoten ausgehenden Kanten ausgewählt, die einen Knoten verbindet der noch nicht in **T** enthalten ist.<br>
Das wird wiederholt bis **T** alle Knoten enthält.
</p>

Bei beiden Algorithmen handelt es sich um Greedy Algorithmen.<br>
Greedy Algorithmen zeichnen sich dadurch aus, dass sie anstatt jede Möglichkeit einzeln zu testen, die zum Zeitpunkt der Wahl beste Entscheidung treffen.<br>
Dadurch schaffen sie es bei komplexen Problemen eine Lösung in endlicher Zeit zu liefern.<br>
Jedoch berechnen Sie wegen dieser Vorgehensweise jeweils nur ein lokales Optimum, welches nicht unbedingt die global beste Lösung sein muss.
<br />

<p style=" font-size: 125%; color: #777; border-bottom: 1px solid #eee">**Anwendungsfälle**</p>
Minimale Spannbäume finden u.a. praktische Anwendung beim Entwurf von Netzwerken und Schienenplänen.
<table style="border: none; font-family: serif"
<tr>
<td style="border: none; text-align: center">
<div style="max-width: 100ex">
<img style="padding: 1em" alt="Abb. 3" src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/raw/master/docs/wiki/prim/map.png"></img>
<div style="padding: 0 5em; text-align: center">**Abb. 3**: Beispiel eines Netzwerks minimaler Länge anhand der Verbindung von Terminals zwischen allen Landeshauptstädten von Amerika (damals 48).<br />(Prim, 1957, S. 2)</div>
</div>
</td>
</tr>
</table>

<br />

<table style="margin: 0 auto 0 auto; border-right: none; background-color: rgb(0, 0, 0, 0.01)">
<tr>
<td style="border: none; padding: 0">
[
<div style="font-size: 80%; padding: 0.25em">
<span style="font-size: 125%; padding: 0 0.25em 0 0.25em">→</span>&nbsp;Praktische Relevanz & Beispiele&nbsp;
</div>
](../Praktische Relevanz & Beispiele)
</td>
</tr>
</table>

<br />

---

* Grundlagen aufbereitet?
* Bezug zur Primärliteratur?
* Geben Sie sich nicht mit einer einzigen Quelle zufrieden, suchen und vergleichen Sie (zu Ihrem eigenen Verständnis) mehrere Quellen.
* Geben Sie diese in einer Literaturliste an. Sofern Sie sich in Ihrer Dokumentation direkt darauf beziehen, geben Sie diese zusätzlich im Literaturverzeichnis an.
* Weiterführende Literatur?
